# Cohuno for Claude

Connects Claude to your own [Cohuno](https://cohuno.com) account to design and validate process applications: inspect XSD, WSDL and WADL contracts, draft flows, test SOAP mappings against mock responses, and prepare review packages.

## What the server's tools can do

The Cohuno server (`https://cohuno.com/claude/mcp`) has mostly read-only tools.

- **Create or change:** save a reviewed application as a new project, and build, sign and save a release of a saved project. Claude asks for your approval of the exact content digest first.
- **Read your data:** export the source of your own projects (shared with Claude only after you confirm), list and verify signed releases with private download links, and read Cloud Runtime spaces and deployment status.
- **Send:** nothing is sent to other people. SOAP tests use mock responses and make no network calls.
- **Publish:** nothing is made public.
- **Delete:** no tool deletes or overwrites a project.
- **Pay:** no tool makes payments.
- **Not possible:** running workflows, activating listeners or deploying. Deployment approval and execution happen in your browser.

## Setup
Install the plugin, then connect the `cohuno` server, sign in to Cohuno and approve the permissions you want.

## Limits
A Cohuno account is required. Saving projects may require paid access. Contract files are read only from what you upload; nothing is fetched remotely.

## Links

- [Privacy policy](https://cohuno.com/privacy)
- [Terms of service](https://cohuno.com/terms)
- [Support](https://cohuno.com/support)

## Install in Claude Code

```
/plugin install cohuno --marketplace Guydesalomon/cohuno-claude-plugin
```
