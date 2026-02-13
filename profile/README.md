# ForkArcade

> **[forkarcade.github.io](https://forkarcade.github.io/)** — Play, create, and evolve games

**Games that evolve. Powered by players and AI.**

ForkArcade is an open platform for creating, playing, and evolving web games — published on GitHub Pages, embedded in iframes, and driven by community feedback.

## How it works

```
Player creates a game with AI (Claude Code)
    → Game is published on GitHub Pages
        → Players play, earn ForkCoin, discover narratives
            → Players vote on game changes (GitHub Issues)
                → AI implements the top-voted change
                    → New version goes live
                        → Cycle repeats
```

Every game is a GitHub repository. Every version is playable. Every evolution is driven by players.

## Architecture

| Component | Role |
|-----------|------|
| **Platform** | React client + Express server — game catalog, auth, leaderboards |
| **Games** | Vanilla JS on GitHub Pages, embedded in iframe via SDK |
| **Templates** | Self-contained starter repos (engine + game skeleton) — topic `forkarcade-template` |
| **MCP Tools** | Claude Code integration — `init_game` → `validate_game` → `publish_game` |
| **SDK** | `postMessage` bridge between platform and games (scoring, auth, narrative) |

## Key concepts

### Games = GitHub Repos
No database of games. The catalog is built from the GitHub API — any repo in the `ForkArcade` org with topic `forkarcade-game` appears on the platform.

### Templates = Self-contained
Each template repo includes its own engine, game file skeleton, asset metadata, and AI prompts. Adding a new game genre = creating a new template repo. Zero changes to the platform.

### ForkCoin — Play to Earn to Evolve
ForkCoin is the in-game currency that connects playing and evolving:

- **Score Mining** — earn coins by playing games (rarer games pay better)
- **Narrative Milestones** — discover story branches for bonus coins
- **Evolve Voting** — spend coins to vote on GitHub Issues → AI implements the winner
- **Boost** — spend coins to promote a game in the catalog

### Evolve — Games as Living Organisms
Games don't have a single author — they evolve through community feedback and AI:

1. Players write GitHub Issues with change proposals
2. Other players vote with ForkCoin
3. When a threshold is reached, Claude Code implements the top-voted issue
4. A new version is published — old versions stay playable
5. Leaderboards are per-version — fair competition

### No Build Step
Games are vanilla JS with `<script>` tags. No bundler, no framework. Just GitHub Pages.

## Repositories

| Repo | Description |
|------|-------------|
| `forkarcade-platform` | Platform source (client, server, MCP tools, SDK) |
| `forkarcade.github.io` | Landing page |
| `game-template-*` | Game templates (engine + skeleton) |
| `*` (topic: `forkarcade-game`) | Published games |

## Built with

- React + Vite (client)
- Express + SQLite (server)
- Vanilla JS (games & engine)
- GitHub Pages (game hosting)
- GitHub Actions (evolve workflows)
- Claude Code (game creation & evolution)

---

*ForkArcade — where games evolve through play.*
