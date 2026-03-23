# PR → FR → PR

**An intent-first contribution workflow tool powered by Claude.**

> A rough PR with a good idea gets rejected. The idea is lost.
> This tool extracts the *intent*, writes a clean Feature Request, and lets Claude implement it properly — with the original contributor as author.

**[→ Try it live](https://artakharutyunyan.github.io/pr-to-fr)**

---

## The problem with PRs

- Reviewing code is hard
- Merge conflicts are stressful
- A contributor with a good idea and a bad PR gets rejected
- **The idea is lost**

## The insight

- Reviewing a *feature request* is easy
- Discussing intent is calm
- Execution is now free

## The flow

```
1. Contributor opens a PR — rough code, good idea
2. Maintainer extracts the intent → Feature Request, stored in git with authorship
3. FR is discussed, scoped, refined — no stress, no merge conflicts
4. Claude implements the FR → clean PR
5. Merge
```

The contributor who had the idea is the author. Claude is labor.

## Safety rules

| Route | Safety |
|---|---|
| `PR → FR → PR` | ✅ Always safe |
| `FR → PR` | ✅ Always safe |
| Merging a foreign PR directly | ⚠️ Risky |
| `Foreign PR → FR → PR` | ✅ Safe again |

---

## Usage

### Option A: Use the hosted version

Visit **[artakharutyunyan.github.io/pr-to-fr](https://artakharutyunyan.github.io/pr-to-fr)**, enter your Anthropic API key, and start.

### Option B: Run locally

```bash
git clone https://github.com/artakharutyunyan/pr-to-fr
cd pr-to-fr
# Open index.html in your browser — no build step needed
open index.html
```

### Getting an API key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account (free tier available)
3. Generate an API key under **API Keys**
4. Paste it into the tool

Your key is stored only in `sessionStorage` — it never leaves your browser except for direct calls to `api.anthropic.com`.

---

## Deploy to GitHub Pages

```bash
# 1. Fork or clone this repo
# 2. Push to your GitHub account
# 3. Go to Settings → Pages → Source: Deploy from branch → main → / (root)
# 4. Your tool is live at https://artakharutyunyan.github.io/pr-to-fr
```

---

## How it works

The tool is a single `index.html` file. No framework, no build step, no backend.

Each step calls the Anthropic API directly from the browser:

1. **Extract intent** — Claude reads the messy PR and writes a clean Feature Request markdown document, focused purely on *what* the contributor wanted
2. **Scope** — You (the maintainer) add scope decisions in plain text
3. **Implement** — Claude generates a clean diff, PR body, and conventional commit message based on the scoped FR
4. **Merge** — The FR is stored in `.feature-requests/` with the original contributor as git author

---

## Tech

- Pure HTML/CSS/JS — no dependencies, no framework
- [Anthropic Claude API](https://docs.anthropic.com) (claude-sonnet-4)
- Streaming responses via SSE
- Zero backend

---

## License

MIT
