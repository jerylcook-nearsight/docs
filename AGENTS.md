> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- Lead with "vendor-neutral": Nearsight works with whatever tracks the customer's assets. It is not tied to a tracking vendor or hardware.
- Use "asset", not "vehicle", "bus" or "fleet vehicle". Nearsight is not specific to one industry.
- Use "tracking source" for where positions come from (GPS trackers, IoT devices, an existing tracking platform).
- MCP and A2A are supporting facts, not the headline. Say "Nearsight speaks MCP" rather than leading with "MCP-native".
- "Nearsight Agents" (capital A) are the hosted, always-on agents. The Exception watchdog has shipped. Customers enable it with rules in the dashboard; there is nothing to install. Incident impact and A2A have not shipped: do not describe them as available.
- Use the dashboard's words for the Exception watchdog. Its rules are "Stayed too long", "Stopped reporting", "Entered a geofence" and "Left a geofence". A rule "is triggered". Say "geofence", not "zone".

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Only describe a feature as available once it has shipped. Label anything else "in development" or "planned".
