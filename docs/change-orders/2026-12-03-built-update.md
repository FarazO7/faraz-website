# Change order V8: Built section update (3 December 2026)

- Source: Faraz's brief (3 items).
- Base: a new branch `built-update-2026-12` from `main` (`b49d25e`, which already has V7). Uncommitted until Faraz confirms; never pushed.
- Status: **approved 4 December 2026**, including item 3.

## 1. Items

### Item 1: ProofFlow, no test login
- `lib/content.ts`: the `login` entry goes from ProofFlow. Nothing else uses the field, so `login` comes out of `Project` too.
- `components/BuiltProjects.tsx`: the "Test login:" row and its two copy buttons go. The `<dl>` now shows only when there is an `mcpEndpoint`. `CopyButton` stays because the endpoint still uses it.
- ProofFlow keeps Live demo, View repo and the MCP endpoint with its copy button.

### Item 2: Cairn and Application Desk removed
- Both entries come out of `projects`. Their repos are no longer linked from the site.
- The section comment above `Project` currently says Cairn's description follows the resume. That clause goes.

### Item 3: AI Storefront, new card 04 (assumed: please confirm)
- I read "At the Project AI storefront (Live URL, Repository)" as **"Add"**. If you only meant to tell me where the section is, this item is dropped.
- A new entry after Vocab Coach, with demo and repo links only, so it looks like Vocab Coach.
  - Demo: https://ai-storefront-nine.vercel.app (HTTP 200, no login)
  - Repo: https://github.com/FarazO7/ai-storefront (public)
- **Name:** "AI Storefront".
- **Description (drafted from the repo README, `REVIEW(Faraz)`):** "A mobile-first AI store builder for Indian creators who are new to selling online: a few lines about what you do become a pre-launch store, with a bio and 2 to 4 product ideas priced from real price research, ready to edit, publish and share on WhatsApp."
- **Tagline (kept in the data and not shown, like the others):** "AI · Creator storefront".

New order: Signal, ProofFlow, Vocab Coach, AI Storefront, engagR. Index numbers 01 to 05 follow automatically.

### Docs
- `docs/DESIGN.md`: "six expanding cards" becomes "five". The ProofFlow note becomes "An MCP endpoint (ProofFlow) sits under the buttons as a small muted line with a copy button."
- `README.md`: "four expanding cards" (already out of date) becomes "five".

## 2. Side effects to accept
- **Open height.** Every card opens to the height of the tallest card's content (`--built-open`). ProofFlow loses its login line, so every card opens shorter. ProofFlow should still be the tallest card because of its endpoint line. The height is measured at runtime, so nothing is hardcoded.
- **Tones.** Card washes cycle through blue, teal, lilac and sand by position. AI Storefront takes sand. engagR moves to 05 and turns from sand to blue.
- **Test login.** The password stays in ProofFlow's own public README. This change takes it off the portfolio only.

## 3. Verification
Lint, `tsc`, `npm run build` and `npm run verify`. Then check http://localhost:3000 at 375px and 1440px:
- five cards in the order above;
- ProofFlow shows the endpoint and no login;
- the AI Storefront links open the right URLs in a new tab;
- nothing overflows at 375px.

## 4. Outcome (4 December 2026)

Implemented as approved on `built-update-2026-12`, uncommitted. Lint, `tsc`, `npm run build` and `npm run verify` pass: 5 Built cards toggle by keyboard, 78 external links open in a new tab, axe finds 0 serious issues. Checked at 375px and 1440px against the static export.

| Item | Result |
|---|---|
| 1 | ProofFlow shows Live demo, View repo and the MCP endpoint, with no test login. |
| 2 | Cairn and Application Desk are gone. Cards run Signal, ProofFlow, Vocab Coach, AI Storefront, engagR (01 to 05). |
| 3 | AI Storefront is card 04 in sand, and its Live demo and View repo links open in a new tab. |

- **Open height:** 207px at 1440 and 386px at 375 (it was 243px and 486px with the login line).
- **No horizontal scroll** at 375px or 1440px.
