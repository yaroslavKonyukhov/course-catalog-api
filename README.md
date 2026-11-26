# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy, PostgreSQL, Alembic migrations,
GraphQL on Strawberry, and JWT login with roles (Labs 4–9, "Advanced Web Technologies").

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as the `postgres` superuser, create the role and the database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Then, from the project folder:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"
# paste the printed 64 characters into .env: SECRET_KEY=<key>
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
python seed_users.py
alembic check
fastapi dev main.py
```

On Windows (PowerShell) the activation is `.venv\Scripts\Activate.ps1` and the copy is
`Copy-Item .env.example .env`. Without `SECRET_KEY` of at least 32 characters the
application does not start (`ValidationError … secret_key`). With the server running,
the checks in a second window: `python check_users.py` (4 of 4), `python try_auth.py`
(6 of 6), `python try_tokens.py` (9 of 9), `python try_access.py` (14 of 14),
`python try_errors.py` (5 of 5), `python try_graphql_access.py` (9 of 9),
`python try_graphql.py` (8 of 8), `python scan_routes.py`, `python scan_graphql.py`.

REST docs: http://localhost:8000/docs (the Authorize button logs in with e-mail and
password). GraphiQL: http://localhost:8000/graphql (the token goes into the Headers
panel: `{"Authorization": "Bearer <token>"}`).

Demo users (course passwords; a real project never publishes them):

| E-mail | Role | Password |
|--------|------|----------|
| admin@example.com | admin | admin-demo-password |
| aigerim@example.com | student (student 1) | aigerim-demo-pass |
| daniyar@example.com | student (student 2) | daniyar-demo-pass |
| asel@example.com | student (student 3) | asel-demo-password |

`seed.sql` also clears `users`: after it, always run `python seed_users.py`.

| File | What it does |
|------|--------------|
| `security.py` | Argon2id hashes (`password_hash`, `DUMMY_HASH`), issuing and reading the JWT |
| `auth.py` | `POST /auth/login`, the dependencies `get_optional_user`, `CurrentUser`, `AdminUser`, `can_access_student` |
| `main.py` | REST routes, `GET /me`, role and owner checks |
| `graphql_api.py` | GraphQL; the user in the context, `IsAuthenticated`, `IsAdmin`, `IsSelfOrAdmin` |
| `alembic/versions/0003_create_users.py` | the `users` table |
| `seed_users.py`, `check_users.py` | the four demo accounts and their self-check |
| `try_auth.py`, `try_timing.py`, `try_tokens.py`, `try_access.py`, `try_graphql_access.py` | checks of login, timing, tokens, REST and GraphQL permissions |
| `scan_routes.py`, `scan_graphql.py` | scanners of what is open without a token |

## Access matrix

The codes come from `python try_access.py` (14 of 14 as expected). The "—" cell: the
administrator has no student profile, so there is nobody to enroll "for yourself".

| Request | Anonymous | Student | Administrator |
|---------|-----------|---------|---------------|
| `GET /courses` | 200 | 200 | 200 |
| `GET /me` | 401 | 200 | 200 |
| `GET /enrollments` | 401 | 403 | 200 |
| `POST /enrollments`, for yourself | 401 | 201 | — |
| `POST /enrollments`, for another | 401 | 403 | 201 |

Before the checks of step 3 the same script gave 9 of 14: an anonymous caller read all
enrollments (200) and enrolled students (201), a student read everyone's enrollments
(200) and enrolled another student (201) — BOLA.

## Open spots

Found by `scan_routes.py` and `scan_graphql.py`; not closed in this lab.

| Route or field | Verdict | How to close it |
|----------------|---------|-----------------|
| `GET /` | by design: a health check with no data | no need to close it |
| `GET /courses` | by design: the catalog is open to everyone | no need to close it |
| `GET /courses/{id}` | by design: a public course page | no need to close it |
| `POST /courses/{id}/like` | a hole: an anonymous caller inflates the counter, any number of times | `CurrentUser`; a `likes` table with `UNIQUE (user_id, course_id)`: one like per user |
| `POST /students` | a hole: anyone creates student profiles and takes e-mails, so the real owner later gets 409 `email-taken` | `AdminUser`, or a registration that creates the account and the profile together and confirms the e-mail |
| `GET /students/{id}` | a hole: the profile with the e-mail of any student; the numbers go in a row, so all e-mails can be collected in a loop | `CurrentUser` + `can_access_student`; 403 (or 404, if the existence of a profile is a secret) |
| `GET /students/{id}/enrollments` | a hole: anyone reads which courses any student takes, although `GET /enrollments` is admin-only in the matrix | `CurrentUser` + `can_access_student`, the same rule as for the profile |
| `GET /stats/courses` | by design: counts per course, no personal data | no need to close it; if the numbers become a business secret, `AdminUser` |
| GraphQL `courses` | by design: the public catalog | no need to close it |
| GraphQL `course` | by design: a public course | no need to close it |
| GraphQL `student` | a hole: the name and enrollments of any student (the e-mail is closed) | `IsSelfOrAdmin` on the query or on the `name` field |
| GraphQL `enrollments` | a hole: all enrollments of all students, with names through `student` | `IsAdmin`, the same as `GET /enrollments` in REST |
| GraphQL `Course.enrollments` | a hole: through a public course anyone reaches its enrollments and the students' names | `IsAdmin` on the field, or replace it with a count |
| GraphQL `Student.enrollments` | a hole: the courses of any student | `IsSelfOrAdmin` on the field |
| GraphQL `enroll` | a hole: an anonymous caller enrolls any student in any course; in REST the same operation is closed, in GraphQL not | move the check into the service: `services.enroll(db, user, …)` with `can_access_student`, so both entrances share one rule |
| GraphQL `likeCourse` | a hole: the same as the REST like | `IsAuthenticated` + one like per user |

One more open field the scanner does not list: the `createStudent` mutation from the
Lab 8 bonus. Without a token it reached the service (`userErrors: INVALID_NAME` for the
name `N`), so it is the same hole as `POST /students` and is closed the same way.

## Threat table

| Where | What can break | How it is covered | How I checked |
|-------|----------------|-------------------|---------------|
| The login form | the answer or its time reveals whether an e-mail is registered; passwords are guessed | one text `Incorrect email or password` for every failure, 401 with `WWW-Authenticate: Bearer`; `authenticate` verifies `DUMMY_HASH` when the e-mail is unknown, so both cases cost one Argon2id hash | `try_auth.py` 6 of 6; experiment 2: 84.6 / 84.1 ms with `DUMMY_HASH`, 9.0 / 83.2 ms without it |
| Passwords and the key | a leaked table reveals passwords; a weak or committed key lets anyone sign tokens | `users.password_hash` is Argon2id (`m=65536,t=3,p=4`, a new salt each time, ~75 ms per hash); `SECRET_KEY` only in `.env` (in `.gitignore`), `Field(min_length=32)`, no default | `check_users.py` 4 of 4; experiment 1: no key — `Field required`, `short` — `String should have at least 32 characters` |
| Token and role | a forged or edited token is accepted; a demoted user keeps rights | `jwt.decode` with `algorithms=["HS256"]`, `issuer`, `require: exp, sub, iss`; `sub` must be an existing user; the role is read from `users` on every request | `try_tokens.py` 9 of 9 (3 of 9 with the signature check off: `alg none` got in as admin); experiment 4: the same token 200 → 403 right after `UPDATE users SET role` |
| Permissions on objects | a user touches another user's objects (BOLA); a forgotten route or field stays open | `require_admin` / `AdminUser`, `can_access_student` in `POST /enrollments`; in GraphQL permissions on the type field `Student.email` (nullable) | the matrix 14 of 14 (13 of 14 without the owner check, experiment 5); `try_graphql_access.py` 9 of 9 (7 of 9 in experiment 6); scanners: 8 REST routes and 8 GraphQL fields open, listed above |
| Cookie and Next.js | a script steals the token; a forged cookie opens a page | the token is only in the `session` cookie: `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, `maxAge` 900; `proxy.ts` checks only that the cookie exists, `verifySession()` asks `GET /me` next to the data | browser check: `document.cookie` is `""`, the flags as listed; experiment 7: a forged cookie → API `GET /me 401` → redirect; without `verifySession()` the forged cookie opened the page (200) |
| Logout and lifetime | a stolen token keeps working | `exp` = 15 minutes; "Log out" deletes the cookie | experiment 8: the token copied before "Log out" still gave `GET /me` 200 after it |

