# 🪐 ADIN Solar System Explorer

Explore the eight planets with **real data in simple words** — in **English and Dari (دری)**. One HTML file, works fully offline, nothing you type ever leaves your device.

![ADIN Solar System Explorer](screenshot.png)

## What it does

- **Animated solar system** — all eight planets orbit the Sun at their true relative speeds (Mercury races, Neptune crawls). Pause it, speed it up to 50×, toggle the name labels, and tap any planet — on the canvas or on its button — to explore it.
- **Planet panel** — a simple-words fact plus real numbers: diameter, distance from the Sun (million km and AU), year length, day length (including Venus and Uranus spinning backwards), known moons, average temperature, gravity, and how long sunlight takes to arrive.
- **🧑‍🚀 You on this planet** — enter your age and weight and see your age, birthdays so far, and weight on the selected planet. At 27 you are about 112 on Mercury — and not yet 1 on Saturn.
- **True size comparison** — circles at real size ratios: Jupiter is ~11× wider than Earth, Mercury is a speck.
- **Distance chart** — real distances and sunlight travel times (8.3 minutes to Earth, about 4.1 hours to Neptune).
- **English ⇄ Dari** toggle with full right-to-left layout, including Dari planet names (عطارد، زهره، زمین، مریخ، مشتری، زحل، اورانوس، نپتون).

## Honest about scale

Real space does not fit on a screen. In the animation, planet sizes and orbit distances are squeezed (log scale) so everything is visible — the app says so on the page. Orbit **speeds** keep their true ratios, and the size/distance panels below the animation use the real numbers and ratios.

## The data

Standard planetary values (NASA planetary fact sheet, rounded): diameters, mean distances, orbital periods, rotation periods, average temperatures, and surface gravity relative to Earth. Moon counts are the known counts at build time (Saturn: 274, per the 2025 count). Sunlight travel time is computed from distance ÷ speed of light (299,792 km/s). Age on a planet = your Earth age × 365.25 ÷ the planet's orbital period in Earth days. Weight = your kg × the planet's relative gravity.

## How to use

Open `index.html` in any browser — phone or computer. No install, no internet, no account.
Useful links: `index.html?planet=saturn` opens on Saturn, `index.html?lang=fa` opens in Dari, `index.html?test=1` runs the built-in self-test in the page.

## Status & honest limits

- Working and tested: built-in self-test **21/21 passing** in headless Chrome (planet order and data sanity, sunlight times, age/weight math, backwards-spinning planets, Dari RTL, all panels rendering), zero console errors; English, Dari and mobile layouts screenshot-checked.
- Educational, not a planetarium: orbits are drawn as circles (real orbits are slightly elliptical and tilted), positions are illustrative — not where the planets actually are today.
- Average temperature is one rough number per planet; real temperatures vary hugely by place and time (Mercury especially).
- Dari text uses everyday Afghan Dari; numbers stay in Western digits for clarity.

## Built by

**ADIN** — [adin-company.netlify.app](https://adin-company.netlify.app)
