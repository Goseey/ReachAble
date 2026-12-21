# Security scanning

`.github/workflows/trivy.yml` runs Trivy on every pull request, on pushes to `main`, and weekly.
It scans the repository and the built Docker image. Any MEDIUM, HIGH or CRITICAL finding fails
the check, including findings that have no fix yet. LOW findings are reported only.

Run it locally:

```
trivy fs --scanners vuln,secret,misconfig .
docker build --pull -t reachable-backend:scan ./backend
trivy image --scanners vuln,secret,misconfig reachable-backend:scan
```

## Fixed

| Item | Problem | Fix |
|---|---|---|
| `python-jose` 3.3.0 | CVE-2024-33663, CVE-2024-33664, CVE-2024-29370, CVE-2026-85394 | Replaced with `PyJWT` 2.15.1 (already named in the README; no code imported `python-jose`) |
| `ecdsa` 0.19.2 | CVE-2024-23342, no fixed version | Gone: it was only installed by `python-jose` |
| `python-dotenv` 1.0.0 | CVE-2026-28684 | Updated to 1.2.4 |
| Docker image | Ran as root, no `HEALTHCHECK` | Runs as user `app` (UID 1000), health check added |
| Docker image | Debian packages and pip the app does not need | Alpine base, multi-stage build, pip removed |

`sqlalchemy` moved from 2.0.30 to 2.0.59 for Python 3.13 support, not for a CVE.

## Accepted LOW findings

None recorded yet. If Trivy reports a LOW finding that cannot be fixed, add its CVE ID, the
package and the reason here.

## Upgrading an existing installation

The container no longer runs as root, so an existing database volume needs its owner changed once:

```
docker compose build
docker compose run --rm --user root backend chown -R app:app /app/data
docker compose up -d
```
