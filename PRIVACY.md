# WHOOP Local MCP — Privacy Notice

Last updated: December 10, 2026

## Purpose
WHOOP Local MCP is an independent, personal-use integration
that lets its owner request WHOOP data through Claude Desktop.
It is not an official WHOOP or Anthropic product.

## Data accessed
The integration requests read-only access to the following WHOOP data:

- **Recovery** — recovery score, HRV, resting heart rate, SpO2, skin temperature
- **Cycles** — daily physiological cycles and Strain
- **Sleep** — sleep sessions, stages, performance, and respiratory rate
- **Workouts** — workout activities, Strain, heart rate zones
- **Profile** — name and email
- **Body measurements** — height, weight, max heart rate

The integration cannot create, modify, or delete any WHOOP data.

## Local processing and storage
The integration is designed to run on the owner's Mac.
OAuth credentials and tokens will be stored in macOS Keychain.
The integration will not intentionally save retrieved health
data to files or include credentials in logs.

## Sharing with Claude
Requested WHOOP data is returned to Claude Desktop for use in
the conversation and may be processed by Anthropic under its
applicable terms, privacy policy, and account settings.
Running the integration locally does not keep data sent to
Claude exclusively on the Mac.

## Other sharing
The integration does not sell data or send it to an
app-operated remote server. WHOOP and Anthropic process data
according to their own policies.

## Disconnecting
The owner can remove the MCP server from Claude Desktop,
revoke the application's access through WHOOP's available
authorization controls, and delete its local Keychain entries.
Removing local credentials does not delete information already
shared with Claude.

## Contact
https://github.com/sudhanshuiitt/whoop-local-mcp-privacy/issues

## Development status
This notice describes the intended implementation.
WHOOP authorization will not be enabled until the
implementation matches this notice.
