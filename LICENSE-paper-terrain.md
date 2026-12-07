# Paper Terrain attribution (code MIT; maps and elevation USGS public domain)

The style `plaster-map-terrain-flight` (batch b68, 2026-12-07) is based on https://github.com/alexanderchen/paper-terrain by Alexander Chen (main f9313f0; made with Gemini). Its sample was rendered by us with the repository's own export pipeline (`?edit=1` Export mode → 16:9, 1080p → Render MP4, the same in-browser WebCodecs path that `skills/paper-terrain/scripts/batch_export.mjs` drives; we drove it with Playwright and the system google-chrome because the upstream script hard-codes a macOS Chrome path) from the repository's bundled Portland, OR place data; 0–32 s of the 65.5 s render, scaled to 1280×720 with a 1 s fade-out, generated audio kept. One change: the bundled Google Sans / Google Sans Mono font files carry no licence notice in the repository, so for our render they were replaced with Inter and IBM Plex Mono Medium (SIL Open Font License); captions and the timeline rail therefore use different glyphs from upstream. Map and elevation data: U.S. Geological Survey (Historical Topographic Map Collection, US Topo, 3DEP), public domain (17 U.S.C. § 105) — credit: U.S. Geological Survey. Style descriptions rewritten by us.

---
MIT License

Copyright (c) 2026 Alexander Chen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
