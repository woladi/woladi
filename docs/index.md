# Adrian Wołczuk

**Staff Product Engineer · Agentic AI Workflows · Privacy-First AI Infrastructure · Design Systems**

I build web and native products, design systems, and tools that help developers process sensitive data locally. Over the past 15+ years, I’ve worked for Apple, CGI, KPMG, and Acxiom.

I’m currently on contract with a major tech company, building a new platform with coding agents as part of my daily workflow. I also built and launched a subscription SaaS product on my own and published five open-source packages on npm.

Open to **founding / staff engineering roles**, **technical co-founder** opportunities, and **selective consulting** — Q4 2026 availability.

My consulting work focuses on design systems, developer tooling, and privacy in AI applications.

→ awolczuk [at] gmail [dot] com · [LinkedIn](https://www.linkedin.com/in/adrianwolczuk) · [Portfolio](https://wolczuk.pl/en) · [GitHub](https://github.com/woladi) · Warsaw · Remote

---

## 🏆 Selected Work

### Enterprise Agentic Platform · 2026

I’ve shipped features across web and native apps, from reusable design system components to complete integrations. I design the architecture, direct coding agents, and review their changes against the platform’s release criteria.

### Enterprise PWA · CGI

I designed the architecture for an insurance PWA that achieved a **96% Google Page Speed score**.

- Component library with full Storybook documentation and testing
- Storyblok integration enabling visual editing independent of dev cycles
- AI-augmented delivery pipeline using Figma Code Connect to sync design tokens with production code

### [Prorok.pl](https://prorok.pl/) · Subscription SaaS

I built and launched this astrology app on my own. It combines astronomical calculations with AI-generated reports.

- **Streaming LLM responses** — Vercel AI SDK + Claude, token-by-token rendering
- **Custom auth bridge** — Clerk JWT decoded inside Supabase RLS policies (non-standard integration)
- **Heavy compute in serverless** — C library compiled to WASM, singleton-cached across requests
- **Subscription billing** — Stripe Checkout with dynamic pricing and promo codes

### Where I started · Prorok Sieciowy (c. 2001–2011)

At 14, I built **Prorok Sieciowy**, a Polish Harry Potter fan site, on the domain I now use for Prorok.pl. I wrote my own CMS in PHP and MySQL and ran the site for about a decade.

Polish Wikipedia still cites the site’s work, from [an article comparing griffins and hippogriffs](https://pl.wikipedia.org/wiki/Gryf) to [an interview with Robert Gamble](https://pl.wikipedia.org/wiki/Robert_Gamble).

---

## 🛠 Open Source — Privacy-First AI Ecosystem

I build tools that let developers choose what a cloud model sees. Two of them work together to extract text from a document on a Mac and mask detected personal data before sending the result to a model.

### Local pseudonymisation

**[pseudonym-mcp](https://github.com/woladi/pseudonym-mcp)** lets an application call `mask_text` locally before sending a prompt to a cloud model. It replaces detected personal data with tokens such as `[PERSON:1]` and `[PESEL:1]`. The application can then call `unmask_text` to restore the original values in the response.

Detection can miss sensitive information. [The project documentation](https://github.com/woladi/pseudonym-mcp#limitations) explains the limits of masking and how it fits into a broader GDPR compliance strategy.

```bash
claude mcp add pseudonym-mcp -- npx pseudonym-mcp
```

### The vision stack

I built three tools around Apple Vision for local OCR and image analysis on macOS.

- **[macos-vision](https://github.com/woladi/macos-vision)** — the foundation. Apple Vision OCR for Node.js, native and fast.
- **[macos-vision-mcp](https://github.com/woladi/macos-vision-mcp)** brings local OCR and UI testing to Claude Code and Claude Desktop. Agents can inspect accessibility trees and locate elements while screenshots stay on the Mac.
  - In [one test with a 44-page scanned PDF](https://github.com/woladi/macos-vision-mcp#readme), sending page images required about 73,500 input tokens. Sending the text and layout extracted by `analyze_document` required about 2,400, **roughly 97% fewer tokens**. Savings vary with page density and the model’s tokenizer.
- **[sortai](https://github.com/woladi/sortai)** — macOS CLI that OCRs every PDF and image in a folder with Apple Vision and writes native **Finder tags** (`#Faktura`, `#Umowa`, `#Bank`…) and **comments** into file metadata — instantly searchable in Spotlight, no database. Offline via Ollama by default; cloud LLMs optional, with `pseudonym-mcp` masking PII first.

```bash
claude mcp add macos-vision-mcp -- npx macos-vision-mcp
```

### The legal verifier

**[sententim](https://github.com/woladi/sententim)** checks Polish court case numbers against a local database of rulings sourced from SAOS. It uses SQLite and FTS5 to return `FOUND`, `NOT_FOUND`, or `AMBIGUOUS` offline. A missing match means the ruling wasn’t found in the local collection.

---

## ✍️ Writing

- [Your Obsidian Vault as a Private Second Brain — Powered by Local AI](https://woladi.github.io/woladi/obsidian-privacy-pipeline) — how to use `macos-vision-mcp` + `pseudonym-mcp` to mask detected personal data locally before querying your vault with a cloud model.
- [Your Messaging Apps as a Private Document AI — Powered by OpenClaw](https://woladi.github.io/woladi/openclaw-privacy-pipeline) — using `macos-vision-mcp` + `pseudonym-mcp` inside OpenClaw to extract text from WhatsApp, Telegram, or Slack documents and pseudonymise it before sending it to a cloud model.
- [Apple Vision vs Tesseract — A 50-File OCR-to-Markdown Benchmark](https://woladi.github.io/woladi/macos-vision-vs-tesseract-ocr-benchmark) — head-to-head OCR comparison on 50 PDFs with identical LLM formatter input; Tesseract wins on CER, Apple Vision wins on structural quality.
- [Privacy Tiers for Document AI — Three Pipeline Configurations](https://woladi.github.io/woladi/document-ai-privacy-tiers) — fully local vs local OCR + cloud LLM vs local OCR + pseudonymisation + cloud LLM: what each configuration protects, where the trade-offs are, and how to choose.
- [LLM as a Bridge Between Qualitative and Quantitative Research](https://woladi.github.io/woladi/llm-qual-quant-bridging) — using LLM-as-coder and LLM-as-judge to classify interviews and project free-form text onto validated scales (PHQ-9, BDI-II, SF-36), with bias, non-determinism, and IRB caveats.

---

## 🌍 Beyond the Code

Outside software I serve on the management board of a large residential community in Warsaw, co-managing a 7-figure budget and vendor contracts.

---

## 💻 Tech Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API_(MCP)-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Storybook](https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white)
![Storyblok](https://img.shields.io/badge/Storyblok-09B3AF?style=flat-square&logo=storyblok&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)

<!-- Edit README.md on main. GitHub Actions copies it to docs/index.md for GitHub Pages. -->
