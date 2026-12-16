# Security

These plugins run on repeaters people leave on for months, so we take
security problems seriously.

## Reporting a problem

**Please don't open a public issue.** Report it privately instead:

1. Open the repository the problem is in, for example
   [openhop-openbot-plugin](https://github.com/texasmesh/openhop-openbot-plugin).
2. Go to **Security**, then **Report a vulnerability**.
3. Say what the problem is, which version, and how to reproduce it.

We'll reply within a week. Once a fix is released we'll publish an advisory
and credit you, unless you'd rather not be named.

## What counts

For example:

- A way to run code on a repeater, or reach its web UI or files, without
  permission.
- A packet or message that crashes a plugin, or makes a bot transmit more
  than its limits allow.
- Data leaving a repeater that the docs say doesn't: positions, keys, message
  text.
- A catalogue entry or update that installs something other than the wheel it
  pins.

Bugs without a security impact, such as a wrong reply or a broken page, go in
a normal issue.

## Supported versions

Fixes go into the latest release of each plugin. Update through openCatalog,
or from the plugin's Releases page.
