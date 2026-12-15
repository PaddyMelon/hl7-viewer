# Security Policy

## Supported Versions

Only the latest released version of HL7 Viewer is actively supported with security fixes.

## Reporting a vulnerability

>[!WARNING]
> Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.

Report security vulnerabilities privately using one of these channels:

1. **Preferred:** [GitHub private vulnerability reporting](https://github.com/PaddyMelon/hl7-viewer/security/advisories/new).
2. **Fallback:** Email **Patrick.Holt96@protonmail.com** with the subject `[HL7 Viewer Security]`.

Please include:

- Description of the vulnerability and its potential impact
- Steps to reproduce or a proof of concept
- Affected plugin version(s), IDE version and build, and OS
- Any suggested fix, if available

> [!CAUTION]
> **Never include real patient data in your report.** Use synthetic or fully de-identified patient data only.

### What to expect

I aim to acknowledge reports within 5 business days and provide an initial assessment as soon as practical. As this is a volunteer-maintained project, timelines are best-effort.

Please allow reasonable time for investigation and remediation before publicly disclosing a vulnerability.

## Scope

**In scope**:
- Unsafe handling of message content (e.g., code execution, path traversal, XXE if XML-based HL7 is parsed)
- Plugin behavior that leaks message contents outside the IDE (network calls, logs, telemetry)
- Vulnerable dependencies bundled with the plugin

**Out of scope:**
- Vulnerabilities in the JetBrains IDE itself. Report to [JetBrains](https://security-support.jetbrains.com).
