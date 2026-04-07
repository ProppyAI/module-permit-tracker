# module-permit-tracker

HARNESS module: Permit lifecycle — filing, status tracking, inspection scheduling, expiry alerts.

## Entity Contract

- **Produces:** permit
- **Consumes:** job

## Tools

- `file-permit` — File a new permit application with the jurisdiction
- `check-status` — Check the current status of a filed permit
- `schedule-inspection` — Schedule an inspection date for a permitted job

## Validation

```bash
harness module validate .
```
