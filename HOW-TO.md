# How-to: the PHP in this project

This guide explains what every PHP file here does, how the pieces fit together, and how to run, test,
change and deploy them. Start with "What PHP does here" if you're new to the project.

## Contents

1. What PHP does here
2. How a request flows
3. File by file: the lab site
4. File by file: the professor portal
5. The database
6. Security built into the code
7. Run it on your own computer
8. Everyday tasks
9. Test it
10. Deploy a change
11. Troubleshooting

---

## 1. What PHP does here

PHP is a programming language that runs **on the web server**. When someone opens a page, the server runs the PHP
file, which reads or saves data and then builds the HTML page that the browser receives. Visitors never see the
PHP code itself, only its output.

In this project PHP powers two things:

| Part | Address | What it does |
|---|---|---|
| **Lab site** | `https://alerts.be-fierce.com` (Windows Server 2022, IIS) | A poll and a moderated guestbook; sign-up for **Be Fierce NFL Predictor email alerts**; an **admin login** (for Professor Ronald Deardorff and the owner) to see sign-up counts; and command-line tools that queue and send the alert emails |
| **Professor portal** | `review.be-fierce.com` (planned; AWS Lambda) | A read-only site where professors sign in (with a one-time code) to review the project's source files |

## 2. How a request flows

### Lab site

```
Browser ──HTTPS──> CloudFront (alerts.be-fierce.com) ──> IIS on ucertify-ws22-web01
                                                          └─ PHP (C:\PHP\php.exe, FastCGI)
                                                              ├─ public\*.php  (pages people can open)
                                                              └─ app\*.php     (shared code, not reachable from the web)
                                                                  └─ SQLite database on drive S: (S:\data\site.db)
```

Every 2 minutes a scheduled task (`LabSite-SendAlertMail`) runs `app\send-mail.ps1`. It:

1. downloads the public predictor feed `https://be-fierce.com/nfl/data.json`,
2. asks `app\outbox.php` to queue an alert for any game that kicks off in about an hour,
3. sends waiting emails through Amazon SES using the server's own AWS role (no stored passwords or keys),
4. marks each email sent or failed.

### Professor portal

```
Browser ──> API Gateway (Cognito sign-in with a one-time code) ──> Lambda running PHP ──> public/index.php
                                                                                        └─ src/Portal.php
```

`Portal.php` only serves files listed in `data/source-index.json`, and checks that each file's fingerprint
(SHA-256) matches what was approved before it shows it.

## 3. File by file: the lab site

`lab-site/` is the latest source. `cloud/web01-labsite/` is the exact copy running on the server today (two files there
are an older version; see the README).

### `public/` – pages people can open

| File | What it does |
|---|---|
| `index.php` | Home page. Shows the poll ("Which topic is most useful?") and the guestbook. Saves a vote or a message (messages wait for review), and answers `/?health=1` with `ok` for monitoring |
| `alerts.php` | NFL Predictor alerts sign-up. Takes an email address and a consent tick, sends a confirmation link, and handles the confirm and unsubscribe links in emails. Each confirm or unsubscribe shows a button first, so email scanners that open links can't act on them |
| `admin.php` | Admin sign-in. First-time setup from an emailed link (choose a password), sign-in and sign-out, and a summary: confirmed, waiting and unsubscribed counts, emails waiting to send, and the latest sign-ups with addresses partly hidden |
| `style.css`, `alerts.css` | Page styles |
| `web.config` | IIS settings: `index.php` is the default page, folder listing off, only GET/HEAD/POST allowed, request size limits |

### `app/` – shared code (outside the web root, so it can't be opened in a browser)

| File | What it does |
|---|---|
| `lib.php` | Shared by the home page and the moderation tool. Opens the SQLite database and creates its tables, signs form tokens (HMAC with a random key the server creates once), cleans text, and enforces rate limits (per visitor and for the whole site) |
| `alerts.php` | Everything for email alerts and admins: sign-up, confirm, unsubscribe, the email queue, pregame alert timing (about 1 hour before kickoff, never more than 30 minutes late), admin invitations, password rules, sign-in with lockout, and sessions |
| `outbox.php` | Command-line tool (refuses web requests). `pregame <file>` queues alerts, `export` lists emails to send, `done` and `fail` record results, `invite <email> <name>` creates an admin and emails a setup link |
| `moderate.php` | Command-line tool to review guestbook messages: `list`, `approve <id>`, `reject <id>` |
| `send-mail.ps1` | PowerShell script run by the scheduled task (see section 2) |

### `setup/`

| File | What it does |
|---|---|
| `data-disk.ps1` | Connects the separate data disk as drive `S:`. Formats it only if it's completely blank, so data survives rebuilding the server |

### `tests/`

Python tests copied from the lab repository. They expect that repository's folder layout, so run them there.

## 4. File by file: the professor portal

| File | What it does |
|---|---|
| `public/index.php` | Entry point on Lambda. Reads the signed-in user's details from the request, passes the request to `Portal`, and sends the response. Errors are logged and visitors see a short message |
| `src/Portal.php` | The portal. Routes: `/` (sign-in page), `/auth/callback`, `/api/projects` (project overview), `/api/source?id=...` (one approved file), `/api/health` (service checks). Only GET is allowed; only professors can read sources; files must be in the index and match their fingerprint |
| `public/index.html`, `public/assets/portal.js`, `portal.css` | The page in the browser: sign-in through Cognito, then browse projects and files |
| `data/source-index.json` | The approved list of files (repository, path, commit and SHA-256 fingerprint) |
| `tests/professor_portal_test.php` | Tests for access rules, fingerprint checks, path tricks and routing |

## 5. The database

