# SignalShelf for Claude Code

Public web data inside Claude Code: social media profiles and posts, Google Search & Maps,
local business leads, reviews, ad libraries and brand mentions.

## Install

```
/plugin marketplace add theanujkapoor/signalshelf-claude-plugin
/plugin install signalshelf@signalshelf
```

Then run `/mcp`, pick `signalshelf` and sign in with your SignalShelf account
(Google or email). New accounts get 1,000 free credits. No API key needed.

## What you get

The plugin adds one server, `signalshelf` (all tools: Claude finds the right operation with
`signalshelf_capabilities`). Prefer a smaller, focused tool set? Add any of these instead:

| Server | URL | Use it for |
| --- | --- | --- |
| signalshelf | https://signalshelf.dev/mcp | Every SignalShelf operation (search with `signalshelf_capabilities`) |
| signalshelf-google | https://signalshelf.dev/mcp/google | Google web/news search, Maps places, reviews, photos, Play apps, Google ads |
| signalshelf-leads | https://signalshelf.dev/mcp/leads | Local business leads with emails and social profiles |
| signalshelf-creators | https://signalshelf.dev/mcp/creators | Creator profiles across Instagram, TikTok, X, Threads, YouTube |
| signalshelf-reviews | https://signalshelf.dev/mcp/reviews | Google Maps, Trustpilot, Tripadvisor, App Store, Play, Amazon reviews |
| signalshelf-ads | https://signalshelf.dev/mcp/ads | Meta, LinkedIn and Google ad libraries |
| signalshelf-mentions | https://signalshelf.dev/mcp/mentions | Brand mentions on Reddit, X, TikTok, Threads, news |
| signalshelf-social | https://signalshelf.dev/mcp/social | Instagram, TikTok, X, Threads, Facebook, LinkedIn, Reddit, Pinterest, YouTube |

Skills: `signalshelf-api-integration` (add SignalShelf API calls to your own app; that code uses an
API key from your workspace) and `signalshelf-creator-research` (sourced creator reports).

Add a focused server:

```
claude mcp add --transport http signalshelf-leads https://signalshelf.dev/mcp/leads
```

All tools only read public data. A fresh live result costs credits from your account; failures
cost nothing. Docs: https://signalshelf.dev/docs/mcp · Privacy: https://signalshelf.dev/privacy ·
Support: support@signalshelf.dev
