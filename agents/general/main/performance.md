# Performance

Speed, size and use of resources, on the web, in mobile apps and on the server. Databases: `data/general-rules` and the topic of the storage. Costs of resources: `deployment/cloud`.

## General rules

### Goals

- Goals stand in the project file **before** building, as numbers with a device, a network and an amount of data: "The list with 10,000 entries appears within 1 second on the reference device".
- Goals are stated for **slow cases**, not for the average: the value that 75 % (web) or 95 % (server) of the requests reach.
- **Reference device:** a cheap phone of the target countries, several years old, with a slow mobile network. The fast computer of a developer proves nothing.
- Where no goal is agreed, the values in this file are starting values.

What people feel:

| Time until something visible happens | Effect | What the interface does |
|---|---|---|
| Up to 0.1 s | At once | Nothing |
| Up to 1 s | Noticeable | At most a small sign at the place of the action |
| 1 to 10 s | Waiting | Progress, the rest stays usable |
| Longer | People leave | Continue in the background, inform when finished |

### Order of work

1. **Measure** on the reference device with the optimized build. Without a measurement there is no optimization.
2. **Find the narrowest place** with a profiler. It is rarely where one expects it.
3. **Change one thing,** measure again, and record both values. If the gain is small, undo the change: it only makes the code harder to read.
4. **Protect the result** by a limit that is checked automatically (*Checks*).

Means, in this order: avoid the work; better query or index; load only what is needed; work at the same time instead of one after another; cache with a rule for expiry; work in the background; more resources.

### Always

- **NEVER** load an unlimited amount of data into memory or into a list: pages, portions, streams.
- No query or call per row (`main/api`, *Calling*).
- A cache has an owner, an expiry, a limit of size and a rule for what happens when data changes. A cache without these is an error waiting to happen.
- No optimization that weakens security, correctness or accessibility.
- An unusual solution for speed is explained with its measurement (`workflow/strange-solutions`).

## Web

### Goals for the web

Core Web Vitals (state: December 2026), each reached by **75 % of real visits**, separately for phone and computer:

| Value | Meaning | Good |
|---|---|---|
| **LCP** | Largest content is visible | Within 2.5 s |
| **INP** | Reaction to every tap, click and key | Within 200 ms |
| **CLS** | Unexpected shifting of the layout | At most 0.1 |

Helpful in addition: first answer of the server (TTFB) within 0.8 s, first content (FCP) within 1.8 s.

**Starting values for the size** of the first page, compressed: scripts up to 200 KB, styles up to 50 KB, fonts up to 100 KB, everything together up to 1 MB. A page of text needs far less.

### Loading

- **HTML with the content comes from the server or is prepared in advance.** A blank page that is filled by scripts is slow and hard to find (`features/seo`). Exception: applications behind a login.
- **The largest image or text of the first screen** stands in the HTML, not in a script or style. Such an image gets `fetchpriority="high"` and is **never** loaded with `loading="lazy"`.
- **Images:** right size for each width (`srcset`, `sizes`), formats AVIF or WebP (`business/legal`, *Media formats*), `width` and `height` always stated, `loading="lazy"` below the first screen. Often this is the largest gain.
- **Video:** a still picture first, loading only after a tap; no automatic start with sound.
- **Fonts:** at most two families, only the needed characters, WOFF2, from the own server, `font-display: swap` or `optional`, with a similar replacement font so that nothing moves.
- **Scripts:** `type="module"` or `defer`, divided by page, unused parts removed. Every library has its price: state its compressed size before adding it.
- **Foreign scripts** (statistics, chat, advertising, maps) are the most frequent cause of slow pages: only with a reason and consent, loaded late, and replaced by a picture until somebody uses them.
- `preload` only for a few files that are found late; `preconnect` for at most a few foreign servers.
- **Transfer:** HTTP/2 or HTTP/3, Brotli or Zstandard for text, distribution network, long cache for files with a fingerprint (`environment/infrastructure`, *Encryption, domains and delivery*).
- The way back in the browser stays instant (*back/forward cache*): no `unload` events; `no-store` only for confidential pages.

### Reacting

- Work on the main thread is divided into pieces below 50 ms. Longer calculations run in a worker.
- **First show the reaction, then work:** the button changes at once, storing and statistics follow.
- Long lists show only the visible part (`content-visibility` or virtual lists), but remain usable with screen reader and search (`main/accessibility`).
- Reading and changing the layout are separate (`coding/javascript`). Movements use only `transform` and `opacity`.
- No scroll or input events without a limit of frequency.
- In frameworks: state as close as possible to the place of use, so that one key does not draw the whole page again.

