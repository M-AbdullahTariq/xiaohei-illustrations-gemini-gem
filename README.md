# Xiaohei Illustrations — Gemini Gem

A **Google Gemini Gem** adaptation of the *Xiaohei* illustration style: it turns the key
judgments, processes, structures, states, or metaphors in an article or note into clean,
bizarre, 16:9 hand-drawn explanatory images on a pure-white background.

The recurring character "Xiaohei" — a small solid-black creature with white-dot eyes, thin
legs, and a deadpan expression — performs the core action of each scene instead of just
decorating it.

> **Credit / original author.** The Xiaohei visual language, style rules, and example images
> are the work of **Ian**, originally released as the `ian-xiaohei-illustrations` skill.
> This repository only re-packages that style as a Gemini Gem; all design credit belongs to Ian.
>
> - GitHub: <https://github.com/helloianneo>
> - Website: <https://www.ianneo.xyz/opc>
> - X/Twitter: <https://x.com/ianneo_ai>
>
> See [`NOTICE.md`](NOTICE.md) and [`LICENSE`](LICENSE).

---

## Results from the Gem

Generated with this Gem in Gemini (Nano Banana):

![Easy-attach vs long-term build](gemini-gem/Output/Output1.jpg)

![World-building possibilities](gemini-gem/Output/Output2.jpg)

---

## What's in here

```
gemini-gem/
├── GEM-INSTRUCTIONS.md   # paste into the Gem's Instructions field
├── SETUP.md              # step-by-step Gem builder walkthrough
├── USER-PROMPTS.md       # prompts to use once the Gem is built
├── knowledge/            # 5 files to upload as Gem Knowledge
│   ├── style-dna.md
│   ├── xiaohei-ip.md
│   ├── composition-patterns.md
│   ├── prompt-template.md
│   └── qa-checklist.md
└── Output/               # example results from the Gem
examples/images/          # original style-reference images (by Ian)
```

## Quick start

1. Open [`gemini-gem/SETUP.md`](gemini-gem/SETUP.md) and follow the 6 steps.
2. In short: create a new Gem → paste [`gemini-gem/GEM-INSTRUCTIONS.md`](gemini-gem/GEM-INSTRUCTIONS.md)
   into Instructions → set the default tool to **Create image** → upload the 5 files from
   [`gemini-gem/knowledge/`](gemini-gem/knowledge) → save.
3. Use the prompts in [`gemini-gem/USER-PROMPTS.md`](gemini-gem/USER-PROMPTS.md).

## How it works

The Gem plans a shot list first, then generates one image per turn so the image tool stays
reliable. Each image keeps to one core idea, a pure-white background, sparse red/orange/blue
annotations, and Xiaohei driving the action — checked against the rules in
[`gemini-gem/knowledge/qa-checklist.md`](gemini-gem/knowledge/qa-checklist.md).

## Style reference (original, by Ian)

The images in [`examples/images/`](examples/images) are Ian's originals, included for style
calibration only. Don't copy their compositions — the Gem is instructed to invent a fresh
metaphor for each new article.

## License

MIT — © Ian. See [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md). This adaptation preserves
the original license and attribution.
