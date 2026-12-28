# Data visualization

Charts, maps, graphs and large graphics in the browser. General rules for interfaces: `main/ui`.

## Choice

Use the simplest technology that shows the real amount of data smoothly on the weakest supported device. Measure it; the numbers are only a guide.

| Technology | Suitable for | Consider |
|---|---|---|
| HTML and CSS, table | Few values | Accessible without extra work |
| SVG | Up to about 1,000 elements | Every element can be operated and described |
| Canvas 2D | Up to about 100,000 simple elements | One picture without content for screen readers |
| WebGL 2 | Very many points, maps, 3D | Loss of the context must be handled |
| WebGPU | Calculations on the graphics card | Only in secure contexts and not in every browser: check `navigator.gpu`, offer a fallback |
| WebAssembly | Long calculations, existing libraries in C++ or Rust | Only after measuring that JavaScript is too slow |

- Ready libraries first (`coding/generated-code`), with permitted licences. **Check:** Highcharts needs a paid licence for commercial products; Mapbox GL JS from version 2 has its own terms with billing by use (MapLibre GL JS is a free alternative); map data has its own licence (OpenStreetMap must be named).
- General charts: Apache ECharts, Chart.js, Observable Plot, Vega-Lite, D3 for own forms. Large data: deck.gl. Networks: Cytoscape.js, Sigma.js. Globe: CesiumJS.

## Correct and understandable

- The form fits the question. Bars start at zero. Axes, units, period, source and missing values are shown. No 3D effect without a third dimension of the data.
- If data is reduced or grouped for display, say so. Extreme values do not disappear.
- Numbers and dates follow `main/i18n-l10n`.

## Accessible

- Every graphic has a short name and a longer description with its message ([W3C, complex images](https://www.w3.org/WAI/tutorials/images/complex/)), and its data is available as a table.
- No information by colour alone; contrast of at least 3:1 for lines and areas; operable by keyboard; animations respect `prefers-reduced-motion`.

## Fast

- Reduce the data on the server to what can be seen. Limit points, size and running time.
- Calculations longer than about 50 ms run in a worker; draw with `requestAnimationFrame`, only when something has changed and is visible. `OffscreenCanvas` where supported.
- Canvas: fixed parts on a layer of their own, sharp on screens with high density. WebGL: few draw calls, release what is no longer used, no queries that wait for the graphics card.
- Clean up when leaving the page.

## Secure

- Foreign data goes into labels and tooltips only as text. Chart configurations from users are untrusted: some contain functions or HTML.
- WebAssembly: only known modules of fixed version from the own server. The content security policy permits `'wasm-unsafe-eval'`, not `'unsafe-eval'`.
- `SharedArrayBuffer` needs cross-origin isolation (`Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`). Check embedded foreign content before.
- Limit number of workers, memory and time, so that a large file cannot block the device. Confidential data is not left in caches of the browser.
