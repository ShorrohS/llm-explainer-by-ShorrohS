# Yellow Thread — Minimalistic 3D LLM Studio

An interactive, single-file 3D WebGL studio that explains the end-to-end journey of tokens from a user's screen to final model output.

- **Live Demo (GitHub Pages):** https://shorrohs.github.io/llm-explainer-by-ShorrohS/
- **Repository:** https://github.com/ShorrohS/llm-explainer-by-ShorrohS

---

## Dual-Audience Design

Every stage includes a live **`ELI10`** / **`PM / Interview`** toggle:
- **ELI10:** Concrete physical metaphors, zero undefined jargon, and immediate visual cause-and-effect for first-time learners and Class 10 students.
- **PM / Interview:** System boundaries, latency/cost drivers, failure modes, and architecture trade-offs for Product Managers and system-design interviews.

---

## 10 Interactive Stages

1. **Boundary** — Client/server validation, PII/injection checks, and request payload assembly.
2. **Tokens** — Live subword splitting, UTF-8 byte ranges, context budget meter, and non-Latin/Malayalam token inflation (`"Washington"` vs. `"Ezhuthachan"` vs. `"എഴുത്തച്ഛൻ"`).
3. **Vectors** — Semantic vector clustering and an interactive **RoPE** positional encoding toggle.
4. **Attention** — Interactive Q/K/V attention matrix, causal masking, head switcher, and 3D weighted attention arcs for disambiguating `"Washington"` (place vs. person).
5. **Layers** — Transformer block anatomy (`LN → MHA → +Res → LN → MLP → +Res`), frozen weights vs. per-request KV-cache sizing (`FP16` / `INT8`).
6. **Decode** — Logits, Temperature, Top-K / Top-P (nucleus) filtering, and weighted autoregressive token sampling.
7. **RAG** — Vector vs. BM25 vs. SQL/ACL retrieval, Top-K selection, and distractor-chunk failure simulation.
8. **Adapt** — Interactive PM Decision Matrix comparing Prompting, RAG, and LoRA/QLoRA across freshness, ACLs, and schema strictness.
9. **Agents** — Bounded `Plan → JSON Call → Sandbox → Observe` loop with timeout/guardrail simulation.
10. **Modalities** — Compute comparison across autoregressive Text, latent-denoising Image steps, and temporal Audio/Video budgets.

---

## Features

- **Minimalistic Zen Split-Pane UI:** Persistent 3D Three.js viewport paired with a synchronized inspector & lab.
- **Light & Soft Dark Modes:** Eye-friendly archival paper light theme and warm charcoal dark theme (`☀ Light` / `☾ Dark`).
- **Two-Track Gauntlet:** Interactive **Class 10 Exam** and **PM Interview** diagnosis mode that links directly back to the responsible 3D layer.
- **Zero Build Step:** Self-contained single `index.html` using ES module `importmap` for Three.js + `OrbitControls`, with a 2D SVG fallback.

---

## Run Locally

Open `index.html` directly in Chrome or any modern browser (internet connection required for the Three.js CDN), or serve locally:

```bash
npx serve .
```

See [PRD.md](PRD.md) for the product plan, UI design system, and content strategy.
