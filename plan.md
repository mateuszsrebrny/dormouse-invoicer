# Invoicer – Implementation Plan (Android / Termux)

## 1. Overview

This project delivers a **fully mobile (Android-only)** invoicing and expense-record system, operated via **Termux** (CLI-first), with automation for:

- Monthly outgoing invoices (PDF generation + emailing)
- Incoming cost invoices (photo capture + filing + emailing)
- Full auditability via git history
- Two Gmail senders (work vs private)
- No desktop dependency at runtime

Development happens on **regular Linux**, with **GitHub Actions** for CI.  
Runtime happens on **Android (Termux)**.

---

## 2. Repository layout (two-repo model)

### Repo A — `invoicer-tooling` (code)
Purpose:
- CLI application
- Tests
- CI (GitHub Actions)
- Documentation

Contents:
```
invoicer-tooling/
├── src/invoicer/
├── tests/
├── pyproject.toml
├── README.md
├── plan.md
└── .github/workflows/ci.yml
```

Characteristics:
- No accounting data
- No secrets
- Gmail API calls mocked in tests
- Can be public or private

---

### Repo B — `accounting-records` (data)
Purpose:
- Source of truth for invoices, costs, audit logs
- Private

Contents:
```
accounting-records/
├── config/
│   ├── customers.yaml
│   ├── defaults.yaml
│   └── email.yaml
├── invoices/
├── costs/
└── README.md
```

Characteristics:
- Versioned with git
- Uses git-lfs for PDFs and images
- OAuth tokens stored **outside repo** (Termux home)

---

## 3. Target platform

### Runtime
- Android
- Termux
- Optional:
  - Termux:Widget (home screen buttons)
  - Termux:API (future niceties)

### Development
- Linux (Ubuntu/Fedora/etc.)
- Python
- GitHub Actions for CI

### External services
- Gmail API (two accounts)
- Git remote (GitHub / GitLab / Gitea)

---

## 4. Core use cases

### UC1 — Monthly outgoing invoice

**Flow**
1. User runs `invoicer invoice new`
2. Prompts:
   - month (default: previous)
   - hours
   - customer (default: last used)
   - rate (default; override allowed)
3. Tool generates:
   - `invoice.yaml`
   - `invoice.pdf`
   - `audit.yaml` (hash + timestamps)
4. User runs `invoicer invoice send`
5. Tool sends:
   - to customer from **work Gmail**
   - to accountant from **private Gmail**
6. Audit log updated with Gmail message IDs
7. Git commit created (push optional)

**Requirements**
- Idempotent: sending twice must be prevented unless `--force`
- Offline-safe: creation works without network

---

### UC2 — Cost invoice (photo)

**Flow**
1. User takes photo on Android
2. User runs `invoicer cost add`
3. Prompts:
   - date (default: today)
   - shop
   - service/category
   - image path
4. Tool:
   - renames to `YYYYMMDD-shop-service.jpg`
   - moves into repo
   - creates metadata + audit files
5. Tool emails accountant from **private Gmail**
6. Git commit created

**Requirements**
- Filename collision handling (`-01`, `-02`, …)
- No OCR (explicitly out of scope)

---

## 5. Repository data design (records repo)

### Invoice structure
```
invoices/2025/2025-11/
├── invoice.yaml
├── invoice.pdf
└── audit.yaml
```

- `invoice.yaml`: inputs + computed totals
- `audit.yaml`: hashes, timestamps, Gmail message IDs

---

### Cost structure
```
costs/2025/
├── 20251103-amazon-software.jpg
├── 20251103-amazon-software.meta.yaml
└── 20251103-amazon-software.audit.yaml
```

---

## 6. CLI design

Single entry command: `invoicer`

### Core commands
- `invoicer init`
- `invoicer invoice new`
- `invoicer invoice build`
- `invoicer invoice send`
- `invoicer cost add`
- `invoicer cost send`
- `invoicer status`
- `invoicer git commit`
- `invoicer git push`

### Mandatory flags
- `--dry-run` for **all** commands that:
  - send email
  - modify git state
  - move files

---

## 7. Email architecture

### Accounts
- **Work Gmail** → customer invoices
- **Private Gmail** → accountant (all emails)

### Implementation rules
- Gmail API (OAuth)
- Two tokens:
  - `~/.config/invoicer/tokens/work.json`
  - `~/.config/invoicer/tokens/private.json`
- No SMTP

### Audit requirements
- Store Gmail `messageId`
- Never mark as sent unless API confirms success

---

## 8. Git & audit rules

- git-lfs for:
  - `*.pdf`
  - `*.jpg`
- Each user action results in:
  - deterministic files
  - explicit git commit
- No silent state changes

---

## 9. Testing strategy

### Unit tests (CI)
- Slugification & filenames
- Date/month parsing
- Invoice calculations
- Config validation
- Audit schema validation

### Integration tests (CI)
- Filesystem operations (temp dirs)
- Git operations (temp repos)
- Duplicate handling
- Idempotency

### Gmail tests
- **Mocked only** in CI
- Manual E2E test required before real usage

### Mandatory features for testability
- `--dry-run`
- deterministic outputs
- no hidden side effects

---

## 10. GitHub Actions (CI)

CI runs:
- unit tests
- integration tests
- linting (optional)

CI must **never**:
- send email
- require OAuth tokens
- touch real accounting data

---

## 11. Android / Termux deployment

### Installation
- Clone tooling repo
- `pip install .`
- Clone accounting-records repo
- Set `INVOICER_HOME` env var

### Runtime constraints
- No Linux-only assumptions
- All Android paths configurable
- Termux storage access via `termux-setup-storage`

---

## 12. Termux UX

Optional but recommended:
- Termux:Widget shortcuts:
  - New Invoice
  - Send Invoice
  - Add Cost
  - Push Records

Widgets call thin wrapper scripts only.

---

## 13. Failure handling (must-have)

| Failure | Expected behavior |
|------|----------------|
| Gmail send fails | No audit marked as sent |
| Git commit fails | State marked pending |
| Duplicate send | Refused unless `--force` |
| Partial write | No corrupt files left |

---

## 14. Definition of Done (MVP)

- ✅ Android-only operation
- ✅ Invoice PDF generation
- ✅ Dual Gmail automation
- ✅ Cost photo ingestion
- ✅ Git-backed audit trail
- ✅ CI-tested core logic
- ✅ Dry-run everywhere

---

## 15. Explicit non-goals

- OCR
- GUI / native Android app
- Multi-device sync conflict resolution
- Tax logic beyond simple totals

---

## 16. Guiding principle

> Accounting automation must be **boring, explicit, and auditable**.  
> If the user cannot reconstruct what happened from git history, it is a bug.
