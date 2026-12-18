# HashGate profitability calculator

Static, single-page calculator (no build step, no dependencies).

## Run locally
    npx serve .

## Deploy on Vercel
    npm i -g vercel
    vercel          # preview
    vercel --prod   # production

Or push this folder to GitHub and import it at vercel.com/new (Framework Preset: Other, no build command, output directory: `.`).

## Things to edit
Top of the `<script>` in `index.html`:
- `LOG_URL`: where "submit real-world logs" points (currently hashgate.org).
- `DEFAULTS` / `PRESETS`: starting values. `h` and `r` are placeholders until official HashGate parameters are published.
- `FALLBACK_PRICES`: used if the live CoinGecko price fetch fails.
