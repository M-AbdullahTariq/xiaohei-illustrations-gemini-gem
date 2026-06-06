# Prompts to use inside the Gem

Once the Gem is built, you talk to it normally. You no longer need the `$ian-xiaohei-illustrations`
prefix — the Gem already knows its job. Examples:

## Plan a shot list for an article / note
```text
Here is my note. Plan a shot list of about 5 illustrations — don't generate yet.

<paste your note text>
```

## Generate the images one at a time
```text
Generate image 1.
```
then
```text
next
```

## One image for a single idea
```text
Generate one 16:9 inline illustration for this idea:
"Trust isn't shouted out; it's laid down one piece of evidence at a time."
Xiaohei must carry the core action. At most 5 short annotations.
```

## Fix a bad result
```text
Xiaohei looks decorative here. Regenerate with the same idea but make Xiaohei the one
actually driving the structure. Keep it pure white, clean, few words.
```

## Remove an unwanted title
```text
Remove the title and underline in the top-left corner. Keep everything else exactly the same.
Add no new text.
```

## Split workflow (optional)
1. Use any assistant to read your source text and fill in the prompt from `prompt-template.md`.
2. Paste that filled-in prompt into this Gem.
3. Download the PNG and file it wherever you keep your images.

This splits the work: one tool designs the metaphor + prompt, the Gem renders it.
