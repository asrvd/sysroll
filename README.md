# sysroll

A daily "roll a topic" page for system design and architecture. The sibling of [sweroll](https://sweroll.asrvd.dev/).

Press **Roll** (or Space) and a split-flap slot settles on one concept, with where to start reading and a question to answer by the end of the day. Mark it **learned** or **already known** and it leaves the pool.

- 376 topics across 15 categories: distributed systems, databases and storage, caching and CDNs, messaging and streaming, API and service design, networking and the edge, frontend architecture, infrastructure and platform, reliability and observability, performance and capacity, scalability patterns, security architecture, data platforms, "Design X" classics, and real systems and papers.
- One self-contained `index.html`: no build step, no framework, no backend. Only Google Fonts (Instrument Serif and Instrument Sans) loads from the network.
- Progress lives in `localStorage` under `sysroll-v1`, so it never collides with sweroll.
- Light and dark follow the system setting.

## Run

Open `index.html` in a browser, or serve the folder with any static host.

## Add topics

Edit the `RAW` map in `index.html` (category to a `|`-separated list) and give any new category a `START` entry: `[where to start, question to answer]`. Duplicate titles are dropped automatically.
