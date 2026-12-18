# Product Requirements Document (PRD): Yellow Thread — Minimalistic Zen LLM Explainer

**Role:** Senior Product Manager  
**Target Artifact:** Single-file, self-contained `index.html` (Three.js + OrbitControls + GSAP / clean ES modules with 2D SVG fallback)  
**Design Ethos:** *Minimalistic Zen Studio* — calm, high-contrast, zero-clutter, and 100% synchronized between 3D visual and interactive lab.

---

## 1. Executive Summary & Problem Statement

The current `index.html` suffers from **cognitive overload** and **visual-content disconnect**:
- **Cluttered Layout:** A 540px 3D hero, a scrollable Inspector, a separate Hands-On Lab, a redundant right-hand `.rail` sidebar, and a 5-question Exam section are all stacked vertically.
- **Visual-Content Disconnect:** Adjusting sliders in the Hands-On Lab scrolls the 3D WebGL stage off-screen, breaking cause-and-effect.
- **Decorative 3D Noise:** A spinning `TorusKnotGeometry`, 10-node ring, and dense floating labels distract rather than teach.
- **Repetitive, Verbose Copy:** Boilerplate `.lens` callouts repeat the same generic sentence across all 10 stages, while several simulations contain accuracy bugs (e.g., 8-token truncation hiding `"Washington"` in Attention, alternating Attention/MLP layers).

**Product Goal:** Transform the app into a **calm, zero-scroll, split-pane interactive studio** where every word is up-to-the-point, every 3D object has a clear pedagogical job, and both a **Class 10 student** and a **New Product Manager** can master end-to-end LLM mechanics without feeling overwhelmed.

---

## 2. UI & Visual Design System ("Minimalistic Zen Mode")

### 2.1 Spatial Layout (Desktop `100vh` Zero-Scroll Studio)
Replace the long scrolling page with a locked, distraction-free studio grid:

```text
+-----------------------------------------------------------------------+
| [Y] Yellow Thread   |  01 · 02 · [03] · 04 ... 10  |  [Learn | Quiz]  |  <- 52px Top Bar
+-----------------------------------+-----------------------------------+
|                                   |  STAGE 03 · VECTORS               |
|                                   |  [ ELI10 ]  [ PM / Interview ]    |
|      3D ZEN VIEWPORT (55%)        |-----------------------------------|
|                                   |  Crisp 1-sentence takeaway.       |
|   - Calm matte charcoal canvas    |  2-3 key metrics (inline pills).  |
|   - Stage-specific 3D diorama     |                                   |
|   - Smooth GSAP camera framing    |  [ INTERACTIVE LAB ]              |
|   - Only active/hovered labels    |  1-2 focused controls that        |
|                                   |  directly drive the 3D scene.     |
|   [ < ]  [ Play/Pause ]  [ > ]    |                                   |
+-----------------------------------+-----------------------------------+
```

- **Left Pane (55% width):** Persistent 3D WebGL stage. Never scrolls away when interacting with controls.
- **Right Pane (45% width):** Single unified panel combining the Stage Explanation + Audience Toggle + Interactive Lab. Internal padding `28px–36px`, max line width `58ch`.
- **Removed Redundancies:**
  - Eliminate the right-hand `.rail` sidebar (duplicated top `.mini` nav).
  - Move the **Exam & PM Interview Gauntlet** into a dedicated `[Learn | Gauntlet]` top-bar mode switch so it never clutters the learning canvas.
- **Responsive Mobile (`< 960px`):** Sticky 38vh 3D viewport on top, scrollable Lab & Explanation below.

### 2.2 Color, Typography & Restraint
- **Palette:**
  - Background: `#0B0B09` (deep matte obsidian)
  - Surface: `#12120F` (subtle elevation, no heavy drop shadows)
  - Hairline Borders: `1px solid rgba(255, 255, 255, 0.08)`
  - Primary Text: `#F4EFE6` | Muted Text: `#9A9484`
  - **Single Accent (`#FFD52E` Warm Amber):** Reserved *exclusively* for the active stage, active token, or primary signal flow. No rainbow clutter except when encoding semantic clusters.