The lab site uses one SQLite file, `S:\data\site.db` on the server (`data/site.db` locally, or wherever
`LAB_DATA_DIR` points). The code creates the tables itself the first time it runs.

| Table | Holds |
|---|---|
| `messages` | Guestbook messages and their status: pending, approved or rejected |
| `votes` | One vote per visitor (a random visitor ID in a cookie, not a name or IP address) |
| `limits` | Rate-limit counters with expiry times |
| `settings` | The server's random signing key |
| `subscribers` | Alert sign-ups: email, status, dates, confirm and unsubscribe tokens |
| `outbox` | Emails waiting to be sent, with tries and errors |
| `admins`, `admin_sessions`, `admin_log` | Admin accounts (passwords stored only as hashes), active sessions and a sign-in log |

The database is **not** in this repository, because it holds subscriber emails and password hashes.

## 6. Security built into the code

- **Forms can't be submitted from other sites:** every form carries a signed token tied to the visitor's cookie.
- **Spam traps:** a hidden "Leave this blank" field that people never fill in, plus rate limits.
- **Output is escaped:** everything shown on a page goes through `h()` (`htmlspecialchars`), so code can't be injected.
- **SQL injection is prevented:** every query uses prepared statements (`query($sql, $values)`).
- **Passwords:** at least 12 characters, stored with PHP's password hashing; 5 wrong tries lock the account for 15 minutes; sessions end after 30 idle minutes.
- **Cookies:** `__Host-` prefix, Secure, HttpOnly, SameSite=Strict.
- **Headers:** a strict Content-Security-Policy, `X-Frame-Options: DENY`, `nosniff` and `no-store`.
- **Command-line tools refuse web requests** (`PHP_SAPI !== 'cli'` returns 404).
- **No secrets in the code:** the signing key is created on the server; email is sent with the server's AWS role.

## 7. Run it on your own computer

You need PHP 8.1 or newer with the `pdo_sqlite` extension (`php -m` lists the extensions you have).

**Mac:** `brew install php` · **Windows:** download PHP from windows.php.net and add it to PATH · **Linux:** `sudo apt install php-cli php-sqlite3`

```bash
git clone https://github.com/alanray31/PHP---ShastaCollege.git
cd PHP---ShastaCollege
mkdir -p data
LAB_DATA_DIR=$PWD/data php -S 127.0.0.1:8080 -t lab-site/public
```

On Windows PowerShell:

```powershell
$env:LAB_DATA_DIR = "$PWD\data"; php -S 127.0.0.1:8080 -t lab-site\public
```

Open http://127.0.0.1:8080 for the poll and guestbook, `/alerts.php` for sign-up and `/admin.php` for the admin page.
The pages work locally. Some cookies use the `__Host-` prefix, which browsers only accept over HTTPS, so submitting
forms may say the page expired when you test over plain http.

## 8. Everyday tasks

Run these on the server (`C:\LabSite`) or locally with `LAB_DATA_DIR` set.

| Task | Command |
|---|---|
| See guestbook messages waiting for review | `php app/moderate.php list` |
| Approve or reject one | `php app/moderate.php approve 12` / `php app/moderate.php reject 12` |
| Invite an admin (emails a setup link that works once, for 72 hours) | `php app/outbox.php invite ronald@example.edu "Ronald Deardorff"` |
| See emails waiting to send | `php app/outbox.php export` |
| Queue pregame alerts by hand from a saved feed | `php app/outbox.php pregame data.json` |
| Pause or resume alert emails (server) | `Disable-ScheduledTask LabSite-SendAlertMail` / `Enable-ScheduledTask LabSite-SendAlertMail` |
| Check the site is up | open `https://alerts.be-fierce.com/?health=1`, which should say `ok` |

## 9. Test it

```bash
for f in $(find . -name '*.php'); do php -l "$f"; done      # syntax check of every PHP file
php professor-portal/tests/professor_portal_test.php       # professor portal tests
```

The lab site's own tests (`tests/test_alerts.py`, `tests/test_site.py`) run in the `windows-server-2022-lab`
repository with `python3 -m unittest discover -s tests -v`.

## 10. Deploy a change

This repository is a collected copy for the assignment. The live code is deployed from its home repositories:

- **Lab site:** change it in `alanray31/windows-server-2022-lab` (folder `site/`) and merge it there. Then run
  `scripts/lab.sh plan`, review it, and run `scripts/lab.sh build`, which updates the web server through Terraform.
  The database is on its own disk and is kept. Then copy the updated files back here.
- **Professor portal:** change it in `alanray31/be-fierce.com` (`backend/professor-portal/`). It goes live after the
  portal's Terraform (`infra/academic-review.tf`) has been applied; see that repository's README.

After a deploy, refresh `cloud/web01-labsite/` so it still matches the server. Compare file fingerprints with
`Get-FileHash C:\LabSite\... -Algorithm SHA256` on the server and `sha256sum` here.

## 11. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| "The site is temporarily unavailable." | PHP couldn't open the database. On the server, check that drive `S:` is online and `S:\data` exists (`setup/data-disk.ps1`); locally, check `LAB_DATA_DIR` |
| "The page expired. Please try again." | The form token didn't match the visitor cookie: cookies are off, the page was open too long, or you're testing over plain http |
| Alert emails aren't arriving | Check that the task `LabSite-SendAlertMail` is Ready, look in `C:\LabSite\logs\send-mail.log`, and run `php app/outbox.php export` for stuck emails. SES must be out of sandbox mode to email any address |
| Admin account locked | Wait 15 minutes, or ask the owner to send a new invite |
| `could not find driver` | The `pdo_sqlite` extension is missing: enable `extension=pdo_sqlite` in `php.ini` |
