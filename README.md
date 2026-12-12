# Andrew Bankston

Security leader building practical tools for cloud access reviews, research provenance, remediation planning, and evidence-based reporting.

My background combines intelligence analysis, security operations, and team leadership. This portfolio turns that experience into small, testable tools for organizing security work and communicating findings. The portfolio also includes a local AI copilot designed to select these tools and produce a draft assessment for human review.

## Current focus

- **Cloud security:** Review AWS IAM policy patterns and document where manual analysis is still required.
- **Security automation:** Validate supplied findings and produce reproducible reports with Python.
- **OSINT and analysis:** Connect research claims to sources, track provenance, and flag stale or duplicate observations.
- **Security program management:** Make remediation priorities, owners, and overdue work visible.
- **Agentic AI:** Develop bounded local workflows with an action log and analyst review.

## Background

- Master of Science in Cybersecurity
- AWS Certified Solutions Architect – Associate
- AWS Certified Cloud Practitioner
- CompTIA Security+

## Projects

| Project | What it does | Status |
| --- | --- | --- |
| [Security Assessment Copilot](https://github.com/banksy1993/security-assessment-copilot) | Local tool-calling workflow connecting policy review, research checks, and remediation planning. | Prototype · 26 tests; live-model evaluation pending |
| [IAM Policy Reviewer](https://github.com/banksy1993/iam-policy-reviewer) | Flags policy patterns for manual review and preserves statement context. | Prototype · 29 tests |
| [Security Remediation Planner](https://github.com/banksy1993/security-remediation-planner) | Builds an explainable work queue with owners, due dates, and overdue tracking. | Prototype · 23 tests |
| [OSINT Source Ledger](https://github.com/banksy1993/osint-source-ledger) | Maps claims to sources and flags provenance issues for analyst review. | Prototype · 30 tests |
| [Security Evidence Pipeline](https://github.com/banksy1993/security-evidence-pipeline) | Validates supplied findings and generates JSON and HTML evidence reports. | Prototype · 21 tests |
| [AWS examples](https://github.com/banksy1993/aws-examples) | Introductory AWS CLI identity checks in Bash and PowerShell. | Learning lab |

The four standalone Python prototypes and the Copilot have passing GitHub Actions tests on Python 3.11, 3.12, and 3.13. Copilot testing covers mocked model responses and a scripted demo; a real LM Studio model session has not yet been evaluated. Each repository documents its inputs, validation, and limitations.

Examples and demonstrations use synthetic or sanitized data and are identified accordingly.

## How I document work

Each featured project should make its purpose, setup, design decisions, validation, and limitations easy to understand. I use AI assistance where useful and take responsibility for reviewing and understanding the work I publish.