- **Typography:**
  - Headings: Clean editorial sans/grotesk (`clamp(20px, 2vw, 28px)`), tight tracking.
  - Body: `15px / 1.55` for effortless reading.
  - Numbers/Tokens/JSON: Tabular `ui-monospace` (`font-variant-numeric: tabular-nums`) so numbers never jitter when sliders move.

### 2.3 3D WebGL Zen Rules
1. **Kill the `TorusKnotGeometry`:** Replace generic shapes with **one clean, stage-specific 3D diorama** per stage.
2. **Smooth Camera Choreography:** Use GSAP (or damped `lerp`) to glide the camera smoothly into each stage's focal point instead of calling `clear()` and snapping.
3. **Calm Motion:** Remove full-scene spinning (`group.rotation.y += ...`). Keep motion slow and purposeful—only animate active data packets or gentle breathing drift.
4. **Label Discipline:** Show 3D text labels **only** for the currently selected/hovered token or node. Never render 10+ overlapping labels at once.
5. **Meaningful Play Mode:** Clicking **Play** animates the *internal process* of the current stage (e.g., tokens flowing through Attention beams, or autoregressive decoding step-by-step) rather than flipping stages every 0.67 seconds.

---

## 3. Content Strategy ("Up-to-the-Point, Zero Fluff")

### 3.1 Strict Word-Count Budgets (Per Stage)
To prevent overwhelming learners, every stage in the Right Pane must obey a strict editorial budget:
- **Stage Headline:** ≤ 8 words (e.g., *"Tokens: Words are not the model's unit"*).
- **Audience Explanation (`ELI10` or `PM / Interview`):**
  - **Core Mental Model:** 1 crisp paragraph (**≤ 40 words**).
  - **Key Rule / Trade-off:** 1 highlighted callout (**≤ 22 words**). *No repeated boilerplate across stages.*
  - **Metrics Strip:** Maximum **3** compact KPI pills (e.g., `Tokens: 14`, `Inflation: 2.3×`, `Budget: 15%`).

### 3.2 Dual-Audience Voice & Framing
| Dimension | **ELI10 Mode** (Class 10 Student) | **PM / Interview Mode** (New PM) |
| :--- | :--- | :--- |
| **Goal** | Build intuition via concrete physical analogies. | Build system-design judgment & unit-economics fluency. |
| **Language** | Everyday objects (reception desk, puzzle tiles, librarian, calculator). Zero undefined jargon. | System boundaries, latency (TTFT/TPOT), cost drivers, failure modes, evals. |
| **Prompting Action** | *"Click 'Ezhuthachan' to see why it splits into more pieces."* | *"Compare token inflation across scripts; budget context for RAG + output."* |

### 3.3 Canonical Running Thread
Thread the same running example—`"Absolute Ezhuthachan — explain why Washington can mean a city or a person."`—from Stage 1 through Stage 7 so the user experiences continuous cause-and-effect rather than disconnected toy demos.

---

## 4. Product Plan & Stage-by-Stage Upgrade Blueprint

### Phase 1 (P0): Core Layout, Zen 3D & Accuracy Fixes
*Fixes broken math and establishes the Zen Split-Pane Studio.*

1. **Split-Pane Studio + Mode Switch:** Implement `100vh` split layout (`55%` 3D / `45%` Panel) and `[Learn | Gauntlet]` header toggle.
2. **Fix Stage 4 (Attention) Window:** Expand/filter the attention window to **16+ tokens** (excluding raw whitespace clutter or clearly marking `␠`) so `"Washington"` and `"Ezhuthachan"` are both visible and inspectable in the default prompt.
3. **Fix Stage 5 (Transformer Anatomy):** Correct the layer stack so every Transformer block accurately displays **LayerNorm → Multi-Head Attention → +Residual → LayerNorm → MLP/FFN → +Residual** (never alternating Attention-only / MLP-only layers).
4. **Fix Stage 3 (Semantic Embeddings):** Replace random hash embeddings with curated **semantic concept axes** (Geography, Person/Author, Literature, Function Words) so `"city"`, `"capital"`, and `"Washington (place)"` genuinely cluster in 3D space.
5. **Fix Stage 6 (True Weighted Sampling):** Use actual probability-weighted sampling from the filtered Top-K / Top-P distribution (including the boundary token that crosses `p`).

