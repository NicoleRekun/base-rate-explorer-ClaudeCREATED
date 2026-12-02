# base-rate-explorer-ClaudeCREATED

An interactive explainer showing how a "99% accurate" safety filter can still raise mostly false alarms when the thing it looks for is rare.

Each square in the chart is one prompt the filter flagged, out of 100,000. Teal squares are real catches; claret squares are false alarms. Drag the sliders to change:

- **How rare harmful prompts are** (1 in 2 up to 1 in 10,000)
- **Sensitivity**: the share of harmful prompts the filter catches
- **Specificity**: the share of safe prompts it correctly passes

The page also shows the full confusion table, the precision and accuracy sums, and what to report instead of accuracy.

## Run it

It's a single self-contained file. Open `index.html` in any browser, or turn on GitHub Pages (Settings → Pages → deploy from `main`, root folder) to get a shareable link.

---

Illustrative numbers, not from any real system. Made by Nicole Rekun, Statistics and Mathematics, University of Toronto.
