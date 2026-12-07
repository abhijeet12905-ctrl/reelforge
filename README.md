# ReelForge

**Turn AI news into ready-to-shoot reels, carousels and captions, with every fact checked against the source.**

**▶ Try the free demo: [reelforge-abhijeet.vercel.app](https://reelforge-abhijeet.vercel.app)**

![ReelForge home dashboard](posters/1-home-dashboard.png)

## What it does

You paste a news story. ReelForge scores it, writes five hooks and a full script, turns it into a teleprompter, a shot list, an Instagram carousel and a caption kit, and plans it on a content calendar.

The part that matters is the **Fact-Check Gate**. Every factual line has to carry an exact quote from the source you pasted, and the check runs in code, not in a model:

- the quote has to appear word for word in the source
- every number in the line has to appear in its quote, with the same unit (so "40% faster" can't borrow the 40 from "$40 per million")
- every product or company name has to appear in its quote, whatever the capitalisation
- qualifiers like "up to", "over" and "says" can't be dropped
- if you reword a line, its old quote no longer counts until you confirm it still supports the new wording

Until every line passes, the script can't be marked ready and the carousel and caption can't be exported or copied.

| | |
|---|---|
| ![Hook deck](posters/2-hook-deck.png) | ![Fact-check sweep](posters/3-fact-check-sweep.png) |
| ![Teleprompter](posters/4-teleprompter.png) | ![Carousel set](posters/5-carousel-set.png) |

![Style DNA](posters/6-style-dna.png)

## The free demo

The demo runs on four real AI stories from 9–13 Nov 2026, with finished scripts, carousels and captions. Every screen works: edit any line and watch the gate re-check it, run the teleprompter, rearrange the calendar. A 60-second guided tour shows the whole loop.

The demo doesn't call any AI, doesn't upload anything and has no paste box. Your edits stay in your own browser.

## The full version

The full version (in private beta) adds:

- pasting your own news
- Claude on every step: story scores, scripts in your length and language, retention fixes and line rewrites
- carousels and caption kits for any story
- carousel export as 1080 × 1350 PNGs or a ZIP
- Style DNA, which learns your pace and hooks from 2–3 of your own transcripts
- importing a backup of your workspace

**[Join the waitlist](https://forms.gle/xmw9ZVRQg496ZXdj6).** Early-list members get 30% off their first 3 months.

## Built with

React 18, Tailwind CSS and esbuild, shipped as a single HTML file. Slides are drawn on canvas. The fact-check, retention scoring and shot planning run in plain JavaScript, with headless-browser tests for every screen at phone and desktop sizes.

This repository holds the built demo only. The source code is private.

## Licence

© 2026 Abhijeet Prasad. All rights reserved. See [LICENSE](LICENSE).
