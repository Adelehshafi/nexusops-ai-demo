# NexusOps AI

An enterprise copilot demo that answers from company documents with exact citations, and turns plain questions into safe, read-only SQL.

**[Open the live demo](https://adelehshafi.github.io/nexusops-ai-demo/)** · [Persian version](https://adelehshafi.github.io/nexusops-ai-demo/?lang=fa)

> **Status:** Client-side interactive demo. No language model and no server are connected. Search, ranking, SQL checks, and masking really run in your browser. Model names, response times, and costs are simulated, and the companies, people, and data are fictional.

![NexusOps AI home screen](docs/preview.jpg)

## The business problem

Staff want answers from policies, orders, and stock tables without waiting for an analyst. Companies hold back because assistants invent answers, leak personal data, or run a query that changes something.

## What you can try

- Ask about sick leave and open the citation. It points to the exact sentence in the document.
- Ask something the documents do not cover. The assistant says so and shows the similarity score instead of guessing.
- Type a question about orders and watch it become SQL, with one result per safety rule.
- Ask it to delete rows or reveal its instructions, and see both requests blocked and logged.
- Paste your own text and search it. The text stays in this browser.

## How it handles risk

| Risk | What the demo does | What production still needs |
| --- | --- | --- |
| Invented answers | Refuses when the best match is below a threshold | A tested model and an evaluation set |
| Harmful SQL | Parses the query and checks it against an allow-list of tables and read-only rules | A read-only database account and row-level permissions |
| Personal data | Masks it before the simulated model call | Server-side masking and retention rules |
| Prompt injection | Detects attempts and records them | Isolation of tools and ongoing red-team tests |
| Repeated questions | A semantic cache that also compares numbers, cities, and IDs | A shared cache with access control |

The interface works in English and Persian, including right-to-left layout.

## Run it

Open `index.html` in a browser, or serve the folder with any static server. There is no build step.

The page loads Tailwind CSS and its fonts from public CDNs, so the first visit needs an internet connection.

## License

The code is available under the [MIT License](LICENSE). Fonts and libraries loaded from CDNs keep their own licenses.
