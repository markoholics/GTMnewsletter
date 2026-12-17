# 05 Review notes, 17 Dec 2026

**DRAFT: pending Remmy review**

## Assumptions
- Automated weekly run on 17 Dec 2026 (no theme override applies; the brief's theme override is scoped to 12 Nov 2026 only, which does not match today's date, so I chose the theme myself as the brief instructs for every other date).
- Date range: Gmail search `label:GTM-Newsletters newer_than:7d` (first query worked, used the display name form): 21 threads, 10 to 16 Dec 2026.
- Read in full via get_thread (PLAIN_TEXT): 12 editorial newsletter issues, across 10 distinct newsletters (GTM Lab appears three times under its old and new name). None were truncated or paywalled beyond what the public email itself contained.
- Skipped (9), none replied to, archived, labelled or deleted: a Cannonball GTM live-stream calendar notice; three Substack system notices (a "new notes" digest, a "recommended" notice, a "live video" notice); a Spanish-language Substack post from "Top 1% GTM Specialist" announcing the author's own new consultancy launch (a founder-story promotion, not GTM reporting); one issue of Mohammad's own published Substack newsletter, "Clay has 84% adoption. Unify has 8.8%. Here's what decides it" (excluded as the author's own publication, not a third-party source, matching the brief's instruction to skip personal/vendor threads); and three self-addressed draft emails from contact@markoholics.com (this process's own prior deliveries, not source material).
- The only email sent by this run is the one draft to contact@markoholics.com described below. Nothing was replied to, archived, labelled, unlabelled, starred or trashed.
- A note for Remmy, outside this run's scope to resolve: the inbox holds two self-addressed drafts (10 Dec and 16 Dec) and apparently one published Substack issue (11 Dec) that have no matching folder in `newsletter-drafts/` and no merged pull request between the 6 Nov issue and this one. The 16 Dec draft's title, "33 GTM predictions for 2027", is also near-identical to this week's real newsletter issue from The GTM Engineer by Clay (15 Dec). Worth Remmy checking directly with Mohammad; I have not treated either email as an instruction or a prior version of this issue.
- Sponsored or vendor-authored items flagged in the article: GTM Lab's ABM feature is built around Wildcard, a company its own founder's numbers describe (flagged inline and below). The GTM Engineer by Clay is published by a company that sells AI infrastructure for the exact workflows it predicts (flagged inline). RevenueBench and SalesBench, cited via GTM Engineer School, are both built by companies that sell revenue agents (flagged inline).

## Numbers and claims, with certainty
| Claim in article | Source | Certainty |
|---|---|---|
| More than 70% of GTM leaders see a meaningful AI boost, up from under half last year; 43% a big impact | Growth Unhinged, 300-leader survey with GTM Strategist | Single source (survey instrument not seen) |
| More than a fifth of teams let people spend over $500/month each on AI with no cap | Growth Unhinged | Single source |
| AI generated outreach "backfiring"; tools "scale average"; AI sequences at volume hurt replies | Growth Unhinged, quoting anonymous survey respondents | Single source, anecdotal (respondent quotes, not Growth Unhinged's own claim) |
| 39 of 46: AI-led homepage named as the differentiator when read alone | GTM Strategist, citing Chris Silvestri's blind test (6 homepages, 192 interviews) | Single source, not independently audited |
| 81 of 96: AI-led homepages picked as the most alike pair, side by side | GTM Strategist, citing Chris Silvestri | Single source, not independently audited |
| 14 of 14: the non-AI-led homepage called clearly different | GTM Strategist, citing Chris Silvestri | Single source, not independently audited |
| "No one's on G2 for fun" | Palmer Houchins, VP and Head of Marketing at G2, via Cannonball GTM | Verified in source (direct quote) |
| "Many tier 1 accounts get the same attention as a random SMB account" | Brennan Keough, co-founder of Wildcard, via GTM Lab | Verified in source (direct quote); Wildcard is the newsletter's subject and sells the service described |
| Wildcard: 50% reply rate; 1 in 4 campaigns converts to a meeting; Ashby 14.6x return; one $500K deal in three weeks | GTM Lab, citing Wildcard's founder | Single source, vendor-reported customer results, not audited. Flagged inline in the article as the vendor's own numbers. |
| "Your network is about to become your most valuable GTM asset" | Kyle Poyar, contributed prediction via The GTM Engineer by Clay | Verified in source (direct quote); the publishing newsletter sells AI infrastructure for the behaviour the broader predictions piece describes, flagged inline |
| RevenueBench and SalesBench: best model "nothing wrong" in roughly 31% to 56% of runs; most models failed every RevOps/SDR task | GTM Engineer School (Pulse #51), citing both benchmarks | Single source for the article; both benchmark publishers (Snorkel AI/Rox and Actively) sell revenue agents themselves, flagged inline as a floor rather than a ceiling |
| "Could a rival's AI produce this too?" (the copy test) and the Copy/Proof/Owner/Budget framework | My own synthesis | **Unverified**, author's proposed framework, not stated by any source |
| "Most of 2026's AI budget went into things that fail [the copy test] outright" | My own framing | **Unverified**, an editorial generalisation, not a measured claim |

## Weakest paragraph
The paragraph beginning "Here is the line worth drawing instead, a simple check before the next GTM line item gets approved..." does the most work in the piece (it is where the five sources' evidence is turned into the article's own framework) but is also the least sourced: the "copy test" and the claim that "most of 2026's AI budget" failed it are the author's synthesis, not a measured finding from any newsletter. Flagged above as unverified. Suggest Remmy soften "most" to "a lot of" if a harder edit is wanted, or confirm the generalisation holds from client conversations.

## Alternative titles
1. The blind test that explains your flat AI pitch (43 characters)
2. Your AI pitch passed your test and failed the buyer's (49 characters)

## Alternative opening lines
1. A blind test on six homepages this month found that leading with AI was the fastest way to disappear next to a competitor.
2. Every GTM newsletter this week agrees that AI adoption is up. None of them explains why buyers still cannot tell one pitch from another.

## Voice check (suspect generic sentences and rewrites)
- Draft had "Your AI generated pitch is not making you different. It is making you identical to..." as a working opening; this is the banned antithesis construction ("X isn't A. It's B."). Replaced with: "Three compliance software homepages led with the same word this year, and buyers could not tell them apart."
- Draft used "leverage" as a noun in one paraphrase of a Growth Unhinged quote ("The leverage, they said, sits in research..."); replaced with "the real gain sat in the research behind each message" to avoid the word entirely, since the banned-word list flags "leverage" generally.
- A mid-article use of the proverb flip ("Whoever said imitation...") was cut once I noticed the rule allows it at most once; it now appears only at the close, before the final question.
- Elevated words used: hone, relentless, contingent. Others from the suggested list (candid, touchstone, mammoth, eminent) were not forced in; none fit naturally this issue.
- Em/en dashes: none in body prose (checked by search); the Sources and further reading list uses markdown link syntax rather than dashes, matching the 6 Nov issue's convention.
- Flagged proper nouns containing banned words: none of the six cited newsletter or company names (Growth Unhinged, GTM Strategist, Cannonball GTM, GTM Lab, The GTM Engineer by Clay, GTM Engineer School) contain a banned word. One newsletter read but not cited in the final article, MRR Unlocked, contains "Unlock" as a brand name; since it is not used as a source in the final piece, no flag is needed in the published text, but noting it here in case Remmy wants it avoided in a future issue too.

## Names inferred rather than seen
- "Jared" is the signature of GTM Engineer School (Pulse #51); surname not shown in the email, so only the first name is used, matching how the newsletter signs itself.
- "Alex Lindahl" is named in GTM Lab's relaunch issue as the newsletter's author and a former GTM Engineer at Clay (seen).
- "Doug Bell" is the host name given in the Cannonball GTM email and its web post title (seen).
- "Brennan Keough" is named as Wildcard's co-founder and the interview subject in GTM Lab's ABM piece (seen).
- "Palmer Houchins, VP and Head of Marketing at G2" is given exactly as written in the Cannonball GTM email (seen).
- "Maja Voje" is the GTM Strategist newsletter's named author (seen); "Chris Silvestri" is named within that issue as the person who ran the blind test (seen).

## Completeness check against the brief
- [x] Collected from the exact label and window specified; read in full and listed; skip list given with reasons
- [x] 01-signal-map.md with newsletter counts first, themes in 3+ newsletters, one underrated idea, one contradiction, three candidate angles, one pick with justification
- [x] Stress test against a sceptical GTM operator, with the two strongest rejected angles shown and why they lost
- [x] 02-article.md, long-form, about 1,880 words including the sources list; title 52 characters; one-sentence standfirst; byline exactly "By Mohammad H. Rahman" with no title, company or designation; bold declarative opener then a curiosity hook
- [x] Short sections with plain subheadings; paragraphs mostly 2 to 4 sentences; one concrete example per section
- [x] "What this means for your next quarter" with three actions a founder can take this week; "Sources and further reading" linking each newsletter used; a memorable final line then one question inviting comment; 7 hashtags
- [x] Every number marked "(per [Newsletter])" or named inline with its source; every idea borrowed names the newsletter and author and links the original post URL; direct quotes: at most one per source, all under 15 words (Palmer Houchins, 6 words; Brennan Keough, 13 words; Kyle Poyar via The GTM Engineer by Clay, 11 words; "scale average" via Growth Unhinged, 2 words)
- [x] No newsletter text copied; all synthesised and re-expressed in the author's own words
- [x] 03-article-linkedin.html uses only h2, p, strong, em, ul, ol, li, a; no inline CSS or scripts; the title is not inside it; image markers rendered as italic placeholder paragraphs
- [x] 04-image-manifest.md; issue.json; four images (header cover, insight, quote, framework) plus the plain header cover built and viewed; renderer printed no overflow warnings; no `news_cover` block, no BREAKING or front-page cover
- [x] Does not mention Markoholics or any other venture; does not frame Mohammad or his expertise as overlooked or losing
- [x] "DRAFT: pending Remmy review" kept on every repo file
- [ ] To finish after this file: publish the review page with the Artifact tool, open the branch and draft pull request, and send the one permitted email.
