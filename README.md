# Verifiable Domain Agents — Academic Portfolio & Software Showcase

Static, zero-dependency interactive showcase site + print-ready A4 PDFs (PhD Academic CV & 3 tailored Research Briefs) for **Bairui Yan**.

## Folder Structure

- `index.html` — Interactive academic showcase page (3-Tier Architecture Explorer, DeepSeek Harness `dsh` comparison, Legal Workbench 4-tab UI gallery, ScholarOS 3-tab UI gallery + MCP ablation card, Cross-Domain Transfer Matrix, PDF downloads, and research integrity disclosures).
- `cv.html` — Brand-new, PhD-dedicated 2-page Academic CV HTML source.
- `assets/` — 7 privacy-audited, synthetic-case UI screenshots (4 Legal Workbench + 3 ScholarOS).
- `briefs/` — Print-ready A4 PDFs:
  - `Academic_CV_Bairui_Yan_PhD.pdf` (2 pp.)
  - `Research_Brief_TrackA_IS_DSR.pdf` (2 pp.)
  - `Research_Brief_TrackB_HCI_EUD.pdf` (2 pp.)
  - `Research_Brief_TrackC_SE_Architecture.pdf` (2 pp.)
- `rebuild_with_details.py` — One-command helper to inject your live deployed URL, Warwick email, and Durham dissertation title into `index.html`, `cv.html`, and all 4 PDFs with clickable hyperlinks.

## How to Get a Live HTTPS Link in 30 Seconds

1. **Fastest (Netlify Drop — no Git needed)**: Open `https://app.netlify.com/drop` and drag this entire `verifiable-agents-showcase/` folder onto the page to get an instant HTTPS URL (you can customize the subdomain name for free).
2. **Most Academic (GitHub Pages — recommended long-term)**: Create a public GitHub repo (e.g., `verifiable-agents`), upload all files in this folder, and enable **Settings → Pages → Deploy from main branch** → gives `https://<your-username>.github.io/verifiable-agents/`.
3. **Global Fast CDN (Cloudflare Pages)**: Upload this folder in Cloudflare Dashboard → Workers & Pages → Create → Upload assets.

## Bake Your Live URL & Personal Info Into All 4 PDFs

Once you have your live HTTPS URL, run:

```bash
python3 rebuild_with_details.py \
  --url "https://your-live-url" \
  --warwick-email "Bairui.Yan@warwick.ac.uk" \
  --dissertation "Your Exact Durham BSc Dissertation Title (Mark%)"
```

All 4 PDFs in `briefs/` will automatically re-render with live clickable links!
