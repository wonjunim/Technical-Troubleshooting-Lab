# Technical Troubleshooting Lab

A collection of documented, hands-on troubleshooting cases from development and infrastructure environments. Each case records the observed symptoms, diagnostic evidence, recovery steps, validation results, and limitations.

The goal is to develop a repeatable approach to fault isolation, root cause analysis, access control, and system recovery while minimizing unnecessary changes to working infrastructure.

## Case studies

| ID | Case | Topics | Status |
| --- | --- | --- | --- |
| 001 | [Docker and VS Code Dev Container Recovery](docker/001-vscode-devcontainer-recovery.md) | Docker, WSL 2, Linux permissions, Maven | Recovery verified |

## Methodology

1. Identify the symptoms and collect relevant logs.
2. Isolate the affected component and form a testable hypothesis.
3. Verify the hypothesis before changing the environment where possible.
4. Apply targeted remediation and preserve unrelated workloads.
5. Validate recovery and document remaining uncertainties.

These cases describe lab and development environments. They are not claims of production incident response or security certification.
