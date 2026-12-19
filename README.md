# Prompt Technique Visual Guide

A visual guide to three core prompt engineering techniques — the CO-STAR
framework, shot-based prompting, and negative prompting — illustrated with
diagrams generated in Napkin AI.

🔗 Live page: *(add your GitHub Pages link here after deploying)*

## Why this project

Some ideas are easier to understand as a diagram than as a paragraph. This
project takes three prompt engineering techniques from the training
material and turns each into a clear visual, then combines them into one
page anyone can skim in under two minutes.

## How it was built

1. Wrote short, factual descriptions of each technique (see
   `napkin_source_text.md`).
2. Pasted each into [Napkin AI](https://www.napkin.ai/) (free tier) and
   generated a diagram.
3. Built a single static HTML page combining the three diagrams with brief
   context for each.
4. Deployed for free on GitHub Pages.

## Project structure

```
visual_guide/
├── index.html              # the page itself
├── images/
│   ├── costar_overview.png
│   ├── shot_based_prompting.png
│   └── negative_prompting.png
├── napkin_source_text.md   # source text used to generate each diagram
└── README.md
```

## Deploy for free (GitHub Pages)

1. Create a public GitHub repo and upload `index.html`, the `images/`
   folder, and this README, keeping the same structure.
2. Go to the repo's **Settings** → **Pages**.
3. Under "Build and deployment", set **Source** to "Deploy from a branch",
   branch `main`, folder `/ (root)`. Save.
4. GitHub gives you a live URL within a minute or two, typically
   `https://yourusername.github.io/repo-name/`.

## Credits

Diagrams generated with Napkin AI. Content adapted from the "AI Foundations
& Prompt Engineering Mastery" training material by Disha Kharbanda (Be10x).
