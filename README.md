# SUNN FindIt - A Simple Lost-and-Found Application

A small PHP + MySQL web app for SUNN students to report lost belongings, report found
items, and browse/search reports in one place.

## Three core features (from the proposal)
| Feature | Where |
|---|---|
| Report an item (name, description, category, location, date, type) | `Report item` (login required) |
| Update item status (claimed / recovered) | Item details, governed by the claim rules below |
| Browse and search by item name or category | `Browse` (open to everyone) |

## Four screens (wireframes)
1. **Home** `index.php?r=home`  2. **Item list** `?r=items`  3. **Report item** `?r=report`  4. **Item details** `?r=item&id=...`
Extra pages: `register`, `login`, `account` (my reports, my claims, review queue).

## User validation
* Registration checks: full name, student ID format (`STUDENT_ID_REGEX` in config), valid and unique e-mail,
  unique student ID, password 8+ chars with a letter and a number, matching confirmation.
* Optional `ALLOWED_EMAIL_DOMAINS` in `config/config.php` limits sign-up to school e-mails.
* Passwords stored with `password_hash`; session ID regenerated on login; 5 wrong passwords = 5-minute lock.
* New accounts are always **students**. To create staff/admin, open phpMyAdmin -> `users` -> change `role`.
* Limitation kept from the proposal: no link to the official SUNN student database.

## Rules for marking items as claimed
| # | Rule |
|---|---|
| R1 | Only logged-in users can report items or request a claim. Browsing is open. |
| R2 | A **found** item becomes *Claimed* only when a claim request is **approved** by the finder who posted it, or by staff/admin. |
| R3 | Any logged-in student except the finder may send a claim request with proof of ownership (10-500 characters). Staff review, they do not claim. |
| R4 | One pending request per student per item. Approving one request automatically rejects the others. |
| R5 | A **lost** item becomes *Recovered* only when marked by the owner who reported it, or staff/admin. |
| R6 | Only staff/admin can reopen a closed report. |
| R7 | Contact details and claim proofs are visible only to logged-in users / the finder / staff. |

## Stored data (tables)
`users` (account + role) - `categories` - `items` (report, reporter_id, status, claimed_by) - `claims` (request, proof, decision, decided_by).

## Limitations (as in the proposal)
Campus use only - no chat/messaging - manually entered data - no connection to the official SUNN database -
sample data in `database/seed_demo.sql` (demo password for all demo accounts: `Demo@1234`; delete them before real use).

## Structure
```
index.php               front controller (routes)
config/                 config.php (DB + validation settings), database.php (PDO)
app/core/               helpers.php, auth.php (login + claim rules)
app/models/             Item, User, Claim (all SQL)
app/controllers/        Item, Auth, Claim, Account
app/views/              layouts, pages, items, auth, account
public/assets/          css, js, img
database/               schema_infinityfree.sql, schema.sql (XAMPP), seed files
```

## Run locally (XAMPP)
1. Copy the folder to `htdocs/sunn_findit`.
2. Import `database/schema.sql`, optionally `seed_demo.sql`.
3. In `config/config.php` set `DB_HOST='localhost'`, `DB_NAME='sunn_findit'`, `DB_USER='root'`, `DB_PASS=''`.

Deploying to InfinityFree: see `DEPLOY_INFINITYFREE.md`.
