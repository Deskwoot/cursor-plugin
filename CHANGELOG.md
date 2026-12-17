# Changelog

All notable changes to this plugin will be documented here.

## 1.0.2

- The `deskwoot` rule covers the new ticket tools: `tickets_list` lists the tickets the agent may read, `tickets_update` changes one by the rules of a conversation (what a person holds stays theirs, the status only where the agent holds it, a ticket goes to people), and a ticket's customer hears from the agent only through `conversations_reply` in the conversation the ticket came from.

## 1.0.1

- The `deskwoot-setup` skill gives the public page that describes the plans (`links.pricing` from `setup_status`) for a question about plans; an administrator changes the plan in Deskwoot. `setup_status` no longer has a billing link.

## 1.0.0 (initial release)

- Added the `deskwoot` MCP server pointing at `https://deskwoot.com/api/mcp`, with OAuth sign in through Dynamic Client Registration, Client ID Metadata Documents and PKCE. It declares `placement: server`, so Grok Bot shows its connect and sign in card.
- Added the `deskwoot` rule: the order of a run, writing to customers, tickets and handling data and errors in a Deskwoot workspace.
- Added the `deskwoot-setup` skill for the agent that sets up Deskwoot and adds the live chat to a website.
- Logo: Deskwoot's mark on an indigo tile (`#3F3BE8`), as a 192 × 192 SVG and as a 192 × 192 PNG.