### Phase 2 (P1): Stage-Specific 3D Dioramas & Crisp Interactive Labs
*Ensures 1-to-1 alignment between right-pane controls and left-pane 3D visuals.*

| Stage | Interactive Lab (Right Pane) | Synchronized 3D Zen Visual (Left Pane) |
| :--- | :--- | :--- |
| **01. Boundary** | Preset selector + User Prompt + Guardrail badge (PII / Injection / Length). | Minimalist glass **Gateway Plane**: clean payload packet passes through; flagged input turns amber/red and halts. |
| **02. Tokens** | Clickable subword chips + English vs. Malayalam inflation comparison. | Floating **Token Blocks** sized by UTF-8 byte length; clicking a chip highlights its 3D block & ID. |
| **03. Vectors** | Cosine neighbor list + **RoPE Position ON/OFF** toggle. | **3D Vector Cloud** with subtle cluster rings; toggling RoPE shifts identical tokens along a positional helix. |
| **04. Attention** | `Place` vs. `Person` disambiguation toggle + **Head 1 / Head 2** switcher + compact heatmap. | **Curved Light Arcs** from the selected Query token to Key tokens; arc thickness & opacity = live softmax weight. |
| **05. Layers** | Depth slider (`2–12`) + **KV-Cache VRAM Calculator** (Context × Layers × Precision). | **Vertical Stack** of dual-sublayer blocks + a glowing **KV-Cache Column** on the side that grows with depth/tokens. |
| **06. Decode** | Temperature, Top-K, Top-P sliders + `Sample Next` / `Auto-Stream`. | **3D Probability Bars** rising above the active stream; dimmed bars = pruned by Top-K/Top-P. |
| **07. RAG** | `Vector` vs. `BM25` vs. `SQL` toggle + **Inject Distractor Chunk** toggle. | **3 Floating Document Slabs** flying from an external index shelf into the context frame. |
| **08. Adapt** | **PM Constraint Matrix** (Freshness, Privacy, Format Strictness) → live recommendation. | **3 Architectural Nodes** (Prompt / RAG / LoRA Weights); active recommendation illuminates cleanly. |
| **09. Agents** | `Step` button + **Simulate Timeout / Loop Cap** toggle + concise trace log. | **4-Node Cycle** (Plan → JSON → Sandbox → Observe) with a travelling amber pulse and step counter. |
| **10. Modalities** | `Text` vs. `Image` vs. `Audio/Video` + **Denoising Step Slider** (for Image). | **Text:** sequential blocks; **Image:** 3D patch grid clearing from noise to crisp; **Video:** stacked temporal frames. |

### Phase 3 (P2): Two-Track Assessment Gauntlet
Move assessment into the dedicated **`Gauntlet`** mode in the top bar:
- **Track Toggle:** `[ Class 10 Exam ]` vs. `[ PM / System Design Interview ]` (5 focused scenario questions per track).
- **Interactive Diagnosis:** User selects **(1) Responsible Layer** and **(2) Bounded Fix** before revealing the explanation.
- **3D Feedback:** Submitting highlights the exact responsible 3D layer in `#FFD52E` (or `#FF776B` if incorrect, showing the right layer).
- **Progress Pill:** Subtle `Score: 4/5` indicator in the Gauntlet header.

---

## 5. Acceptance Criteria & Quality Bar

1. **Zero-Scroll Desktop Experience:** All controls, explanations, and the 3D stage fit cleanly inside a `1280×800`+ viewport without scrolling the outer page.
2. **Real-Time 1:1 Sync:** Every slider, toggle, and preset visibly updates the 3D scene, metrics, and inspector within `< 16ms` (no full scene rebuild stutter).
3. **Resilient Single-File Delivery:** Clean, readable, modular ES-module JavaScript inside a single `index.html`, with a minimal 2D SVG fallback if WebGL/CDN is unavailable.
4. **No Fake States:** Every button, slider, and toggle performs real deterministic math.
