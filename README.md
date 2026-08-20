# uptime-monitor-spec-auditor

Offline policy checker for documented uptime-monitor definitions.

This is a zero-runtime-dependency Python CLI and an intentionally **offline, read-only analyzer**. It does not contact the inspiration repository, query production services, require credentials, execute PowerShell, connect to Docker, open sockets, or remediate findings.

## What it checks

The analyzer evaluates required fields, uniqueness, boolean expectations, numeric thresholds, allowed values, and baseline consistency. Findings use stable codes so the same report can be reviewed by a person or consumed by CI.

## Input

```json
{
  "records": [
    {
      "name": "name-1",
      "target": "target-1",
      "type": "http",
      "interval_seconds": 60,
      "enabled": true
    }
  ]
}
```

## Usage

```bash
uptime-monitor-spec-auditor input.json
uptime-monitor-spec-auditor input.json --format json
```

Exit codes are `0` for a clean result, `1` when findings exist, and `2` for malformed input.

## Why this project exists

Operations work is easier to review when collection, analysis, and remediation are separate. This repository implements only the analysis boundary. An administrator can collect a sanitized snapshot through an approved process, then evaluate that local file without modifying infrastructure. The approach is deterministic, testable, and suitable for a public portfolio because it avoids embedded credentials, remote-control features, production hostnames, and private APIs.

## Output

Text output is concise for terminal review. JSON output preserves finding codes and counts for automation, CI gates, change review, and support workflows. The application never automatically applies a fix.

## Safety boundaries

- local JSON files only
- no telemetry or analytics
- no network client
- no credential handling
- no privileged service or agent
- no automatic remediation
- no copied upstream source code

## Testing

Synthetic fixtures cover clean input, malformed documents, policy violations, boundary cases, and formatting. GitHub Actions runs the suite on Python 3.11 and 3.13.

## Source inspiration

The problem space was inspired by [`gumslone/GumCP`](https://github.com/gumslone/GumCP).

Upstream description: Lightweight self-hosted web control panel & dashboard for Raspberry Pi — system monitoring, GPIO, services, processes, command buttons with HTTP API, and SSH execution. Open-source Webmin/Cockpit alternative for homelab.

The upstream repository is reference-only. This is an original, narrower implementation. No upstream source code is copied. See `docs/source-inspiration.json`.
