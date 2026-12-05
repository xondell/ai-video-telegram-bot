<!-- ALL-RIGHTS-RESERVED-WARNING:START -->

# 🚫 COMMERCIAL USE PROHIBITED

# 🔒 ALL RIGHTS RESERVED

> [!CAUTION]
> ## **THIS PROJECT IS NOT OPEN SOURCE**
>
> **No permission is granted to use, copy, download, modify, distribute,
> deploy, host, publish, resell, monetize, or otherwise exploit this code.**
>
> **Commercial use is strictly prohibited.**
>
> Non-commercial, personal, educational, research, experimental, and
> internal use are also prohibited unless the repository owner gives
> prior explicit written permission.
>
> This rights notice is retained here; the current default branch does not contain a separate `LICENSE` file.

<!-- ALL-RIGHTS-RESERVED-WARNING:END -->

# AI Video Telegram Bot

Production-oriented Telegram bot for:

**voice/audio → Gemini understanding → scene plan → fal.ai PixVerse key scenes → FFmpeg hybrid edit → final MP4 → Telegram**

## Safety invariants

- paid media API hard cap: **$5.00/job**
- normal planner target: **$4.50/job**
- global initial paid-media budget: **$10.00**
- atomic Postgres reservations before paid requests
- unknown provider billing stays reserved rather than being assumed free
- database CHECK constraints enforce both hard caps as defense in depth

## Hosting

- **GitHub**: source repository / intermediate deployment step
- **Vercel**: FastAPI webhook runtime (no Telegram polling process)
- **Supabase**: Postgres + private Storage
- dedicated Supabase ref: `avpkxroflhlifjxfqbqi`

## Only five Vercel secrets

```text
TELEGRAM_BOT_TOKEN
GOOGLE_AI_API_KEY
FAL_KEY
SUPABASE_DATABASE_URL
SUPABASE_SERVICE_ROLE_KEY
```

No separate Telegram/fal webhook secrets or public base URL are required. Webhook path tokens are derived from existing API secrets.

## Deploy from Ubuntu

```bash
chmod +x deploy_all.sh
./deploy_all.sh
```

The script creates/pushes a private GitHub repository, links it to Vercel team `boris-llc`, sets the five Production secrets, deploys, health-checks the service and configures Telegram webhook automatically.

See [`DEPLOYMENT.md`](DEPLOYMENT.md) for details.

## Runtime architecture

Telegram sends updates to a secret-derived Vercel webhook path. Job/user/callback state lives in Supabase instead of process memory, so different Vercel Function instances can handle consecutive updates safely.

Paid fal requests use queue/webhooks. Before each paid request the app refreshes/validates PixVerse pricing, calculates a plan at or below `$4.50`, and atomically reserves the maximum request cost in both job and global ledgers.

The final video is assembled with `imageio-ffmpeg`, so the deployed Python package carries its own FFmpeg executable rather than assuming Vercel has a system FFmpeg installation.

## Source guide and offline checks

| Area | Location |
|---|---|
| FastAPI application | [app/main.py](app/main.py) |
| Runtime configuration | [app/config.py](app/config.py) |
| Budget reservations | [app/budget/controller.py](app/budget/controller.py) |
| Scene planning and rendering | [app/video](app/video) |
| Database migrations | [supabase/migrations](supabase/migrations) |
| Environment template | [.env.example](.env.example) |

With Python 3.11 or newer, install the development extras to run the focused budget and planner tests:

```bash
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
.venv/bin/python -m pytest tests/test_budget_math.py tests/test_planner.py
```

These checks are separate from deployment and real provider generation. Deployment instructions are in [DEPLOYMENT.md](DEPLOYMENT.md).

## Checkout entry points

The Python project is defined by [pyproject.toml](pyproject.toml); [requirements.txt](requirements.txt) is the separate dependency list. The application starts in [app/main.py](app/main.py), deployment routing is in [vercel.json](vercel.json), and forward database changes are in [supabase/migrations](supabase/migrations).

Use the focused test commands above for budget/planning changes. Running [deploy_all.sh](deploy_all.sh) performs external provisioning and webhook configuration; it is not a local test command.
