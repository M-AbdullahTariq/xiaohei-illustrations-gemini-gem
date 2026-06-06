# Setting up the Xiaohei Illustrator Gem (Gemini)

This converts the `ian-xiaohei-illustrations` skill into a Google Gemini **Gem**. A Gem can
hold the style rules (Instructions + Knowledge files) and generate images via the built-in
**Create image** tool (Nano Banana).

## What you need
- A Google account with access to Gemini Gems (gemini.google.com → "Gems" / "Explore Gems"
  → "New Gem").
- The files in this `gemini-gem/` folder. The 5 Knowledge files are already bundled in
  `gemini-gem/knowledge/`.

## Step-by-step

### 1. Open the Gem builder
Go to gemini.google.com → **Gems** → **New Gem** (or "Create a Gem").

### 2. Name + description
- **Name:** `Xiaohei Illustrator`
- **Description:** `Generates bizarre, clean, hand-drawn 16:9 Xiaohei-style article/note illustrations on a pure-white background.`

### 3. Instructions
Open `GEM-INSTRUCTIONS.md` in this folder. Copy **everything below its first heading line**
and paste it into the Gem's **Instructions** box.
- If the box rejects it for length, move the "## Workflow" sub-steps into a knowledge file and
  keep only Steps 1–2 + the "What you produce" / "Never produce" lists in the box.

### 4. Default tool
Set the **Default tool** to **Create image**. This makes every chat start in image-generation
mode so you don't have to ask for it each time.

### 5. Knowledge files
Click **Add files** and upload all 5 files from `gemini-gem/knowledge/`:
- `style-dna.md`
- `xiaohei-ip.md`
- `composition-patterns.md`
- `prompt-template.md`
- `qa-checklist.md`

(Optional) Also upload 2–3 example PNGs from `../examples/images/` as *visual* style
reference. Do NOT upload all of them — and the Instructions already tell the Gem not to copy
example compositions.

### 6. Save and test
Save the Gem. Then run a test prompt from `USER-PROMPTS.md`.

## Expectations (read this)

- **Renderer is Nano Banana, not gpt-image-1.** Images will be in the same *style and quality
  band* as your ChatGPT output, but not pixel-identical — they are different models.
- **One image per turn.** The Gem plans the full shot list, then generates images one at a
  time as you say "next". This is deliberate; Gemini's image tool is unreliable when asked to
  batch many images in a single turn.
- **No auto-save.** Gems can't write to a folder. The Gem will suggest a filename; you
  download each image and drop it into your notes yourself.
- **Iterate on text.** If annotations come out misspelled or crowded, ask for a regenerate
  with fewer labels — the Gem is instructed to do this.
