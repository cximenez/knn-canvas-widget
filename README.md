# K-Nearest Neighbors Explorer

A compact KNN classification demo for Canvas. Select a test point and change K to see which nearby training points vote and whether Apples or Oranges win the vote. Odd K values avoid ties between the two classes. The simulated fruit features are Size (smaller to larger) and Roundness (less round to more round), both on a relative 0–1 scale. Neighbors are ranked by Euclidean distance in those feature values, so the same point receives the same prediction at any iframe width.

Inspired by [Interactive ML's KNN demo](https://www.interactive-ml.com/knn.html). The implementation and layout are original.

Open `index.html` directly for a local preview. It needs no dependencies or build step.

After fine-tuning, configure GitHub Pages to publish from `main` and the repository root. GitHub Pages availability for private repositories depends on the account's plan. A student-facing Canvas embed needs a URL students can access.

Paste this in the Canvas HTML editor after the site is published. The widget detects iframes and hides the instruction line automatically.

```html
<iframe
  src="https://cximenez.github.io/knn-canvas-widget/"
  title="Interactive K-Nearest Neighbors Explorer"
  width="100%"
  height="460"
  style="border: 0;">
</iframe>
```
