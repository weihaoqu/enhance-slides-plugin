# How to Install the `enhance-slides` Plugin for Claude Code

## Prerequisites

1. **Claude Code** installed ([claude.ai/code](https://claude.ai/code))
2. That's it — no other dependencies needed

## Step 1: Add the Marketplace

Open Claude Code in any project and run:

```
/plugin marketplace add weihaoqu/enhance-slides-plugin
```

This tells Claude Code where to find the plugin.

## Step 2: Install the Plugin

```
/plugin install enhance-slides
```

You'll see a confirmation that it's installed. Done!

## Step 3: Use It

Give it any lecture slides — PPTX, PDF, or HTML:

```
/enhance-slides my-lecture.pptx
/enhance-slides chapter5.pdf
/enhance-slides trees-explained.html
```

Claude will:
1. Read and extract the content from your file
2. Propose a plan (slide-by-slide with enhancement types)
3. Wait for your approval
4. Build Part 1 → you review → approve
5. Build Part 2 → you review → approve
6. Build Part 3 → you review → done

The output is a **single self-contained HTML file** — just open it in any browser.

## What You Get

- Canvas visualizations (trees, graphs, arrays, charts)
- Step/Auto Play/Reset animations synced with code highlighting
- Interactive playgrounds (type a value, watch the data structure respond)
- Inline challenges (predict, fix-the-bug, pick-the-right-approach)
- Final quiz section (multiple choice, trace exercises, predict output)
- Dark theme, keyboard navigation, progress bar

## Other Commands

```
/enhance-slides my-slides.html part 2      # resume building part 2
/enhance-slides my-slides.html exercise     # generate a standalone quiz app
```

## Updating

The plugin auto-updates when the marketplace is refreshed. To manually update:

```
/plugin marketplace update
```
