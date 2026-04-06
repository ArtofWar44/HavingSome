# Having Some

**Feel like someone who already has money.**

→ [havingsome.app](https://havingsome.app)

---

A daily practice tool rooted in Stuart Wilde's *The Trick to Money Is Having Some* — built for people who are done reading about prosperity and ready to actually feel it.

Not a tracker. Not a journal. Not a vision board.  
A **state-training app** — built to shift how you move through a day, not just how you think about it.

---

## What It Does

Five core tools, used daily:

| Page | What It Is |
|------|------------|
| **Check-In** | Rate your current money state: Tight / Neutral / Having Some / Overflow. Gets honest fast. |
| **Reset** | Audio player with state-matched soundscapes. A reset, not a meditation. |
| **Log** | Evidence log. You've already *had* things. Start recording the proof. |
| **Story** | AI-generated abundance story tailored to your current state and evidence. |
| **Flip** | Daily scarcity thought flip game. AI-rated. Hints on retry. TIGHT/NEUTRAL states only. |

**Revision Story Generator** (Overflow tier) — Neville Goddard voice, 2026 edition. Soft-gated: inputs are visible, generate button requires Overflow status.

---

## Tech Stack

| Layer | Tool |
|-------|------|
| Frontend | [Lovable Pro](https://lovable.dev) |
| Backend / Auth | [Supabase](https://supabase.com) — magic link auth (no passwords, ever) |
| Edge Functions | Supabase Edge Functions (story gen, revision gen) |
| State Management | localStorage |
| AI | Anthropic Claude API |
| Email | Namecheap Private Email (`info@havingsome.app`) |
| Domain | havingsome.com → havingsome.app |

---

## Architecture Notes

- **Auth:** Magic link only. No password fields anywhere in the product.
- **Evidence persistence:** localStorage for first 2 entries → syncs to Supabase on the 3rd.
- **Flip Game logic:** AI rates flips on explicit criteria. Hints unlock on TIGHT/NEUTRAL retry. HAVING SOME / OVERFLOW states don't get retry — they're already there.
- **Story generation:** `generate-story` edge function, state-aware prompt.
- **Revision Story:** `generate-revision` edge function, Overflow-gated, soft lock pattern.
- **Sleep Sub (planned):** Subliminal audio toggle on Reset page — ElevenLabs voice cloning, four state-matched soundscapes.

---

## Tiers

| | Free | Overflow |
|-|------|----------|
| Check-In | ✓ | ✓ |
| Reset | ✓ | ✓ |
| Log | ✓ | ✓ |
| Story | ✓ | ✓ |
| Flip | ✓ | ✓ |
| Revision Story | — | ✓ |
| Sleep Sub (coming) | — | ✓ |
| Price | Free | $4.99/mo |

---

## App Voice

> Stuart Wilde meets 2026 internet — witty, colloquial, never self-help cliché.

**Banned words across all copy:** manifest, vibration, journey, shift, moment.

---

## Status

Live at [havingsome.app](https://havingsome.app).  
Trademark search (USPTO Class 042) confirmed clear to file.  
Overflow tier in active development.

---

*Built by [Zyon](https://github.com/ArtofWar44) — founder, sole developer.*