Deliberately not closed:

- Limiting login attempts. There is no limit: guessing runs at about 85 ms per attempt. The counter of failed attempts must live in a store shared by all server processes (a database table or Redis, with a time window): a counter in the process memory is separate for every worker and disappears on a restart, so several processes multiply the allowed attempts. A limit per e-mail alone is a bad idea: anyone can lock out another person by failing on their address on purpose, and a slow guesser simply moves to other addresses. Better a limit per IP and per e-mail together, with a growing delay instead of a hard lock. The price is one more read and write on every login.
- The token after "Log out". I would choose `token_version`: an integer column in `users`, the version goes into the token, `logout-all` increases it. We already read the user from the database on every request, so the check costs nothing extra; it revokes all of a user's tokens at once, but not one device separately. Revoking a single device would need short access tokens plus refresh tokens stored in the database (one more table and a refresh request every 15 minutes) or a `jti` blacklist (a lookup on every request).

What "Log out" guarantees: the token disappears from this browser, and the site no longer
considers you logged in there. What it does not guarantee: a copy of the token made before
the logout keeps working for up to 15 minutes, until `exp`.

## Experiment log

| No. | Experiment | What I saw | Cause | How I fixed it |
|-----|------------|------------|-------|----------------|
| 1 | no key, a short key; two hashes of one password | no key: `ValidationError … secret_key Field required`; `SECRET_KEY=short`: `String should have at least 32 characters`. Hashing took 72–77 ms; the hash is `argon2id` / `v=19` / `m=65536,t=3,p=4` / salt / hash; two hashes of one password differ (`h1 == h2` is False), both pass `verify`, a wrong password fails | `secret_key` is a required `Field(min_length=32)`: the application refuses to start rather than sign tokens with a weak or known key (a key `"secret"` in the code would let anyone who sees the code forge tokens). The salt is new every time and stored in the string itself. SHA-256 is unsuitable because it is fast: billions of guesses per second on a GPU, while Argon2id costs 64 MiB and ~75 ms per guess | restored the key from `.env` |
| 2 | login time with and without `DUMMY_HASH` | with it: unknown e-mail 84.6 ms, known 84.1 ms; without it (early `return None`): unknown 9.0 ms, known 83.2 ms — about 9 times faster | without a user there was no hash to verify, so the answer came before the Argon2id work; the time reveals which e-mails are registered even though the text is the same | restored `authenticate`: the medians are close again (83.7 / 84.2 ms) |
| 3 | nine forged tokens; signature check turned off | 9 of 9 with our `jwt.decode`; with `options={"verify_signature": False}`: 3 of 9 — expired, another key, another issuer, no `exp` gave 200 as Aigerim; the edited payload and `alg: none` gave 200 as `admin@example.com`; `sub="abc"` and `sub="999"` stayed 401 | without the signature PyJWT checks nothing (neither `exp` nor `iss`); the two remaining 401 come from `int()` and `db.get`. The most important protection is the signature with `algorithms=["HS256"]` named by the server: without it a token anyone can write gets in as the administrator | restored `security.py`: 9 of 9. The token itself is readable without a key: header `{"alg": "HS256", "typ": "JWT"}`, payload `{"sub": "2", "iss": …, "iat": …, "exp": …}`, `exp − iat = 900`, a 43-character signature — so nothing secret goes into it |
| 4 | the role changes in the database, the token is the same | the administrator's token: `GET /enrollments` 200 → after `UPDATE users SET role = 'student'` 403 → after the role is back 200. Aigerim's token: 403 → raised to admin 200 → back 403 | the token says only who you are; the role is read from `users` by `get_optional_user` on every request. The price is one `SELECT` on `users` per request (visible in `try_n_plus_1.py`: 4 queries instead of 3) | restored the roles. For a service where admins leave once a year the role could sit in the token; for a bank it must come from the database (or the token must live minutes) |
| 5 | the owner check in `POST /enrollments` removed | `try_access.py` 13 of 14: the cell "for another / student" became `201 (want 403)`; Aigerim's token enrolled Daniyar: 201, `id 20`, and `enrollments` shows `Daniyar Bekov · web-security` with no trace of who did it | the route trusted `studentId` from the body (BOLA). Unlike experiment 3, the token was genuine: authentication worked, authorization was missing. It can be traced only through the server log and the token's `sub` | deleted the record, restored the check: 14 of 14 |
| 6 | the path closed, not the field; the closed field not nullable | a: `email: str` without a permission, only `students` closed — 7 of 9: `student(2)` gave Daniyar's e-mail to Aigerim, `enrollments → student.email` "4 shown, 0 hidden". b: the permission on `email: str` (non-null) — 7 of 9 with `?`: `student(2)` gave `{"student": null}` with the error at `["student", "email"]`; `enrollments(limit: 4) { student { name email } }` gave `data: null`, path `["enrollments", 2, "student", "email"]` | a: the same type is reached by other paths (`student`, `enrollments → student`), the closed root query does not cover them. b: a null in a non-null field propagates to the nearest nullable parent: first the student lost its allowed name, then the whole list was lost | restored `email: str \| None = strawberry.field(permission_classes=[IsSelfOrAdmin])`: 9 of 9. The protection sits on the field of the type, not on the path to it |
| 7 | a forged cookie; protection only in `proxy.ts` | a: without a cookie 307 → `/login` and nothing in the API log; with `session=forged.token.value` also 307 → `/login`, but the API log shows `GET /me 401`. b: the page without `verifySession()`: no cookie 307, forged cookie **200** with "Secret account data" | `proxy.ts` only checks that a cookie named `session` exists; the real check is `verifySession()`, which presents the token to the API. With the check only in `proxy.ts`, any made-up string opens the page | restored `app/account/page.tsx`: the forged cookie gives 307 again. Every page or Server Action that works with user data must call `verifySession()` itself, next to the data |
| 8 | the token after "Log out" | after "Log out" the cookie disappeared and `/account` redirects to `/login`, but the copied token still gave `GET /me` 200 `{"id":2,"email":"aigerim@example.com",…}` | the token is self-contained: the server keeps no list of issued tokens, so deleting the cookie does not revoke it; it works until `exp`, up to 15 minutes after login | nothing to restore. Two measures that reduce the risk: a short lifetime with refresh tokens, and `token_version` ("log out on all devices") |

