# GrowthBook Experiment CLI

Automates creating a **feature flag**, **draft experiment**, and **experiment-ref** link in [GrowthBook](https://www.growthbook.io) with **EXP-NNN** naming.

**Defaults (Vegas Bonanza / Ruby Labs policy):**

- New features enabled on **`dev` only** (production/staging explicitly disabled)
- Assignment attribute **`userId`**, hash version **2**
- **`--no-datasource`** for draft experiments when Mixpanel/Tableau stay outside GrowthBook

## Quick start

```bash
git clone https://github.com/AstaldoVal/growthbook-experiment-cli.git
cd growthbook-experiment-cli
npm install
cp .env.example .env
# edit .env — GB_API_KEY, GB_PROJECT_ID

npm run create-experiment -- --input examples/exp_002.json --dry-run --yes
```

## Commands

```bash
# Dry-run (no API)
npm run create-experiment -- --input examples/exp_002.json --dry-run --yes

# Live without warehouse
npm run create-experiment -- --input examples/exp_098_smoke.json --no-datasource --yes

# Partial JSON — interactive gap fill
npm run create-experiment -- --input examples/exp_002.partial.json

# From markdown ticket (title EXP-NNN - [AREA] …)
npm run create-experiment -- --from-ticket path/to/ticket.md

npm test
```

Global install (optional):

```bash
npm link
growthbook-create-experiment --help
```

## Environment

| Variable | Required | Notes |
|----------|----------|-------|
| `GB_API_KEY` | live | PAT or org secret key |
| `GB_PROJECT_ID` | recommended | e.g. `prj_...` |
| `GB_ENVIRONMENTS` | no | default `dev` |
| `GB_DATASOURCE_ID` | with metrics | skip with `--no-datasource` |
| `GB_BASE_URL` | no | default GrowthBook Cloud |

See `.env.example`.

## Flow

1. Intake (JSON / ticket / prompts)
2. Validate naming + variations (Control first)
3. Confirm derived names (`--yes` skips)
4. API: `POST /api/v2/features` → `POST /api/v1/experiments` → experiment-ref rule → publish

## Naming

- Display: `EXP-002 - [PUSH] Opt-in SC Incentive`
- Feature / tracking key: `exp_002_push_optin_sc_incentive` (max 50 chars)
- Areas: `MAIN`, `PWA`, `PUSH`, `POPUP`, `EMAIL`, `ONBOARDING`, `INFRA`

## Cursor / Claude slash

In this repo: **`/growthbook-create-experiment`** — see `.claude/skills/growthbook-create-experiment/SKILL.md`.

## License

MIT
