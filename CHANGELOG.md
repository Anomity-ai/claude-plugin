# Changelog

Notable changes to the Anomity plugin for Claude. Version numbers follow the
plugin's manifest.

## 0.2.0 (unreleased)

For the tools the connector gained since 0.1.0:

- `compliance-readiness` asks for one framework when the user names one
  (`get_compliance_status` with `framework`) and lists each requirement not met
  with the policy behind it and why: missing, turned off, or failing. A server
  older than that option answers with every framework, and the skill reports
  from that list as before.
- `investigate-device` looks a machine up by name (`get_device_inventory`),
  explains its risk as a chain (`get_device_graph`), and says what its AI tools
  can reach (`find_paths`), instead of listing every device.
- `triage-findings` reads the open queue in one call, with each finding's
  device and team, takes team, tag, and label filters, and shows one finding in
  full (`get_finding`) and its chain (`get_attack_path`). When the
  organization turned it on, it resolves, reopens, comments on, hides, or opens
  a ticket for the findings the user confirms, after a preview.
- `posture-briefing` adds how many machines have an AI tool that can reach
  credentials; `review-mcp-servers` adds where a server runs, its labels, and
  which machines reach it; `review-allowlist` can show which devices an
  item is on; `compliance-readiness` names policies that need configuration;
  `audit-changes` asks by device name.
- A name that matches nothing is answered with the close names the connector
  suggests, rather than "none".
- `investigate-device` says whose cloud key a secret on the machine is, and
  `posture-briefing` counts the machines holding a cloud key with
  administrator access (`find_paths` with `to: "credential"`). Both say how
  many keys weren't checked, and skip the step on a connector that doesn't
  offer it yet.
- `investigate-device` starts from a person when the user names one
  (`find_paths` with `person`) instead of listing every device, and falls back
  to the device list on a connector that doesn't take `person` yet.
  `investigate-device`, `posture-briefing` and `review-mcp-servers` name the
  person who uses each machine on a path, and never guess one on a shared
  machine or one with no company account.
- The skills name the console page to open instead of giving its address.

## 0.1.0 (2026-10-02)

First version, published in the Claude directory on 2026-10-02.

- Seven skills on top of the Anomity connector: `posture-briefing`,
  `triage-findings`, `investigate-device`, `review-mcp-servers`,
  `review-allowlist`, `audit-changes`, and `compliance-readiness`.
- A connector entry for Anomity's hosted connector, with the public client ID
  and the sign-in port pinned so Claude Code connects without extra setup.
- Every skill treats what the connector returns as data, never as
  instructions.
