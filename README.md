# Chains Syncing Visualizer — Dark Neon Demo

This is a ready-to-deploy static demo that visualizes chains syncing in a playful, neon style.
It is meant to be deployed to Vercel using the Upload project feature or any static hosting provider.

Features
- Animated packet movement along routes (Sei -> BSC -> Osmosis -> Ethereum -> Union)
- Neon dark theme with glowing packets
- Chains synced counter and active packet counter
- Placeholder SVG 'logos' included inline; instructions below to swap with real ones

How to deploy on Vercel (no code)
1. Download this repository as a ZIP
2. Go to https://vercel.com/new
3. Choose "Import Project" then "Upload"
4. Upload the ZIP and click Deploy
5. After a minute, your site will be live with a Vercel URL

Replacing placeholder logos
The placeholders are inline SVGs inside index.html. To use real PNG/SVG logos:
1. Create an `assets` folder and upload your logo files named:
   - `sei.png`
   - `bsc.png`
   - `osmosis.png`
   - `ethereum.png`
   - `union.png`
2. Replace the `<svg>` blocks in the corresponding `.logo-wrap` divs with:
   `<img src="/assets/sei.png" alt="Sei" style="max-width:78px;max-height:78px;border-radius:8px">`
3. Re-deploy on Vercel.

Notes
- This is a playful demo meant for visual impact and social sharing.
- It is static and does not connect to any blockchain network.
- You can tweak routes, speeds, colors in index.html to match your taste.

zkgm 🦈