### Stable layout

- Space is reserved for images, advertising, embedded content and messages. Nothing is inserted above what somebody is reading, except as an answer to their action.

## Mobile apps

### Goals for apps

| Value | Android | iOS |
|---|---|---|
| **Cold start until the first content** | Goal below 2 s. Google counts 5 s as excessive, a warm start from 2 s, a hot start from 1.5 s | Goal: first picture after about 0.4 s, content below 2 s |
| **Fluent display** | Every picture within 16 ms at 60 Hz, 8 ms at 120 Hz | The same |
| **Hanging** | No work on the main thread that could reach 5 s (ANR) | No hang above 250 ms |
| **Crashes and hangs in Google Play** | Below 1.09 % of daily users with a crash, 0.47 % with an ANR, and 8 % for a single model. Own goal: at most half of this | Own goal: the same |
| **Battery** | *Partial wake locks* that count as excessive: below 5 % | No unnecessary work in the background |

Exceeding the limits of Google (state: December 2026, [Android vitals](https://developer.android.com/topic/performance/vitals)) can make the app less visible in the store. **From 15 February 2027** this also applies to limits for memory, for images in memory, and for optimized code (at least 25 % each for optimization, obfuscation and shrinking in large apps). Check the present values before every release.

### Rules for all apps

- **Start:** only what the first screen needs. Libraries for statistics, advertising and the like start later. The first screen shows stored data and then renews it.
- **Main thread only for display.** Network, files, databases, reading JSON and images run elsewhere.
- **Lists** reuse their elements, have stable keys, and load images in the size of the display.
- **Images** are the largest use of memory: decode them smaller, use an established library with a cache, and release them when the system reports lack of memory.
- **Network:** combine requests, transfer only changes, compress, cache, work without a connection. Large downloads only on request or by Wi-Fi.
- **Battery:** no permanent asking; push messages instead. Work in the background through the scheduler of the platform, bundled, if possible while charging. Location only as exact and as long as necessary.
- **Size:** remove unused resources and architectures, load rarely used parts later. State a limit for the download in the project file (starting value: 50 MB without content).
- Measure always the release version on real devices: development versions are many times slower.

### Android

- R8 in full mode with shrinking of resources, App Bundle, **Baseline Profiles** for start and most important ways, measured with Macrobenchmark.
- Compose: stable types, `key` in lists, `derivedStateOf` for frequently changing values, reading state as late as possible (`coding/frameworks/android`).
- `StrictMode` in development reports files and network on the main thread; LeakCanary finds memory that is not released.
- WorkManager instead of own services. Native libraries support memory pages of 16 KB; Google Play demands this for new versions.

### iOS

- Few dynamic libraries, no work in `init` and `application(_:didFinishLaunching…)` that can wait.
- Instruments (*Time Profiler*, *Hangs*, *Allocations*) before every larger release; MetricKit and the Organizer in Xcode show values of real users.
- SwiftUI: small views with stable identity, no calculation in `body`, `LazyVStack` for long lists.

### Frameworks for several platforms

- React Native: Hermes and the new architecture, lists with reuse, movements outside the JavaScript thread (`coding/frameworks/react-native`).
- Flutter: `const` widgets, `ListView.builder`, heavy work in an isolate, measuring in *profile mode*.

## Server

- **Starting values:** 95 % of ordinary requests within 300 ms, 99 % within 1 s, measured at the server and without the network of the user.
- State time **and** number of requests at which it applies. Reserve: twice the expected peak.
- Most time is lost in databases and foreign services: log slow queries, look at the plan of execution, set indexes by real queries (`data/sql`).
- Connections are reused and limited. Limits everywhere, so that overload leads to refusal and not to standstill (`main/architecture`, *Failure*).
- Load is tested before it comes (`qa/qa`, *Load and failure*).

## Checks

- **Limits as a check:** size of scripts and app, important values of Lighthouse or Macrobenchmark, time of the most important queries. Going beyond a limit fails like a test (`dev/automatic-checks`).
- Measurements in tests vary: median of at least 5 runs, on the same device, with a tolerance.
- **Values of real users decide,** laboratory values explain. Collect them sparingly and without personal data (`security/privacy`, `deployment/monitoring`).
- After every release, compare with the previous version. A deterioration of more than 10 % is a defect.
