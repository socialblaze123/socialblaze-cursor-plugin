# SocialBlaze for Cursor

Turn a public changelog entry into a social post, check what is already on the calendar and save a draft where your team can review it. When you are ready to post or schedule, choose the destinations and confirm in SocialBlaze.

## Plan posts by network

Use the social media calendar to check Instagram, Facebook, LinkedIn, Threads, TikTok, YouTube, Pinterest, Bluesky, Mastodon, Google Business Profile, Tumblr, WordPress and Telegram. Only the accounts you authorize are visible. Post types, media requirements and analytics vary by network.

- **Check for a clash** — “Show next week’s LinkedIn and Instagram schedule. Which days are empty? Don’t change anything.”
- **Adapt a launch** — “Write a LinkedIn post for developers and a short Facebook post for customers from this public changelog. Preview both before saving.”
- **Review results** — “Which of my recent posts received the most engagement? Show the date range and flag any missing metrics.”

## Connect your accounts

1. Sign in to a [SocialBlaze workspace](https://socialblaze.ai/) where you can create posts. Connect at least one social profile.
2. Install the SocialBlaze plugin in Cursor (Grok Build) or use the manual setup below and open its MCP settings. If you already added SocialBlaze through **Connect AI**, keep one connection enabled to avoid duplicate tools.
3. Connect the **socialblaze** server. Follow the OAuth sign-in prompt, check the workspace and permissions, and select the social profiles you want Cursor to use.
4. Ask Cursor, “Which SocialBlaze profiles can I use? Only list the accounts.” Check that the response matches your selection.

The plugin connects to the hosted SocialBlaze MCP server over HTTPS. It needs no local server, API key or password in your project.

## Try a release announcement

Start with a public change and keep the first pass in chat.

> Our calendar now shows each scheduled post in the viewer’s local time. Write a short LinkedIn announcement for teams in different time zones. Show me the copy here without saving anything.

After reviewing the copy, specify the actual profile name.

> Save that copy as an unscheduled draft for our Acme LinkedIn page and send me its review link.

To check timing before launch, try a read-only request.

> Show me what is scheduled for that page over the next seven days. Display the times in New York time. Leave the calendar unchanged.

For a publishing request, review the text, media, destinations, date and time before you confirm. If Cursor cannot display the interactive preview, open the draft in SocialBlaze under Manage Posts. A scheduled post can still be pending delivery. Check its status before announcing that it went live.

## Access and privacy

| OAuth permission | What it enables |
| --- | --- |
| `accounts:read` | List the profiles shared with this connection. |
| `schedule:read` | Read the publishing schedule and check post status. |
| `drafts:write` | Save drafts, revise drafts created by this assistant and prepare previews. |
| `posts:publish` | Submit a reviewed post for publishing or scheduling with your confirmation. |

SocialBlaze applies workspace permissions and approval requirements. Review access or disconnect the assistant in **Connect AI**. If a profile is missing, check the profiles shared with the connection.

Only include content and media you have permission to share. Leave source code, credentials, customer data and unreleased details out of tool requests. The hosted service processes the arguments sent to its tools and returns the results to Cursor.

## Manual setup

To use the same server without installing a plugin, merge the `socialblaze` entry from [mcp.json](mcp.json) into the `mcpServers` object of your project's `.cursor/mcp.json`. Keep existing servers intact. Connect through the same OAuth prompt.

[Publishing tutorial](https://socialblaze.ai/ai-assistant-integrations/publish-with-cursor/) · [SocialBlaze for Cursor](https://socialblaze.ai/cursor-social-media-integration/) · [Privacy policy](https://socialblaze.ai/privacy-policy/) · [Cursor MCP documentation](https://cursor.com/docs/context/mcp)
