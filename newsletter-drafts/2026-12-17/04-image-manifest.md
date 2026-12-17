# 04 Image manifest

**DRAFT: pending Remmy review**

Built by `tools/newsletter-design/build.py` from `issue.json`, black, white and grey only (see `DESIGN.md`). Sources are in `design-bw/images/src/`. No scraped images, stock photography, faces or third party logos. Every PNG was viewed after rendering. The renderer printed no overflow warnings, but a visual check caught a real clipping bug it missed: the first framework box's example text originally ran past the box's bottom border, because the renderer's overflow check only looks at overall document size, not content inside a fixed-height, bordered box. Shortened and rebuilt; confirmed clean on the second render (see `05-review-notes.md`). No `news_cover` block and no BREAKING or front page covers were made.

| File | Size | Placement | Alt text (under 125 characters) | Suggested caption |
|---|---|---|---|---|
| `header-cover.png` (and `header-cover-2x.png`, 2560 x 1440) | 1280 x 720 | IMAGE 1: LinkedIn article cover. Shows only PREVIOUSLY IN GTM, Mohammad H. Rahman, 17 Dec 2026 and the title | Cover: Top 10 GTM Predictions for 2027, black type on white with a window bar | None needed on a cover. |
| `insight-card.png` | 1200 x 628 | IMAGE 2: after prediction 2 (agentic buying reaching most B2B purchases) | Large 75%: the share of B2B purchases Forrester expects to involve agentic AI buying activity by 2027 | Forrester, single figure, method not shown in the public post. |
| `quote-card.png` | 1200 x 628 | IMAGE 3: after prediction 3 (Kyle Poyar) | Quote card: Your network is about to become your most valuable GTM asset, attributed to Kyle Poyar, Growth Unhinged | Kyle Poyar, Growth Unhinged, via The GTM Engineer by Clay. |
| `framework.png` | 1200 x 628 | IMAGE 4: after prediction 10, as a closing recap | Five boxes in order: Buyer AI, Trust, Ownership, Pricing and Headcount, each with the 2027 question to ask | Five shifts to watch in 2027, distilled from these ten predictions. |

Spare, not placed: `cover.png` (1280 x 720, title and standfirst card) and `newsletter-cover.jpg` (2560 x 1440). The review page is `design-bw/newsletter-bw.html`.