The browser check of step 5 (headless Edge driven through DevTools): `/account` without a
cookie → `/login`; a wrong password → "Invalid e-mail or password", the e-mail stays, the
password is cleared; the right password → `/account` with "aigerim@example.com · role:
student"; the `session` cookie starts with `eyJ`, `HttpOnly` true, `Secure` true,
`SameSite` Lax, `Path` /, expires in 900 s; `document.cookie` is `""`; "Log out" → `/login`
and the cookie is gone; `/account` again → `/login`. With the token in `localStorage`
any script on the page (an XSS) could read and send it away; an httpOnly cookie is
invisible to JavaScript.

## Decisions

- The role is read from the database on every request instead of sitting in the token. We pay one `SELECT` on `users` per request with a token (`try_n_plus_1.py` shows 4 queries instead of 3); we get instant changes: a demoted administrator gets 403 on the very next request with the same token (experiment 4), and a deleted user gets 401. A role inside the token would stay valid until `exp`.
- The closed GraphQL field allows null, and the permission hangs on the field of the type. The field, because GraphQL reaches the same `Student` by several paths (`student`, `enrollments → student`), and a check on one root query left the others open (experiment 6a). Null, because a denied non-null field nulls its parent: the client lost the allowed name and then the whole list because of one hidden e-mail (experiment 6b).
- `proxy.ts` checks only that a cookie exists, while `verifySession()` stands next to the data. The first check cannot verify the token without calling the API, so a made-up value passes it (experiment 7b opened the page with `session=forged.token.value`); it only saves an anonymous visitor a render. The real check asks the API, which verifies the signature, the expiry and the user; it stands in the page so that a new page that forgets it fails instead of opening.

