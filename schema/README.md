# JSON-LD schema templates

Structured data tells search engines and AI systems what a page is about, in a format they read reliably. These templates use [schema.org](https://schema.org/) types.

| File | Put it on | Notes |
| --- | --- | --- |
| [`organization.jsonld`](organization.jsonld) | Every page, or at least the homepage | `sameAs` links your official profiles, so systems can tie them to one entity |
| [`service.jsonld`](service.jsonld) | Each service page | One `Service` per page |
| [`faqpage.jsonld`](faqpage.jsonld) | Pages with a visible FAQ | The questions and answers must appear on the page too |
| [`article.jsonld`](article.jsonld) | Blog posts and guides | Keep `dateModified` current when you update the post |

## How to use

1. Replace every `[placeholder]` with real data, and delete properties you cannot fill truthfully.
2. Add the JSON inside `<script type="application/ld+json"> ... </script>` in the page HTML, or through your SEO plugin.
3. Keep one `@id` per entity (for example `https://example.com/#organization`) and reuse it, so every page points at the same company.
4. Validate with the [Schema Markup Validator](https://validator.schema.org/).

## Common mistakes

- Marking up content that is not visible on the page (for example FAQs that only exist in the JSON).
- Adding properties a type does not accept. For example, `inLanguage` is not a property of `Service`; validators flag it.
- Different company names, addresses or founding years across pages and profiles.
