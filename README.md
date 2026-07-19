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
