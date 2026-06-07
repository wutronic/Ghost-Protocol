# Ghost Protocol

A Claude Code skill that turns the [public-apis](https://github.com/public-apis/public-apis) directory into a ready-to-use integration reference — covering 1,000+ free and freemium APIs across 40+ categories (weather, finance, crypto, games, social, dev tools, and more).

Instead of hunting through documentation every time you want to wire up a new API, this skill gives Claude a structured map of what's available, how each one authenticates, and copy-paste code to get started immediately.

## What's Inside

- **`public-apis.md`** — the skill file itself. For every category (Animals, Finance, Cryptocurrency, Games, Weather, Social, Security, etc.) it lists each API's name, description, auth method (API key / OAuth / none), HTTPS support, and CORS support, plus:
  - npm install commands for APIs with official SDKs
  - Working TypeScript quick-start snippets
  - A general pattern for any auth type you encounter
- **Claude tool-use pattern** — a full example of wrapping any API as a Claude tool with an agentic loop, so Claude can call live APIs as part of a conversation
- **React integration hook** — a reusable `useApi` pattern for wiring APIs into frontend apps
- **`.env` checklist** — a pre-built list of environment variable names for the most common services, so you're not guessing what to call your keys

## How to Install

1. Copy `public-apis.md` into your skills directory:
   - **Personal/global skills:** `~/.claude/skills/`
   - **Project-specific skills:** `<your-project>/.claude/skills/`
2. Restart Claude Code (or start a new session) so it picks up the new skill.

## How to Use It

Once installed, just ask Claude naturally — you don't need to memorize a command:

- *"What weather APIs don't require an API key?"*
- *"Help me integrate the Spotify API into this React app"*
- *"Show me how to add Stripe payments and set up the .env file"*
- *"Give me a Claude tool that can look up cryptocurrency prices"*

Claude will:
1. Look up the API in the relevant category table
2. Check what kind of authentication it needs
3. Walk you through getting an API key (if required)
4. Generate working integration code based on the patterns in the skill — either a direct fetch, an SDK install, an OAuth flow, or a Claude tool-use wrapper

You can also invoke it directly if your Claude Code setup registers it as a slash command, e.g. `/public-apis`.

## Example Workflow

```
You: I want to show real-time crypto prices in my app. What's the easiest API to use?

Claude: CoinGecko requires no authentication and has CORS support — perfect for a
frontend app. Here's how to fetch the current Bitcoin price:

  const res = await fetch('https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd');
  const { bitcoin } = await res.json();

Want me to wire this into a component with loading and error states?
```

## Updating

The public-apis directory changes often. To refresh this skill with the latest entries, ask Claude to re-fetch the source list from `https://github.com/public-apis/public-apis` and regenerate the category tables.

## Source

Full upstream directory: https://github.com/public-apis/public-apis
