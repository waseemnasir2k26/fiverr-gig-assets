# fiverr-gig-assets

Making gig images, explainer videos and summary sheets for ten Fiverr services by hand is slow. This repo generates all three from one data file.

- `gig-images-generator.html`: open in a browser, get three canvas-rendered images per gig (thumbnail, 3-tier packages card, how-it-works card), downloadable as PNG.
- `n8n-video/`: a [Remotion](https://www.remotion.dev/) project that renders a 7-scene explainer video per gig (Hook, Solution, How it works, What I build, Results, Pricing, CTA) at 1920x1080.
- One-page PDF sheets per gig come from the catalog HTML.
- All copy, prices and accent colours live in `n8n-video/src/gigData.ts` (the `GIGS` array), so editing it changes the video compositions.

The ten bundled gigs are SkynetLabs services (n8n automation, AI voice agent, AI SaaS, GoHighLevel, AI employee, full AI business setup, custom chatbot, AI SDR, AEO content engine, AI MVP sprint). Swap in your own.

## Quickstart

Images: open `gig-images-generator.html` and click **Download PNG** on any image.

Videos (Node 18+):

```bash
cd n8n-video
npm install
mkdir -p public && node generate-bgm.js    # writes public/bgm.wav, a generated ambient pad
npx remotion studio                         # preview
npx remotion render src/index.ts Gig1 out/gig-1-video.mp4
bash render-all.sh                          # all 10 videos
```

Rendering 10 videos is CPU heavy. Render one gig at a time, or run `render-all.sh` when you do not need the machine.

Example frames are in `n8n-video/out/` (`example-gig1-preview.png`, `example-gig5-preview.png`, `example-gig8-preview.png`).

## For you if

You sell on Fiverr and want to see how one data file can drive images and videos, or you want a starting point for your own gig visuals.

## Status and limits

- Built for SkynetLabs gigs; expect to edit `gigData.ts`, and some layout code, for yours.
- Videos use Remotion 4.0.261. Check [Remotion's licence terms](https://www.remotion.dev/docs/license) for commercial use.
- Not affiliated with Fiverr.

## Built by SkynetLabs

Need this wired into your business? SkynetLabs builds voice agents, n8n back offices and sites that convert → https://skynetjoe.com
