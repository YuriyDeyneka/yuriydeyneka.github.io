# Agent Yuriy — Interactive AI Resume

A single-page resume site with a built-in client-side RAG (retrieval-augmented generation) agent. Visitors can ask "Agent Yuriy" questions about my background and get answers retrieved from a structured knowledge base — no backend, no API keys, no per-query cost.

**Live site:** https://yuriydeyneka.github.io/yuriydeyneka/

![QR code](assets/qr.png)

## What it does

The site has two views:

1. **Agent** — a Claude-style chat interface where the greeting "Hello, I'm Agent Yuriy. Ask me any questions." sits centered until you ask something. Replies stream in token-by-token, with cited sources and follow-up question chips after each answer.
2. **Resume** — a structured CV view with experience, domains, stack, and certifications.

A toggle in the top right flips between them.

## How the RAG pipeline works

Everything runs in the browser. There is no server, no API, no key.

```
[your question]
      │
      ▼
[embed via all-MiniLM-L6-v2 in WebGPU/WASM]   ← Transformers.js
      │
      ▼
[cosine similarity vs. 24 pre-embedded KB chunks]
      │
      ▼
[top-k chunks → templated first-person synthesis]
      │
      ▼
[token-by-token stream → chat bubble + sources + follow-ups]
```

Concretely:

- **Knowledge base.** The resume is decomposed into 24 atomic chunks (each role, project, skill cluster) with topic and date metadata. Defined as a JS array at the bottom of `index.html`.
- **Embedding model.** `Xenova/all-MiniLM-L6-v2` (a 22MB ONNX-quantized sentence transformer) is loaded from CDN on first page view, then cached in IndexedDB. Subsequent loads are instant.
- **Retrieval.** Query embeds the same way, ranked against the KB by cosine similarity. Top 1–2 chunks above a threshold are used.
- **Synthesis.** Retrieved chunks are converted from third-person (KB voice) to first-person (agent voice) and stitched with light templating. **No LLM, no hallucination risk** — every word originates in the curated KB.
- **Graceful degradation.** While the embedding model loads, a bag-of-words fallback handles queries instantly, so the chat is interactive on first paint.

## Project structure

```
.
├── index.html         # Entire site — HTML, CSS, JS, KB
├── 404.html           # Custom 404 styled to match the site
├── assets/
│   ├── qr.png         # Branded QR code (AT&T blue, YD logo)
│   ├── qr-card.png    # Print-ready share card with name + URL
│   └── qr-plain.png   # Plain black-on-white QR (small print fallback)
├── LICENSE
├── .gitignore
└── README.md
```

That's it. One HTML file, three image assets, no build step.

## Deploying to GitHub Pages

Already pushed to a repo? Skip to step 3.

1. **Create the repo.** On [github.com/new](https://github.com/new), pick a name. If you want the cleanest URL (`https://USERNAME.github.io`), name the repo exactly `USERNAME.github.io` using your GitHub handle. Otherwise the site lives at `https://USERNAME.github.io/REPO-NAME`.

2. **Push the files.** From a local clone:
   ```bash
   git clone https://github.com/USERNAME/REPO-NAME.git
   cd REPO-NAME
   # Copy in index.html, 404.html, assets/, LICENSE, .gitignore, README.md
   git add .
   git commit -m "Initial: Agent Yuriy interactive resume"
   git push origin main
   ```

3. **Enable Pages.** In the repo, go to **Settings → Pages**. Set:
   - Source: **Deploy from a branch**
   - Branch: **main** / folder: **/ (root)**
   - Save.

4. **Wait ~30 seconds**, refresh the Pages settings tab. A green box appears with the live URL. The first deploy can take up to 2 minutes; subsequent pushes redeploy in seconds.

## Customizing the knowledge base

To update what the agent knows, edit the `KB` array near the bottom of `index.html`. Each entry looks like:

```js
{
  id: "unique-slug",
  topic: "Short topic name shown in source pill",
  date: "Optional date string",
  text: "Third-person paragraph about the topic. The agent will convert this to first-person automatically when answering."
}
```

To add follow-up suggestions for a chunk, add an entry to the `FOLLOWUPS` object using the same `id`:

```js
FOLLOWUPS["unique-slug"] = [
  "Question one",
  "Question two",
  "Question three"
];
```

## Updating contact links

The four social links appear in two places in `index.html` — the topbar and the resume header. Search for these strings to update:

- `mailto:` for email
- `t.me/PlatoAlgorithm` for Telegram
- `x.com/YDeyneka_1` for X/Twitter
- `linkedin.com/in/yuriy-deyneka-732833224` for LinkedIn

Also update the `contact` chunk in the KB so the agent reports the new info correctly.

## Tech stack

- Plain HTML, CSS, JavaScript — no framework, no build tool
- [Transformers.js](https://huggingface.co/docs/transformers.js) (Xenova) for in-browser embedding
- [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) — 384-dim sentence embeddings, ONNX-quantized
- ~50KB total HTML payload, ~22MB lazy-loaded model (cached after first visit)

## License

MIT — see `LICENSE`.

---

Built by Yuriy Deyneka. Questions? [Ask the agent.](https://yuriydeyneka.github.io/yuriydeyneka/)
