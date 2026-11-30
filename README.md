# PromptSmith

Text-to-image models only produce good images when the prompt spells out enough **details** (subject, objects, mood,
style, camera, lighting), but people usually start with a few words and do not know which details matter.
**PromptSmith** is an LLM assistant that closes this gap:

- it **asks targeted questions** to turn a rough idea into a complete, detailed prompt;
- it **predicts several user intentions** behind the idea (e.g. academic, romantic, nostalgic) and **completes the
  scene for each** with matching lighting, objects and mood, so the user chooses a direction instead of getting a
  single guess;
- it **refines the prompt together with the user**: an LLM critic checks the prompt against the original idea and
  suggests a fix, and the user's feedback is applied to one aspect at a time (for example only the lighting) instead
  of rewriting the whole prompt.

The goal is **human-AI co-creation**: the model contributes ideas and details, while the user stays in charge of the
creative decisions.

**Same idea, "a woman reading in a library":**

| | | | |
|---|---|---|---|
| **Naive prompt**<br/>*"a woman in a library"*<br/>3 random seeds | ![](figures/round1_seed1.jpg) | ![](figures/round1_seed2.jpg) | ![](figures/round1_seed3.jpg) |
| **PromptSmith**<br/>3 intent-based variants | ![](figures/variant_academic.jpg)<br/>*Academic investigation* | ![](figures/variant_romantic.jpg)<br/>*Romantic interlude* | ![](figures/variant_nostalgic.jpg)<br/>*Nostalgic escape* |

- **Naive prompt:** the model fills the missing details at random. Subject, framing and mood change with every seed,
  and the results look like generic portraits.
- **PromptSmith:** the scene stays the same, and each variant makes a deliberate choice of narrative, lighting and
  objects: a desk lamp and open books, candlelight and a vintage book, golden-hour light through the window.

How the prompt grows:

| Stage | Prompt |
|---|---|
| Round 1 · anchor | *a woman in a library* |
| Round 2 · six-field schema | *a woman sitting in a library, thoughtful, warm sunlight tones, a book on her lap, window and sunshine, realistic, film aura, medium close-up, dimly lit library* |
| Round 3 · one variant | *... soft candlelight casting shadows, vintage book on her lap, warm amber tones ...* |

## How it works

```mermaid
flowchart LR
    I["Rough idea"] --> R1["1 · Anchor<br/>subject + scene"]
    R1 --> R2["2 · Schema<br/>6 fields, locked"]
    R2 --> R3["3 · Variants<br/>3 creative directions"]
    R3 --> C["4 · Critic<br/>fit to the idea"]
    C --> G["Image<br/>+ CLIP score"]
    G --> F["Edit one field"]
    F --> C
```

1. **Anchor.** Reduce the idea to a short subject-scene description, using only the user's own concepts.
2. **Schema.** Fill six fields (colors, foreground objects, background mood, style, camera, lighting), either by asking
   one tailored question per field (guided mode) or by inferring them from free text (free-form mode). Filled fields
   are locked.
3. **Variants.** Propose three directions, each with an intent tag and a one-line reason. Variants may add to locked
   fields but never replace them.
4. **Critic, image, refine.** An LLM critic checks the prompt against the original idea and suggests one fix; the image
   is generated and scored with CLIP; the user edits one field at a time and repeats.

## Design highlights

- **One narrow job per LLM call.** Abstraction, schema, variants and critique are separate calls with separate
  instructions, which keeps each step small, checkable and less prone to drifting away from the user's idea.
- **Field-level edits.** The prompt is kept as six separate fields, so a change touches only its own field. Fields the
  user has set are locked in code: model proposals can extend them but not replace them, even if the model ignores its
  instructions.
- **Reliable structured output from a small local model.** Every step returns JSON; the parser strips code fences,
  extracts the first balanced `{...}` block, and falls back to safe defaults, so one malformed reply does not end a
  session. Round 1 is also checked against the user's wording; if it drifts, the user's own words are used instead.
- **Fits on one Colab T4.** Qwen2.5-7B-Instruct in 4-bit plus SDXL with CPU offload and VAE tiling.
- **Every session is logged** as JSON (schema, prompts, images, refine rounds, CLIP scores) for later analysis.

## Quick start

Open `promptsmith.ipynb` in Google Colab with a T4 GPU, run the cells, and call `run_promptsmith()`. Sessions are
written to `CC_final/outputs/` in your Google Drive.

Models: [Qwen2.5-7B-Instruct (4-bit)](https://huggingface.co/unsloth/Qwen2.5-7B-Instruct-bnb-4bit),
[SDXL base 1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0), OpenCLIP ViT-B/32.
The images above were generated with Stable Diffusion 3.5; the notebook uses SDXL by default.

## Credits

Course project for Computational Creativity, Leiden University (2025), by a team of three. Pipeline design: Shaowan Liang.
