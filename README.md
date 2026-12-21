# WordPress Performance Budget Calculator

A small, dependency-free calculator that turns PageSpeed Insights diagnostics into a practical fix budget for WordPress sites (Elementor + LiteSpeed Cache in particular).

Enter your total page weight, mobile LCP, unused JavaScript/CSS and image savings from a PageSpeed report, and it estimates:

- how much "easy win" weight you can cut, and what percentage of the page that is
- your page weight after those cuts
- roughly how much LCP-path loading must shrink to hit a 2.5s target, and why weight alone is not enough

## Why I built it

While diagnosing a site I maintain (https://meyerschimneysweep.com/), PageSpeed Insights showed mobile Performance 63 with LCP 12.3s, while desktop scored 91 with LCP 1.4s. The FCP-to-LCP gap pointed at the hero element and resource loading, not layout shift: render-blocking combined CSS, reCAPTCHA loading multiple times, ~696 KiB of unused JavaScript, oversized images and animated GIFs.

The numbers pre-filled in the calculator are from that report, so you can see a real example before entering your own. Fixes are being tested one change at a time on staging.

## Run it

Open `index.html` in any browser. No build step, no dependencies.

## Fix order the calculator assumes

1. LCP hero image: compress to display size, preload, exclude from lazy-load, verify the exclusion survives cache regeneration / critical CSS rebuilds.
2. Critical CSS generation + async CSS, with Elementor exclusions tested on staging.
3. Delay reCAPTCHA and third-party widgets until form interaction; audit duplicate script loads.
4. Convert animated GIFs to video/WebP, size images to their display size, add width/height.
5. `font-display: swap`, preload key fonts, fix cache lifetimes, trim unused CSS per template.
6. Retest after each single change.
