# PHP---ShastaCollege

**New here? Read [HOW-TO.md](HOW-TO.md)**: what every PHP file does, how to run it, everyday tasks, testing,
deploying and troubleshooting.

Shasta College assignment: email notification sign-up and login for the Be Fierce NFL Predictor, plus the
other PHP code from the project. All PHP is collected here.

| Folder | What it is | Copied from |
|---|---|---|
| `lab-site/` | Latest source of the PHP site on the Windows Server 2022 lab web server (IIS + PHP + SQLite): guestbook and poll (`public/index.php`), NFL Predictor email alert sign-up (`public/alerts.php`), the admin login for alert subscribers (`public/admin.php`), shared code in `app/`, the mail sender (`app/send-mail.ps1`) and the data disk setup script | `alanray31/windows-server-2022-lab`, `main` at `801f592`, folder `site/` (tests from `tests/`) |
| `cloud/web01-labsite/` | Exact copy of the code running in AWS on `ucertify-ws22-web01` (`C:\LabSite`), checked file by file with SHA-256 against the live server on December 11, 2026 | The live server. Two files there (`public/index.php`, `public/style.css`) are an older version than `lab-site/` (commit `09079ea`); the newer ones haven't been deployed yet |
| `professor-portal/` | Read-only portal for professors: lists the project's source files and serves them after a Cognito sign-in | `alanray31/be-fierce.com`, branch `feature/shasta-college-professor-access` at `66708ec` |
| `docs/PHP_PORTAL_ARCHITECTURE.md` | Design notes for the professor portal | `alanray31/awsrepo`, branch `feature/shasta-college-professor-access` at `af24bfe` |

## Not copied, on purpose

- The database (`S:\data\site.db` on web01): it holds subscriber email addresses and admin password hashes.
- Dated backup files on the server (`*.bak-2026...`), which are earlier versions of files already here.
- No secrets, passwords or keys are in this repository. Configuration such as the signing key and mail
  settings is read on the server at run time.

## Checks

```bash
for f in $(find . -name '*.php'); do php -l "$f"; done   # all files pass
php professor-portal/tests/professor_portal_test.php    # passes
```

`lab-site/tests/*.py` are copies of the lab repository's tests and expect that repository's folder layout;
run them there.

The deployable versions still live in their own repositories: the lab site is deployed from
`windows-server-2022-lab`, the professor portal from `be-fierce.com`. Changes made here are not deployed
automatically.
