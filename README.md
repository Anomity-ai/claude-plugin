# Anomity for Claude

Anomity gives security teams one view of every AI tool running on their managed
devices: coding agents, MCP servers, skills and instruction files, browser AI use,
personal versus corporate AI accounts, and the credentials those tools can reach.
Endpoint sensors deployed through your MDM report that inventory to the Anomity
console, where policies turn it into findings.

This plugin brings that data into Claude. It connects to your organization's
Anomity console through the Anomity connector, and adds skills that teach Claude
the jobs a security team actually does with it, so that a question like "brief me
on our AI risk this week" comes back as a structured briefing built from live
data, not a guess assembled from tool names.

## What you can ask

| Skill | Ask something like |
|---|---|
| `posture-briefing` | "Give me an AI security briefing for the CISO." |
| `triage-findings` | "What should we fix first among our open findings?" or "Resolve the ones we fixed." |
| `investigate-device` | "What's going on with Dana's laptop, and what can its AI tools reach?" |
| `review-mcp-servers` | "Which MCP servers on our fleet should worry us?" |
| `review-allowlist` | "Walk me through what's waiting for approval on the allowlist." |
| `audit-changes` | "What changed in our AI tooling last week?" |
| `compliance-readiness` | "Where are we failing SOC 2 and the EU AI Act, and why?" |

In Claude Code, each skill is also available as a command under the plugin's
name.

## Requirements

- An Anomity organization, and a user in it. You sign in with the same account
  you use for the Anomity console, the same way you sign in there.
- What you can see follows your console role. Every role can read posture,
  findings and inventory; the audit trail needs the analyst role.
- Changing anything from Claude is off by default. Approving allowlist items
  needs an admin; resolving, reopening, commenting on, hiding, or opening a
  ticket for findings needs an analyst. Each needs an owner to turn on its
  switch first, in the console under **Settings > AI Assistant Connector**.
  Claude changes only what you named or confirmed: a request that names the
  exact findings and the change is your confirmation, and anything less it
  lists and asks about first. Allowlist approvals always show the list and wait
  for your yes.

## Set it up

**Claude (web, desktop, mobile) and Cowork.** Add the plugin, then open its
**Connectors** tab and connect **Anomity**. On Team and Enterprise plans, an
Owner adds the Anomity connector for the organization first, and each member
then connects with their own Anomity account. The plugin points at the same
server as the Anomity connector in the directory, so if you already have that
connector, Claude sees one set of Anomity tools, not two.

**Claude Code.** The plugin's connector entry already carries the Anomity
client ID and the fixed sign-in port Anomity's login service expects, so there
is nothing to configure. Open the MCP server list, choose Anomity, and sign in.

Full connection instructions are in the Anomity documentation, linked from the
plugin's directory listing.

## What this plugin contains, runs, and sends

- **Skills only.** The plugin is Markdown instructions plus one connector
  entry. It contains no scripts, executables, or local servers, and it runs no
  code on your machine.
- **One connector, one destination.** Every request goes to Anomity's own
  hosted connector, on the same host as the Anomity console and at the one
  address the connector entry declares, over your own sign-in. The plugin
  sends nothing anywhere else and fetches nothing else.
- **Read-only by default.** Most connector tools read your organization's
  existing Anomity data. A tool that changes anything (approving allowlist
  items; changing, commenting on, hiding, or opening a ticket for findings)
  exists only when your owner turned its switch on and your role allows it, and
  the skills change only what you named or confirmed.
- **No secret values.** Anomity redacts credentials on the device before they
  leave it. The connector reports that a secret was found, where, and how
  severe, never the value itself.
- **Scoped to your organization and your role.** The connector cannot reach
  another organization's data or show more than your console role allows.

The client ID in the connector entry identifies the public Anomity connector
application to Anomity's login service. It is not a secret, carries no
permissions, and grants nothing until you sign in.

## Support and privacy

The plugin's directory listing links to the documentation, the privacy policy,
and the terms of service, and names the support contact.

## License

MIT. The full text is in the LICENSE file.
