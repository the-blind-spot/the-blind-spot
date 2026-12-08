# The Blind Spot

Ask Claude about breaking news as it unfolds on Telegram.

The Blind Spot reads real posts from dozens of Telegram news channels, groups them into stories, and records who covered what. This plugin connects Claude to that graph, so you can ask how a story developed, who reported it first, and how left, centre, right and official channels each covered it, with an exact citation behind every claim.

## What it adds

- **A connector** to The Blind Spot's public, read-only MCP server (`blind-spot`). No account or key is needed.
- **A skill** that teaches Claude how to use the graph: find the story, read it across its whole life, compare coverage by side, and cite the post behind each claim.

## Install

```
/plugin install the-blind-spot --marketplace the-blind-spot/the-blind-spot
```

## Try asking

- "What are the biggest stories right now?"
- "How did this story develop, step by step?"
- "Who covered this and who stayed silent?"
- "What do the different sides say about it?"

## Good to know

- The data is what channels published. These are claims, not verified facts; Claude attributes them and shows where each one came from.
- Access is read-only and rate-limited. Nothing about you or your conversation is stored by the graph beyond standard request logs.
- Privacy: https://telegram-news-graph.vercel.app/privacy
- You can also explore the same stories on the web: https://telegram-news-graph.vercel.app

## License

MIT