## Bonus

This section exists only on the `lab9-extras` branch; `main` is the submitted version without the bonuses.

### 1. Closed by default: a router with a dependency

A demonstration route `/secret` in `APIRouter(dependencies=[Depends(get_current_user)])`: without a token `401`, `www-authenticate: Bearer`, Problem Details `"detail": "Not authenticated"`; with Aigerim's token `{"ok": true}`. `scan_routes.py` showed the row `GET /secret  401  200  200`, and the route was not in the "open without a token" list — it got the check without a single line in the route itself. The route was removed after the experiment. Into such a router I would move everything that works with personal data: `GET /me`, `GET /enrollments`, `POST /enrollments`, `GET /students/{id}`, `GET /students/{id}/enrollments`, `POST /courses/{id}/like`, `POST /students`; outside it, deliberately public, stay `GET /`, `GET /courses`, `GET /courses/{id}`, `GET /stats/courses` and `POST /auth/login`. Then a new route is closed unless it is put outside on purpose.

### 2. Hashes get old: verify_and_update

Daniyar's hash was replaced with an "outdated" one, `$argon2id$v=19$m=1024,t=1,p=1$…` (1 MiB, one pass, one thread). `authenticate` now calls `password_hash.verify_and_update` and saves the new hash only when the user exists, the password is right and a new hash came back. A wrong password (401) left the old hash; the first successful login replaced it with `$argon2id$v=19$m=65536,t=3,p=4$…`; the second login did not change it. `try_auth.py` 6 of 6, `try_timing.py` still 84.7 / 85.7 ms. The update happens at login because it is the only moment the server has the password as plain text: a hash cannot be "re-hashed" without it. Users who never log in keep the weak hashes; for them the options are forcing a password reset after some time or wrapping the old hash in a new one.

