# 04 Image manifest

**DRAFT: pending Remmy review**

Built by `tools/newsletter-design/build.py` from `issue.json`, black, white and grey only (see `DESIGN.md`). Sources are in `design-bw/images/src/`. No scraped images, stock photography, faces or third party logos. Every PNG was viewed after rendering; the renderer printed no overflow warnings. No `news_cover` block and no BREAKING or front page covers were made, as requested.

| File | Size | Placement | Alt text (under 125 characters) | Suggested caption |
|---|---|---|---|---|
| `header-cover.png` (and `header-cover-2x.png`, 2560 x 1440) | 1280 x 720 | IMAGE 1: LinkedIn article cover. Shows only PREVIOUSLY IN GTM, Mohammad H. Rahman, 17 Dec 2026 and the title | Cover: AI made GTM cheap. It also made everyone sound alike, black type on white with a window bar | None needed on a cover. |
| `insight-card.png` | 1200 x 628 | IMAGE 2: after the paragraph on the 81 of 96 blind test result | AI led homepages were picked as the most alike pair in 81 of 96 blind rounds, per GTM Strategist | Reported by GTM Strategist, citing Chris Silvestri's blind test of six homepages. Single source. |
| `quote-card.png` | 1200 x 628 | IMAGE 3: after the paragraph quoting Palmer Houchins | Quote card: No one's on G2 for fun, attributed to Palmer Houchins via Cannonball GTM | Palmer Houchins, VP and Head of Marketing at G2, via Cannonball GTM. |
| `framework.png` | 1200 x 628 | IMAGE 4: after the paragraph introducing the copy test | Framework: four boxes in sequence, Copy, Proof, Owner and Budget, each with the question to ask | Four checks before the next GTM line item gets approved. |

Spare, not placed: `cover.png` (1280 x 720, title and standfirst card) and `newsletter-cover.jpg` (2560 x 1440, the newsletter's own masthead image, unchanged). The review page is `design-bw/newsletter-bw.html`.
