# Tenable Patch Management Agent

Consolidates vulnerability findings across SAST, DAST, and infrastructure scanning into a prioritized remediation queue with automated patch orchestration.

## Overview

This agent serves as the triage and remediation engine for VulnOps workflows. It ingests findings from multiple discovery sources, correlates them with asset context and business criticality, and produces a prioritized remediation queue.

## Capabilities

- **Multi-source ingestion**: Accepts findings from Claude Code Security (SAST), Tenable WAS (DAST), and Tenable One VM (infrastructure)
- **Asset correlation**: Enriches findings with business context, ownership, and criticality data
- **Triage prioritization**: Ranks remediation actions by exploitability, exposure, and business impact
- **Automated patch orchestration**: Handles routine fixes automatically while escalating complex remediations
- **Audit trail**: Maintains full history of findings, decisions, and remediation actions

## Part Of

- [VulnOps Playbook](https://github.com/cyberagents-exchange/vulnops-playbook)
- [CyberAgents Exchange](https://cyberagents.exchange)

## License

MIT
