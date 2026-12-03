# school-app

| No. | Name                         | NRP        |
| --: | ---------------------------- | ---------- |
|   1 | Ahmad Farras Favian Al Efasi | 5025251005 |

## Student management web app in Go, built from 2 modules:

- **Session 12** – relational CRUD (JOIN, FOREIGN KEY), SQL injection demo, bcrypt login, server-side sessions, admin/staff roles, user management.
- **Session 13** – secure JSON API, CSRF tokens, login rate limiting, idle session expiry, security headers, body-size limit, server timeouts.

Stack: Go 1.22+, net/http, html/template, database/sql, MariaDB/MySQL (XAMPP), Bootstrap 5.

## Run

1. Start MySQL in XAMPP, open phpMyAdmin and run `setup.sql`.
2. In this folder:
   ```
   go mod tidy
   go run ./cmd/seedadmin    # creates admin / admin123
   go run .
   ```
3. Open http://localhost:8080 and log in as `admin` / `admin123`.

## Features

| Area | What it does |
|---|---|
| Web pages | Dashboard (JOIN), add/edit student with major dropdown, user management (admin only) |
| Roles | `admin` can delete students and manage users; `staff` cannot (enforced on the server) |
| JSON API | `POST /api/login`, `GET /api/me`, `GET /api/majors`, `GET/POST /api/students`, `GET/PUT/DELETE /api/students/{id}` |
| CSRF | Per-session token in hidden form fields / `X-CSRF-Token` header; delete is POST-only |
| Rate limit | 5 failed logins per minute per IP, then `429` with `Retry-After` |
| Session expiry | 30-minute idle timeout |
| Hardening | Security headers, 1 MB body limit, server timeouts, `SECURE_COOKIES=1` switch |

## API quick test (Command Prompt)

```
curl -i -c cookies.txt -d "{\"username\":\"admin\",\"password\":\"admin123\"}" http://localhost:8080/api/login
curl -i -b cookies.txt -H "X-CSRF-Token: PASTE_TOKEN" -d "{\"nim\":\"5551\",\"name\":\"Tok\",\"major_id\":1}" http://localhost:8080/api/students
```

Write requests (POST/PUT/DELETE) need the `csrf_token` returned by login in the `X-CSRF-Token` header.

## Notes

The default `admin123` password is for local classroom use only. The deliberately vulnerable `/unsafe-delete` demo and the `cmd/evil` attack site from the tutorials are not included.
