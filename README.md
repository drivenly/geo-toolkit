# GEO Toolkit

![GEO Toolkit by Drivenly](assets/geo-toolkit-cover.png)

Free templates and checklists to help a company get found and cited in AI answers (ChatGPT, Gemini, Perplexity, Claude, Google AI Overviews and AI Mode), not only in classic Google results.

Maintained by [Drivenly](https://drivenly.io), an AI marketing and SEO agency. Read the guide to the toolkit: [Free GEO Toolkit](https://drivenly.io/free-geo-toolkit/).

## What is GEO?

**GEO (Generative Engine Optimization)** is the work of making a brand easy for AI assistants to understand, trust and cite. **AEO (Answer Engine Optimization)** is the same idea applied to direct answers, such as featured snippets and "People also ask".

Both build on SEO. They add three things:

1. **A clear entity:** the same name, description and facts about the company everywhere.
2. **Extractable content:** short definitions, lists, tables and answers that a model can quote.
3. **Third-party proof:** reviews, directories, press and data that mention the brand.

## What is in this repository

| Folder | What it holds | Use it to |
| --- | --- | --- |
| [`llms-txt/`](llms-txt/) | An `llms.txt` template with notes | Give AI crawlers a short map of your site |
| [`schema/`](schema/) | JSON-LD templates for Organization, Service, FAQPage and Article | Describe your company and pages in structured data |
| [`checklist/`](checklist/) | An AI visibility checklist | Audit a site and its off-site presence |
| [`prompts/`](prompts/) | Prompt sets to measure AI visibility | Check, month after month, whether assistants mention you |

## How to use it

1. Run the [checklist](checklist/ai-visibility-checklist.md) on your site and note the gaps.
2. Fill in the [schema templates](schema/) and the [llms.txt template](llms-txt/llms.txt.template) with your real data.
3. Validate the JSON-LD with the [Schema Markup Validator](https://validator.schema.org/) and Google's [Rich Results Test](https://search.google.com/test/rich-results).
4. Measure a baseline with the [prompt sets](prompts/ai-visibility-prompts.md), then repeat every month.

## Rules we follow

- Only publish facts that are true and that you can show. Never invent reviews, awards, clients or numbers.
- Keep the same company facts (name, address, founding year, services) on your site and on every profile.
- Do not buy links or swap links in bulk. It puts the domain at risk in Google.

## Contributing

Issues and pull requests are welcome: corrections, new schema types or better checks.

## License

[MIT](LICENSE). You can use, change and share everything here. A link back to [drivenly.io](https://drivenly.io) is appreciated, not required.
