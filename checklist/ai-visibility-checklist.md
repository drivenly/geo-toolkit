# AI visibility checklist

Use this to audit a site and its presence on other sites. Tick what is done; the unticked items are your plan.

## 1. Entity: is it clear who you are?

- [ ] The homepage says in one sentence what the company does, for whom and where.
- [ ] Company name, address, phone and founding year are the same on the site and on every profile.
- [ ] `Organization` structured data is on the site, with `sameAs` links to the official profiles ([template](../schema/organization.jsonld)).
- [ ] An About page names the founders or team, with links to their professional profiles.
- [ ] The business profile on Google (and Bing Places and Apple Business Connect) uses the same name and address as the site.

## 2. Content: can a model quote you?

- [ ] Each service has its own page that answers: what it is, who it is for, how it works, what it costs or how pricing works.
- [ ] Key pages open with the direct answer in the first two sentences.
- [ ] Definitions, comparisons and steps are written as short paragraphs, lists or tables, not only as images.
- [ ] Pages that answer common questions have a visible FAQ, marked up with `FAQPage` ([template](../schema/faqpage.jsonld)).
- [ ] Articles show an author, a publication date and a last-updated date.
- [ ] Facts and numbers on the site have a source and a date.
- [ ] An `llms.txt` file lists the pages you want cited ([template](../llms-txt/llms.txt.template)).

## 3. Technical: can crawlers read you?

- [ ] `robots.txt` does not block the AI crawlers you want to allow (for example OAI-SearchBot, PerplexityBot, Google-Extended, ClaudeBot). Check each vendor's documentation for current names.
- [ ] Main content is in the HTML, not only loaded by JavaScript after the page opens.
- [ ] Pages are indexed in Google Search Console and Bing Webmaster Tools. Bing's index feeds several AI assistants.
- [ ] Structured data validates without errors.
- [ ] Each page has a unique title and description.

## 4. Off-site: do others talk about you?

- [ ] Profiles on the review and agency directories your buyers use, with the same description as the site.
- [ ] Real reviews from real clients, asked for regularly, never bought or incentivised.
- [ ] Mentions in independent sources: press, industry newsletters, podcasts, events, university or partner pages.
- [ ] Original data or research that others can cite.
- [ ] Presence where your buyers ask questions (communities, forums), with useful answers, not promotion.

## 5. Measurement: are you improving?

- [ ] A fixed set of buying questions, tested monthly in the main assistants ([prompt sets](../prompts/ai-visibility-prompts.md)).
- [ ] For each answer: are you mentioned, in what position, and which sources are cited.
- [ ] AI Overviews and AI Mode data from Google Search Console, reviewed monthly.
- [ ] Referral traffic from AI assistants tracked in your analytics.
