# Risk Review – Patient View — design reference

This is a design mockup created in a visual design tool, exported as a
standalone page. Treat it as a REFERENCE MOCKUP, not production code:
the markup and inline styles carry the design's precise values — colors,
font sizes, spacing, radii, shadows, layout — which an implementation
should replicate faithfully in its own components and styling system
rather than copy wholesale.

## Contents

- `index.html` — the artboard (a Design Component: an `<x-dc>`
  template + a small logic class). The values to replicate live in its
  inline `style="…"` attributes and the `<helmet><style>` block.
- `standalone.html` — a self-contained copy of the same design with the
  runtime inlined; it opens directly without a server.
- `support.js`, `vendor/react*.js` — the runtime that renders
  `index.html` in a browser; not part of the design.

## Viewing

Open `standalone.html` directly, or serve the folder
(e.g. `python -m http.server`) and open `index.html`;
some browsers block the scripts over file://.
