# 04 Image manifest

**DRAFT: pending Remmy review**

Built by `tools/newsletter-design/build.py` from `issue.json`, black, white and grey only (see `DESIGN.md`). Sources are in `design-bw/images/src/`. No scraped images, stock photography, faces or third party logos. Every PNG was viewed after rendering; the renderer printed no overflow warnings. No `news_cover` block and no BREAKING or front page covers were made, as requested.

| File | Size | Placement | Alt text (under 125 characters) | Suggested caption |
|---|---|---|---|---|
| `header-cover.png` (and `header-cover-2x.png`, 2560 x 1440) | 1280 x 720 | IMAGE 1: LinkedIn article cover. Shows only PREVIOUSLY IN GTM, Mohammad H. Rahman, 3 Dec 2026 and the title | Cover: The step change test every GTM tool should pass, black type on white with a window bar | None needed on a cover. |
| `insight-card.png` | 1200 x 628 | IMAGE 2: after the paragraph on Decagon's proof of value timeline | Large 42%: the cut in Decagon's time to a customer's first proof of value, per The Signal | Reported by The Signal, relaying Decagon's own figures. Single source, not audited. |
| `quote-card.png` | 1200 x 628 | IMAGE 3: after the paragraph quoting Kyle Poyar | Quote card: Shipping used to be the hard part, now it's distribution, attributed to Kyle Poyar, Growth Unhinged | Kyle Poyar, Growth Unhinged. |
| `framework.png` | 1200 x 628 | IMAGE 4: after the four questions paragraph | Four boxes in order: Step change, Owner, Window and Kill, each with the question to ask | The buying gate for any AI tool. |

Spare, not placed: `cover.png` (1280 x 720, title and standfirst card) and `newsletter-cover.jpg` (2560 x 1440). The review page is `design-bw/newsletter-bw.html`.
