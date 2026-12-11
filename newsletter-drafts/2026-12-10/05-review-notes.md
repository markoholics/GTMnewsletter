# 05 Review notes, 10 Dec 2026 (redone 11 Dec 2026)

**DRAFT: pending Remmy review**

## Assumptions
- Mohammad asked, live, on 11 Dec 2026, to redo this week's issue around a specific brief: best GTM tools currently and the market share split among players. This version replaces the earlier draft on this same issue ("Before you act on that number, ask what it actually counted"), which was already committed, opened as a draft PR and emailed; that PR and Artifact are being updated in place rather than left as a second, competing draft, and the earlier email is treated as superseded.
- No newsletter in the label publishes an audited, dollar or seat based market share figure for GTM tools as a category. Rather than invent one, this redo widened the search past the usual 7 day window (`label:GTM-Newsletters`, no date limit, searched for "market share," "adoption," "stack," "index") specifically to find real, named, dated data. That is a deliberate, narrow widening to serve this request, not a general change to how future weekly issues are scoped.
- Two further sources were read in full for this redo beyond the original week's 12: GTM Engineer Pulse #51 (10 Dec 2026, inside the normal window) and The GTM Engineering Newsletter's "2027 State of GTM Engineering (+ 35 perks)" (28 Oct 2026, outside the window, used only as clearly dated background for the one survey with real adoption numbers; it is not presented as this week's news).
- The 2026 State of GTM Engineering survey (225 respondents) is self-reported by its own authors as a newsletter and community panel, not an audited industry report. The article says this plainly and the certainty table below repeats it.
- Nothing was replied to, labelled, archived, starred or deleted while reading. The only send is the (now second) draft email to contact@markoholics.com.

## Numbers and claims, with certainty
| Claim in article | Source | Certainty |
|---|---|---|
| Clay: 84% overall adoption, 96% among agencies (2026 survey) | The GTM Engineering Newsletter, reporting Alex Lindahl and Garrett Wolfe's survey of 225 GTM engineers | Single source, self-selected panel, reported not audited |
| Clay named the most frustrating tool in the stack | Same survey | Single source, self-selected panel |
| Cursor and Claude Code: 70%+ adoption, strongest love-to-frustration ratio | Same survey | Single source, self-selected panel |
| Unify: 8.8% adoption | Same survey | Single source, self-selected panel |
| #1 wished-for tool: an all-in-one outbound platform, cited by 12% | Same survey | Single source, self-selected panel |
| "The data says the market is waiting" | Direct quote, Alex Lindahl, The GTM Engineering Newsletter | Verified in source (his own stated interpretation of the data, not an external fact) |
| Salesforce: agent actions priced $0.01 (single object) to $0.10 (multi-object/Flow/Apex); personal agent allowances 200 to 12,500 actions/seat; nothing metered yet, 30 days' notice promised | GTM Engineer Pulse #51 | Single source, secondary (Salesforce's own announcement not read directly) |
| ZoomInfo: GTM One moved to per-seat licensing, pay once then free view/update/sync for 12 months, packages from $3,000 in credits, no overage charges | GTM Engineer Pulse #51 | Single source, secondary |
| Clay: Flex tier at $50/month, 500 data credits, 3,000 actions, launched 3 weeks before legacy plans lose full Workflows | GTM Engineer Pulse #51 | Single source, secondary |
| 4 of 8 live GTM engineer job postings in this week's Pulse name Clay; 2 name Claude | GTM Engineer Pulse #51 (the newsletter's own job listings section) | Verified in source, but a small, newsletter-curated sample, not a market-wide hiring survey |
| GTM Tool Time scorecard: Nooks 84, Orum 82, Salesforce's own dialer 52 (AI dialer category only) | GTM Tool Time, already sourced for this week's original issue | Vendor-published figures scored by the reviewer's own rubric, not independently audited; one category only |
| GTM Tool Time's cross-category "Tool Time Index" is a future issue, due Q1 | GTM Tool Time | Verified in source (the publication's own stated plan, not yet published) |
| Illustrative bill comparison across Salesforce/ZoomInfo/Clay pricing for a sample workload | My own worked example, built from the three vendors' published rates above | **Unverified**, an illustrative calculation, not a vendor-confirmed quote |
| "Four ways to measure best" framework itself | My own proposal, built from the sourced data above | **Unverified**, author's synthesis |

