---
title: EvoProof Jira Pilot Privacy Policy
---

# EvoProof Jira Pilot Privacy Policy

This notice covers the EvoProof Jira Cloud pilot operated by the EvoProof project team. EvoProof helps authorized users define verification requirements, run checks on supported revisions, and review the resulting evidence in Jira or through a connected MCP client.

## Jira and Forge

EvoProof reads the issue key, summary, description, and related Jira context needed to verify the current requirements. It uses Jira permissions to determine what the current user can do. Forge-hosted storage keeps approved contracts, work item references and digests, verification history, and review decisions. Approval and review records include the acting user's Atlassian account ID, timestamps, and any rationale they submit.

## Azure verification runner

The pilot runs verification on prepared fixture revisions. When an assessment is requested, Forge sends the runner the installation and issue identifiers, run and attempt identifiers, the relevant revision and contract references, and the execution scope. The assessment request does not include Jira issue descriptions or the reviewer's account ID. The runner is hosted in Microsoft Azure in Malaysia West. It stores job records and results and may log run identifiers, timings, and error diagnostics for troubleshooting.

## External MCP clients

If you authorize an external coding assistant through Atlassian, it may receive tool results that your Jira permissions allow. This may include contracts and verification evidence. The client provider's privacy terms apply to its handling of those results.

## Retention and requests

The pilot stores contracts, assessments, and decisions so authorized participants can review earlier work. The current build does not automatically expire those records on a fixed schedule. Atlassian's hosted-storage lifecycle applies to the data in Forge when an installation is removed. Uninstalling the app does not automatically delete the runner's records.

For questions about this notice or to request access, correction, or deletion of pilot data, contact [trantungduong02082006@gmail.com](mailto:trantungduong02082006@gmail.com). Include your Jira site and the relevant issue or run identifier so the team can identify the records. Keep credentials and sensitive issue contents out of your message.

[Forge hosted-storage lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/)
