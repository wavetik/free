# Wavetik Free

Free demo websites, guides and small tools for Indian business owners, built and tested by [Wavetik](https://www.instagram.com/official.wavetik/).

Live site: **https://wavetik.github.io/free/**

| What | Live | Files |
|---|---|---|
| Mithai shop demo website (fictional brand "Gur & Ghee") | [mithai.html](https://wavetik.github.io/free/mithai.html) · [before version](https://wavetik.github.io/free/mithai-before.html) | `mithai.html`, `mithai-before.html` |
| AI follow-up message: prompt + real AI output | [ai-followup.html](https://wavetik.github.io/free/ai-followup.html) | `ai-followup.html` |
| Business Prompts Pack (free 3-page PDF, 4 prompts with real outputs) | [PDF](https://wavetik.github.io/free/prompts-pack.pdf) · [online](https://wavetik.github.io/free/prompts-pack.html) | `prompts-pack.html`, `prompts-pack.pdf` |
| Order System Checklist (distributors: voice note to written orders, what an order app needs) | [order-checklist.html](https://wavetik.github.io/free/order-checklist.html) | `order-checklist.html` |
| Coaching institute system demo (fictional "Vidya Classes": admission, fees reminder, attendance alert, result, notice) | [coaching.html](https://wavetik.github.io/free/coaching.html) | `coaching.html` |
| Coaching System Checklist (6 no-software steps + what a coaching system needs) | [coaching-checklist.html](https://wavetik.github.io/free/coaching-checklist.html) | `coaching-checklist.html` |
| Website Brief (free 2-page PDF) | [PDF](https://wavetik.github.io/free/website-brief.pdf) · [online](https://wavetik.github.io/free/website-brief.html) | `website-brief.html`, `website-brief.pdf` |

## Mithai demo: how it works

Plain HTML, CSS and JavaScript, no framework and no build step.

- **Smooth scroll on desktop:** wheel input is eased towards a target with a small lerp loop. Touch devices keep native scrolling.
- **Scroll-driven effects:** the jalebi is one SVG path drawn with `stroke-dashoffset` while its section is pinned with `position: sticky`; menu cards stack with `position: sticky` and scale down as the next card covers them; festive boxes slide sideways while their section is pinned.
- **Sweets drawn in CSS:** laddoos are layered `radial-gradient`s (the dotted boondi texture is a tiled gradient), kaju katli is a rotated square with a moving silver gradient, ghewar uses a `repeating-conic-gradient`.
- **Respects `prefers-reduced-motion`.**
- `window.__frame(t, y)` renders one exact frame (fixed time and scroll position). We use it to record the reel frame by frame.

The brand, prices and copy are fictional examples. The WhatsApp button in the demo goes nowhere on purpose.

## Coaching demo: how it works

One plain HTML file. Each feature (admission, fees, attendance, result, notice) is drawn from its own clock, so it plays when it scrolls into view and replays when you tap its button. Messages are previews only: the demo sends no WhatsApp message and takes no payment. `window.__frame(t, y)` draws one exact frame for reel recording.

## AI pages

The outputs shown were produced by an AI model (Claude) from the exact prompt on the page and are shown unedited. Businesses and people in the examples are fictional. `window.__frame(t, y)` renders the typing animation at an exact time for frame-by-frame reel recording.

## Licence

- Code: MIT (see `LICENSE`). Use it in your own projects.
- Fonts (`fraunces.woff2`, `inter.woff2`): Fraunces and Inter, SIL Open Font License 1.1 (`OFL-Fraunces.txt`, `OFL-Inter.txt`).
- The Website Brief PDF may be printed, copied and shared freely.
