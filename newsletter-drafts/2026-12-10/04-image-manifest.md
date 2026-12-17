# 04 Image manifest

**DRAFT: pending Remmy review**

Built by `tools/newsletter-design/build.py` from `issue.json`, black, white and grey only (see `DESIGN.md`). Sources are in `design-bw/images/src/`. No scraped images, stock photography, faces or third party logos. Every PNG was viewed after rendering; the renderer printed no overflow warnings. No `news_cover` block and no BREAKING or front page covers were made, as instructed.

| File | Size | Placement | Alt text (under 125 characters) | Suggested caption |
|---|---|---|---|---|
| `header-cover.png` (and `header-cover-2x.png`, 2560 x 1440) | 1280 x 720 | IMAGE 1: LinkedIn article cover. Shows only PREVIOUSLY IN GTM, Mohammad H. Rahman, 10 Dec 2026 and the title | Cover: Clay has 84% adoption. Unify has 8.8%. Here's what decides it, black type on white with a window bar | None needed on a cover. |
| `insight-card.png` | 1200 x 628 | IMAGE 2: after the paragraph on the adoption gap | Large 9.5x: Clay's adoption lead over Unify's, per The GTM Engineering Newsletter's 2026 survey of GTM engineers | Self-selected survey of 225 GTM engineers, reported by The GTM Engineering Newsletter, not independently audited. |
| `quote-card.png` | 1200 x 628 | IMAGE 3: after the paragraph quoting Alex Lindahl | Quote card: The data says the market is waiting, attributed to Alex Lindahl, The GTM Engineering Newsletter | Alex Lindahl, The GTM Engineering Newsletter, on the all-in-one outbound gap. |
| `framework.png` | 1200 x 628 | IMAGE 4: after the four proxies | Four boxes in order: Adoption, Satisfaction, Mindshare and Price bet, each with the question to ask | Four ways to measure "best," since nobody publishes share. |

Spare, not placed: `cover.png` (1280 x 720, title and standfirst card) and `newsletter-cover.jpg` (2560 x 1440). The review page is `design-bw/newsletter-bw.html`.
