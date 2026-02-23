# enhance-slides-plugin

A Claude Code plugin that transforms static HTML lecture slides into interactive learning experiences.

## What It Does

The `/enhance-slides` skill takes a plain HTML slide deck and adds:

- **Canvas visualizations** — trees, graphs, arrays, bar charts drawn with Canvas API
- **Step-through animations** — Step/Auto Play/Reset controls synced with code highlighting
- **Interactive playgrounds** — students input values and watch data structures respond
- **Inline challenges** — predict outcomes, fix bugs, choose the right approach
- **Final quiz section** — multi-question quiz, trace exercises, predict-output problems
- **Standalone exercise apps** — self-paced quiz apps with timer, scoring, and submission

## Install

```bash
# Add the marketplace
/plugin marketplace add weihaoqu/enhance-slides-plugin

# Install the plugin
/plugin install enhance-slides
```

## Usage

```bash
# Enhance a slide deck (analyzes and proposes a 3-part plan)
/enhance-slides path/to/my-slides.html

# Build a specific part
/enhance-slides path/to/my-slides.html part 2

# Generate an exercise app
/enhance-slides path/to/my-slides.html exercise
```

## How It Works

1. **Analyze** — reads your source HTML deck, catalogs every slide
2. **Plan** — proposes a 3-part build with enhancement types for each slide
3. **Build** — implements one part at a time, waiting for your approval between parts

### Enhancement Decision Table

| Content Type | Enhancement |
|---|---|
| Algorithm walkthrough | Step-through with Canvas + code sync |
| Data structure operations | Interactive playground |
| Code example | Code block with line highlighting |
| Comparison | Side-by-side Canvas with toggle |
| After teaching sections | Inline challenge (predict/fix/decide) |
| Pure definition | Static with formatted callouts |

### What Gets Generated

Each enhanced deck is a **single self-contained HTML file** — no build tools, no dependencies, no server needed. Students just open the file in a browser.

- Dark theme (`#0f172a` background)
- ~24 slides with navigation (arrow keys + buttons)
- Progress bar at top
- All JavaScript encapsulated in IIFEs
- Canvas redraws automatically when navigating between slides

## Built With This Plugin

15 CS205 Data Structures enhanced decks covering:
Linked Lists, Algorithm Analysis, Recursion, Stacks, Queues, ArrayLists, Priority Queues, Heaps, Maps, Hash Tables, Trees, Graphs, BFS, DFS, Shortest Path

## License

MIT
