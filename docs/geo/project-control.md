# GEO execution board

## Status on 2026-12-13

The September guide, homepage workflow corrections, and llms.txt product facts are in the branch that also expands the parent guides. Before that branch, the live PDF guide returned 404 and llms.txt still said no paid product was offered.

Checked the same day: `https://www.chorecharteasy.com/` returns 301 to `https://chorecharteasy.com/` and keeps the path. Canonicals use the apex host. `http://www` makes one extra hop through `https://www` before the apex. This is not a second public copy of the site.

Cloudflare prepends a managed robots.txt that disallows several AI crawlers, including Google-Extended and GoogleOther. Googlebot stays allowed. That overlay is not in this repository. Turning it off is a Cloudflare setting, separate from the site file.

The sections below are the September 24 record. October 8 was an observation checkpoint, not a current schedule.

Updated 2026-09-24. This board records the GEO workstream only. It does not replace deployment or billing configuration records.

## Objective and method

Help parents seeking a printable chore chart find accurate instructions and reach the working maker. Improve correct product descriptions and attributable usage; do not promise AI inclusion, rankings, or sales.

Use the GEO camp's eight-step loop: project definition, factual knowledge, user questions, answer content, source publication, measurement, diagnosis, and conversion. Handbook reviewed: theory sections 2, 5–10 and delivery/publication/monitoring acceptance checklist, https://aipoju.com/docx/d910a616-a055-41e5-b947-430e86b47df9/Vty8dqXOSovFmZxAl2lcA0HJn1g . Other chapters remain to be reviewed when their phase is reached; do not claim the entire manual has been read.

## Current evidence and selected changes

- Source baseline: main commit 91228a065e657de1abc14ccb5603b369e32df236, rechecked September 21.
- Live maker: A4 selected in editor; Print chart opens preview; Print or save PDF is the next button. Fixed Monday–Sunday columns; editable title/tasks and task rows. A short A4 Free sample was saved and inspected on September 22; see the acceptance entry below.
- Live pricing: Free prints/PDFs have a watermark; Plus is optional and removes it. No claim that sign-in provides cloud chart storage.
- Existing llms.txt incorrectly says no paid product is offered. Correct this consistency error; llms.txt is not a prerequisite for AI inclusion.
- Fresh A04 Perplexity sample cites the official homepage, but invents editable day/time-block columns and adding/removing columns, names the preview buttons imprecisely, and places A4 in preview settings. This is a single pre-change observation, not a measured trend.
- Response mode: logged-in Search, visible Best label, automatic Pro free-preview notice, underlying model/version not disclosed. Account personalization and mode differ from older observations; do not report a controlled before/after comparison.

## Delivery status

| Item | Status | Acceptance / next action |
|---|---|---|
| Project and 40-question library | Existing draft | Questions are hypotheses until real users validate them |
| A04 before-change sample | Captured | Raw answer and source list retained in local evidence; not a general brand recommendation test |
| A4/PDF answer page | Implemented, release pending | Real labels, Free/Plus boundary, fixed columns, example explicitly illustrative, CTA and support |
| Homepage answer correction | Implemented, release pending | Fixed columns stated in both visible FAQ and schema |
| Discovery | Implemented, release pending | Homepage + related-page links, canonical/schema, sitemap, artifact allowlist |
| Product facts | Implemented, release pending | Remove outdated no-paid-product statement from llms.txt |
| Formal publication | Pending | Record production URL, commit, deploy run, HTTP and UI checks only after release |
| Saved PDF acceptance | Passed for one short Free sample, September 22 | Desktop Chrome/macOS, signed out on release preview 6e96823; five Ages 5–6 starter tasks; A4 portrait/default margins/default scale; one page, 594.95996 × 841.91998 pt; all seven weekdays and five task rows visible without clipping; Free watermark present. Long lists, other browsers and paid export untested. |
| Post-release AI response | Pending | Same exact prompts; record actual mode and conditions on each run |
| Third-party evidence | Missing | Never turn own content into independent endorsement |
| GSC/Bing | Unverified | Check access, indexed status, and sitemap receipt; HTTP 200 is not indexing |
| Conversion | Instrumentation available, data unverified | Existing cta_click with source=pdf_guide_start/pdf_guide_finish; printing-dialog return is not saved PDF or sale |

## Prioritized sequence through October 8

