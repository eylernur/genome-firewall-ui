# Genome Firewall UI

Svelte + Vite frontend for the Genome Firewall decision report.

Sibling of the Python backend: [`eylernur/genome-firewall`](https://github.com/eylernur/genome-firewall).

**Design:** Amigo Design System v1.0 (Clinical AI) — Newsreader + Instrument Sans + IBM Plex Mono; paper `#FAF7F1`, terracotta `#BC4B26`, deep sea `#16333A`, ink `#1C1B18`.

## Run with the real backend

```bash
# 1) backend (trained models + AMRFinder required)
cd ../genome-firewall
conda activate genome-firewall
make api
# → http://127.0.0.1:8000  (GET /health, POST /predict)

# 2) this UI
cd ../genome-firewall-ui
cp .env.example .env.local
npm install
npm run dev
# → http://127.0.0.1:5173
```

Upload a FASTA (`.fna` / `.fasta`). The UI `POST`s multipart field `file` to `{VITE_API_URL}/predict` and renders the JSON report (per-drug work / fail / no-call, confidence, evidence).

Without `.env.local`, the UI runs in **demo mode** with a mock report so the interface can be developed offline.

## API contract

| Endpoint | Purpose |
|----------|---------|
| `GET /health` | scope + banners |
| `GET /metrics` | held-out metrics markdown |
| `POST /predict` | `multipart/form-data` with `file` → predict report JSON |

Response shape matches `predict_report()` in the backend (`species`, `results[]`, `lab_banner`, `defensive_note`, …).

## Architecture (hackathon)

| Piece | Repo | Runs where | Why |
|-------|------|------------|-----|
| **UI** | this repo | **Vercel** (static) | Fast, pretty, free HTTPS |
| **API** | `genome-firewall` | **EC2 / laptop + ngrok** | Needs AMRFinder + conda + models; each predict is ~1–2 min |

The browser talks **directly** to the API (`VITE_API_URL`). Vercel only serves HTML/JS — it does **not** run Python or AMRFinder.

```
User browser
   ├─ loads UI from *.vercel.app
   └─ POST FASTA → VITE_API_URL/predict  →  FastAPI (GPU/CPU box)
```

**HTTPS note:** a Vercel site is HTTPS. The API must also be HTTPS (ngrok / Cloudflare Tunnel / nginx+certbot). Plain `http://` API URLs are blocked by the browser (mixed content).

## Deploy UI to Vercel

```bash
npm i -g vercel   # once
vercel link
vercel env add VITE_API_URL production   # e.g. https://xxxx.ngrok-free.app
vercel --prod
```

Or in the Vercel dashboard: Project → Settings → Environment Variables → `VITE_API_URL` = your public API base (no trailing slash) → Redeploy.

### Public API for the demo (pick one)

**A) ngrok (fastest for the hackathon)** — API on your Mac:

```bash
# terminal 1
cd ../genome-firewall && conda activate genome-firewall && make api-public

# terminal 2
ngrok http 8000
# copy the https://….ngrok-free.app URL → set as VITE_API_URL on Vercel → redeploy
```

**B) EC2** — clone `genome-firewall`, install conda env + `amrfinder --update`, open security group port 8000 (or 443 via nginx), run `make api-public`, put HTTPS in front, set `VITE_API_URL`.

Without `VITE_API_URL`, the deployed site still loads and uses the **mock** report (UI-only demo).

## Scripts

| Command | Purpose |
|---------|---------|
| `npm run dev` | Vite dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview build |
| `npm run check` | `svelte-check` + `tsc` |

## Scope (mirrors backend config)

- Species: *Klebsiella pneumoniae*
- Antibiotics: ciprofloxacin, gentamicin, meropenem, ceftazidime
- Defensive decision support only — confirm with lab testing
