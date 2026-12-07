# sysroll

A daily "roll a topic" page for system design and architecture. The sibling of [sweroll](https://sweroll.asrvd.dev/).

Press **Roll** (or Space) and a split-flap slot settles on one concept, with where to start reading and a question to answer by the end of the day. Mark it **learned** or **already known** and it leaves the pool.

- 376 topics across 15 categories: distributed systems, databases and storage, caching and CDNs, messaging and streaming, API and service design, networking and the edge, frontend architecture, infrastructure and platform, reliability and observability, performance and capacity, scalability patterns, security architecture, data platforms, "Design X" classics, and real systems and papers.
- One self-contained `index.html`: no build step, no framework, no backend. Only Google Fonts (Instrument Serif, Instrument Sans and Silkscreen) loads from the network.
- Progress lives in `localStorage` under `sysroll-v1`, so it never collides with sweroll.
- Dithered look: a low-resolution 8x8 Bayer field fills the page and thins out radially toward the centre. It drifts slowly (about 15 fps, paused in background tabs, static under reduced motion) and on desktop a soft lamp trails the pointer (eased, rendered at up to 60 fps while moving). The topic fades in and out of its window through a dithered mask; buttons are pixel-stepped, with a checkerboard drop shadow under Roll; small labels use Silkscreen.
- Theme switch (Auto, Light, Dark) in the top-right corner, saved in `localStorage` under `sysroll-theme`; dither and accent update immediately.

## Run

Open `index.html` in a browser, or serve the folder with any static host.

## Add topics

Edit the `RAW` map in `index.html` (category to a `|`-separated list) and give any new category a `START` entry: `[where to start, question to answer]`. Duplicate titles are dropped automatically.
