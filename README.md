# Entra ID Privileged Access Reviewer

Reviews privileged directory-role assignments in Microsoft Entra ID, flags
**stale and over-privileged admin access**, and maps every finding back to the
compliance control it speaks to (SOC 2, ISO 27001, NIST 800-53).

Access reviews are usually a manual, spreadsheet-driven scramble at audit time.
This turns the recurring question — *who has standing admin access, and should
they?* — into a repeatable, testable job you can run on a schedule.

## What it checks

| Finding | Rule | Severity |
| --- | --- | --- |
| Stale privileged access | Privileged role holder with no interactive sign-in past the threshold (default 90 days), or none on record | medium / high |
| Guest with privileged role | External guest account holding a privileged directory role | high |
| Excessive Global Admins | More Global Administrators than the recommended ceiling | high |

Each finding carries its related controls, e.g. stale access maps to
**SOC 2 CC6.3**, **ISO 27001:2022 A.5.18**, and **NIST 800-53 AC-2(3)**.
See [`docs/sample-report.md`](docs/sample-report.md) for example output.

## How it works

```
directoryRoles ──▶ members ──▶ enrich w/ signInActivity ──▶ rules ──▶ report (md + csv)
        (Microsoft Graph, app-only auth via MSAL)
```

The rule logic in `reviewer.py` is written as pure functions, so it is
unit-tested against fixtures with no live tenant or credentials required.

## Setup

1. **Register an app** in Entra ID (App registrations → New registration).
2. Grant it these **application** Microsoft Graph permissions and admin-consent them:
   - `Directory.Read.All`
   - `RoleManagement.Read.Directory`
   - `AuditLog.Read.All` (sign-in activity; requires Entra ID P1)
3. Create a client secret.
4. Configure credentials:
   ```bash
   cp .env.example .env    # then fill in tenant/client/secret
   pip install -r requirements.txt
   ```

## Usage

```bash
# environment variables from .env (e.g. via `export $(grep -v '^#' .env | xargs)`)
python -m entra_access_reviewer --out ./out --stale-days 90
```

Writes `access-review.md` (human-readable) and `access-review.csv` (evidence)
to the output directory.

## Development

```bash
PYTHONPATH=src pytest -q     # run tests
ruff check src tests         # lint
```

CI runs lint + tests on every push and pull request.

## Roadmap

- PIM eligible (not just active) assignments via `roleManagement/directory`
- MFA-registration state per privileged account
- App registrations with expired / soon-to-expire credentials
- JSON output for ingestion into a SIEM (Splunk) or ticketing

## Security & scope

Read-only. Requires only read-scoped Graph permissions and never modifies the
directory. Run it against a tenant you are authorized to review. Secrets are
loaded from the environment and `.env` is git-ignored — no credentials are ever
committed.

## License

MIT — see [LICENSE](LICENSE).