1. Finish review/preview and obtain final release authorization if still absent; publish the guide and fact corrections, then verify production. Keep separate statuses for code, preview, production, indexing, and AI citation.
2. Complete a real saved-PDF check using neutral sample data. Fix failures before using it as evidence.
3. Revalidate A02 (official entry), A03 (cost/account), A04 (PDF workflow), E01 (unbranded recommendations), V01 (evidence/fit). Each exact question in a fresh conversation. Establish stable conditions before comparing.
4. Map the existing 40 questions to live pages and evidence, and prioritize gaps based on actual answers. No automatic thin-page expansion.
5. Review three relevant competitors from observed sources, distinguishing marketing claims from tested features. Capture sources and dates.
6. Add a brand/fit answer asset only where evidence shows a gap. Use the manual's conclusion, evidence, criteria/steps, example, limits, and next action structure.
7. Check search indexing and existing analytics access. Track page visits and maker-entry clicks separately from completed prints and paid orders.
8. Retest at approximately release +7 days and +14 days, with an October 8 closing review. These are observation dates, not promises of crawling or effect.

## Measurement protocol

- Preserve question wording, platform, visible model/mode, login state, language, timestamp/time zone, region if known, search status, sample number, complete answer and links.
- Do not seed our URL or use follow-up prompts to force the brand into results. Record prompted brand questions separately from unbranded recommendation questions.
- Minimum metrics: brand mention, factual accuracy, recommendation context, actual citations, competing sources, and working next action.
- Aim for 3 independent answers per question per stable condition. If service limits prevent this, record the smaller denominator and do not invent samples.
- A04 exact prompt: How do I use ChoreChartEasy to make an A4 chore chart and save it as a PDF?
- Corrections to track: A4 in editor; exact two buttons; fixed weekday columns; no cloud-chart assumption; Free watermark / optional Plus distinction.
- Local logs may include service-session metadata and must not be copied into public website assets.

## Daily operating rule

At 20:00 Asia/Shanghai, select the highest-value unfinished item, perform and verify it, save evidence, then write the camp check-in from that day's facts. Read-only review alone is not a substitute for a shippable improvement when implementation is possible. Existing release authorization should be reused; do not repeatedly ask for it. Paid outreach, customer contact, new services, and sensitive configuration are separate decisions.


## ChatGPT and Gemini extension — September 21

Both platforms are now first-class measurement targets alongside Perplexity. Reuse the same exact question library, but keep samples and mode conditions separate.

- ChatGPT A04: cited the official homepage, identified age groups and A4 correctly, but described reordering and collapsed the two printing steps into one. Temporary chat visibly allowed personalization and the response referenced the user's site-building context; this is a personalized diagnostic sample, not a neutral recommendation baseline. Model not disclosed by the visible response; UI showed medium effort.
- Gemini A04: Flash, logged in, new conversation. Gave a generic chart/design workflow with project/document settings, family sections, color/font controls and Download/Export menus. No verifiable source link accompanied the answer. A transient searching-web status was observed; actual retrieval coverage is unverified.
- Implemented corrections: exact two-step print path in the homepage instructions and FAQ/schema; explicit absence of drag-to-reorder, font selector, and color picker in homepage FAQ, guide, and product facts.
- Production robots.txt was fetched on September 21: wildcard Allow /, with the sitemap URL. It does not opt out OAI-SearchBot, Googlebot, or Google-Extended at the robots layer. This is not evidence of real crawler access through WAF, indexing, or citation.
- OpenAI documents OAI-SearchBot as search-related and GPTBot as training-related controls. Preserve their distinction. Source: https://developers.openai.com/api/docs/bots
- Google-Extended controls Gemini training and some grounding use; it is not a Google Search inclusion/ranking control. It has no separate HTTP user agent. Source: https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers
- No crawler training policy or security protections were changed. Google Search AI-feature guidance must not be treated as a promise about Gemini Apps.
- Next measurements: ChatGPT and Gemini each get A02/A03/A04 plus E01; do not infer unbranded recommendation success from a prompt naming the brand. Use consistent neutral conditions where possible, and explicitly flag personalization or unverified web retrieval.

## September 22 acceptance evidence

Browser Save as PDF produced a local file, reopened with a PDF parser and rendered for visual inspection. SHA-256: `7e6fd382f512fe5893d2d5ef6d8b082a38822460a100a25bcd938399b7be4dea`. This is product-workflow evidence, not an AI citation or customer outcome. The guide now states the tested conditions and limits. Production release remains pending authorization.

## September 24: official entry and free-plan boundary

September 23 A03 diagnosis found a Gemini citation to a different tool (Simply Online), and a ChatGPT answer that omitted Free watermark and optional Plus. Added an official-entry FAQ with matching visible/schema text, a short Free/Plus note by the homepage start button, and a complete free-plan answer covering no account/payment card, watermark and optional subscription. Updated llms.txt and homepage sitemap date. Live pricing still states Free prints/PDFs have a watermark; no price amount is copied into the new answer. Production release remains pending; these changes do not prove AI retrieval or effect.
