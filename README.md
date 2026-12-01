# text-compare

A single-file, in-browser text diff for prose. Paste a "before" and an "after"
and see what changed word by word, plus any invisible characters hiding in the text.

No build, no dependencies. Open `index.html` in a browser.

This is a vibe-coded tool: built with AI help for my own use, shared as-is.

## Features

- **Word-level diff** of the whole text (Myers diff with linear-space bisection,
  as in Google's diff-match-patch), so split or moved paragraphs still line up.
- **Semantic cleanup**: small unchanged words between edits are folded into one
  changed phrase instead of scattering highlights everywhere.
- **Invisible characters made loud**: non-breaking spaces, zero-width spaces/joiners,
  bidi controls, BOMs, variation selectors, tag characters and more are labelled
  inline, with clickable chips that jump to each occurrence.
- **Optional whitespace markers** for spaces, tabs and line breaks.
- **"Use after as before"** for comparing successive revisions.
- Text is saved in `localStorage`, so it survives a reload.

Word highlights use the [CSS Custom Highlight API](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Custom_Highlight_API),
so you'll need a recent browser.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The tool. |
| `explainer.html` | A guided tour of how `index.html` works: the layered editor, tokenizing, Myers diff, bisection, cleanup and rendering. Line numbers refer to `index.html` as committed here. |

## License

MIT, see [LICENSE](LICENSE).