### 3. Log out on all devices: token_version

`users.token_version` (migration `0004`, one `add_column` with `server_default 0`); the token carries `ver`; `get_optional_user` rejects a token whose `ver` differs from the row; `POST /auth/logout-all` increases the number. Right after the edits `try_tokens.py` gave 8 of 9 — the "valid token" had no `ver` and got 401; with `"ver": 0` in its claims it is 9 of 9 again. Aigerim's token: `/me` 200 → `POST /auth/logout-all` 204 → the same token 401 `Invalid or expired token`; `token_version` became 1 for her and stayed 0 for the others; a new login gave a token with `ver: 1` that works. `try_auth.py` 6 of 6, `try_access.py` 14 of 14. There is no extra query: the user row is read on every request anyway. "Log out on all devices" now guarantees that every token issued before it stops working at once; it still can't revoke the token of a single device — all of the user's tokens share one version. The frontend "Log out" button would call `POST /auth/logout-all` with the token from the cookie (in the `logout` Server Action) before deleting the cookie. Returning to `main`: `alembic downgrade 0003`, then `git switch main`, then `python seed_users.py`. The order matters: run on this branch, `seed_users.py` fails with `UndefinedColumn: column users.token_version does not exist`, because the model still has the column that the downgrade removed (the transaction rolls back, the users stay as they were).