## Weakest paragraph
The illustrative pricing comparison ("Run the same rough workload... the bill looks nothing alike") is my own arithmetic built from each vendor's published rate, not a verified quote from any of the three companies, and no actual workload was tested against any of them. It is clearly flagged as illustrative in the text, but Remmy may want it cut or re-run with real numbers before anything public happens.

## Alternative titles
1. Nobody publishes GTM tool market share. Four numbers get you close (56 characters)
2. The GTM tool everyone uses is also the one they like least (56 characters)

## Alternative opening lines
1. Ask a GTM tool vendor for its market share and you will get a case study, not a number.
2. Three vendors changed how they charge for GTM software this week, and none of it answers who is actually winning.

## Voice check (suspect generic sentences and rewrites)
- Checked for the banned antithesis construction ("X isn't A, it's B"): the closest candidate, "Whatever 'best' means here, it cannot mean 'most adopted' on its own," was kept because it states a logical constraint rather than a decorative contrast; flagging for Remmy's judgement rather than asserting it is clean.
- Proverb flip used once: "Whoever said the customer is always right clearly never surveyed 225 of them and found their favourite tool is also their least favourite."
- No decorative "The reality?" style questions found; the escalating questions in "Is this just a vanity survey?" each carry a concrete concession and example.
- Em/en dashes: none (checked by search). Hyphens only in compound words (all-in-one, love-to-frustration, per-seat) and inside quoted vendor text.
- American spellings checked (analyze/color/favor/organize/realize/recognize/license/defense/behavior/customize): none found. "Licences" (ZoomInfo paragraph) and "favourite" use British spelling.
- Flagged proper nouns containing banned words: none found.

## Vendor ties flagged
- The GTM Engineering Newsletter's author, Alex Lindahl, is Creator in Residence at Clay, the vendor with the highest adoption figure quoted in the survey this article leans on most heavily. This is a direct, structural conflict (a Clay employee co-publishing a survey that finds Clay has near-universal adoption), named directly in the article's second paragraph. Still the single most important thing for Remmy to weigh before this goes out.
- GTM Engineer School's Pulse #51 issue promotes the newsletter's own paid cohort programme, which includes a Clay Enterprise seat as part of the fee; the tool pricing news used from this issue is reported, not sold, by Pulse itself, but the newsletter has its own commercial tie to Clay.
- GTM Tool Time again states it takes no sponsor money in the category it reviews; credited directly for having the most rigorous method of any source used.

## Names inferred rather than seen
- "Alex Lindahl" and "Garrett Wolfe" as the survey's authors: both named directly in the source email (seen).
- "Jared" for GTM Engineer Pulse: first name only, as signed in the newsletter, consistent with how this newsletter was attributed in the 6 Nov issue.
- "Marty" for GTM Tool Time: first name only, as in last week's issue.

## Completeness check against the brief
- [x] Collected and read the additional sources needed to answer the specific brief, with the widened search explained and justified above
- [x] 01-signal-map.md updated with the new angle, candidate angles, pick and stress test, and the redo noted explicitly
- [x] 02-article.md about 1,830 words; title 61 characters; one-sentence standfirst; byline exactly "By Mohammad H. Rahman"; bold declarative opener then hook
- [x] "What this means for your next quarter" with three actions; "Sources and further reading"; memorable final line; one question inviting comment; 7 hashtags
- [x] Numbers marked "(per [Newsletter])"; one direct quote under 15 words (Alex Lindahl, 7 words), attributed, with original link
- [x] 03-article-linkedin.html uses only h2, p, strong, em, ul, ol, li, a; no inline CSS or scripts; title not inside it
- [x] 04-image-manifest.md and issue.json updated; four images plus header cover rebuilt and viewed; no overflow warnings; no news_cover block
- [x] Review page `design-bw/newsletter-bw.html` rebuilt, no Copy buttons, Draft tag or PR link
- [x] "DRAFT: pending Remmy review" kept on every file
- [x] Does not mention Markoholics or any other venture
- [x] **Fixed while drafting these notes:** the article now names, in its own second paragraph, that Alex Lindahl (the source of the central 84%/8.8% figures) is Clay's Creator in Residence, and says explicitly that this is why the figure should be weighed carefully. This was missing from the first pass of 02/03 and added once the gap was spotted here.
- [x] This supersedes the earlier draft on this issue; the earlier article's distinct angle (vendor-number denominators) is preserved in git history, not deleted, but is no longer the active draft.
