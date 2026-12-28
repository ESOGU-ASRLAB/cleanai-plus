# CleanAI+

[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fapp0004759735-005A9C)](https://doi.org/10.3390/app0004759735)
[![Applied Sciences](https://img.shields.io/badge/Applied_Sciences-17%281%29%20%C2%B7%20245-164E63)](https://www.mdpi.com/2076-3417/17/1/245)
[![Open access PDF](https://img.shields.io/badge/Open_Access-PDF-087F5B)](https://www.mdpi.com/2076-3417/17/1/245/pdf)
[![Cite this work](https://img.shields.io/badge/Cite-BibTeX-475569)](#citation)

**CleanAI+** is a web application for comparing PyTorch image classifiers before and after compression. Run a baseline, prune or quantize a model, and compare accuracy, model size, computation, and estimated energy use in one workspace.

[Quick start](#quick-start) · [First experiment](#first-experiment) · [Configuration](#configuration) · [API](#api) · [Citation](#citation)

## What you can compare

| Question | Tools and outputs |
| --- | --- |
| Which classes are affected by compression? | Confusion matrices, per-class accuracy, precision, recall, and F1 scores |
| Which channels can be removed? | Structured pruning with magnitude, Taylor, activation, neuron coverage, and WANDA-inspired criteria, among others |
| How does lower precision affect the model? | Post-training quantization and hybrid workflows that apply quantization after pruning |
| Does a smaller model use less energy? | Parameter counts, FLOPs, serialized model size, runtime, and CodeCarbon estimates of energy consumption and CO₂e emissions |
| How can I share a run? | PDF reports, workspace exports, and searchable public workspaces |

Energy and emissions values are **software estimates**, not direct wall-power measurements. Compare runs on the same hardware with the same inputs, batch size, and measurement boundaries.

## Quick start

For local development, use Python 3.11, Node.js 22.12+ with npm, and a running MongoDB instance. The backend installs PyTorch and model conversion tools, so the first installation can take time. Check wheel availability for your operating system and accelerator.

### 1. Clone and configure

```bash
git clone https://github.com/ESOGU-ASRLAB/cleanai-plus.git
cd cleanai-plus
```

Copy [backend/.env.example](backend/.env.example) to `backend/.env` unless you already have one. Set a unique `SECRET_KEY` and configure SMTP for account verification. See [Configuration](#configuration) for details.

### 2. Start the API

From the repository root:

```bash
cd backend
python -m venv venv
```

Activate the environment with `source venv/bin/activate` on macOS/Linux or `.\venv\Scripts\Activate.ps1` in Windows PowerShell. Then run:

```bash
python -m pip install -r requirements.txt
python main.py
```

Check the [health endpoint](http://localhost:8000/health) and open the [interactive API documentation](http://localhost:8000/docs).

### 3. Start the web application

In a second terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). To create a production frontend build, run `npm run build` in `frontend/`.

<details>
<summary>Launch scripts and Docker Compose</summary>

After installing the dependencies, see [start.sh](start.sh) for macOS/Linux or [start-local.ps1](start-local.ps1) for Windows.

To run only MongoDB in Docker, start `docker compose up -d mongodb` from the repository root instead of installing MongoDB locally. Stop it with `docker compose stop mongodb`.

The [Compose file](docker-compose.yml) also defines API and frontend services. The [frontend Dockerfile](frontend/Dockerfile) currently uses Node.js 18, which does not meet the Vite 7 requirement. Use the local frontend instructions above until the image is updated.

</details>

## First experiment

1. **Set up a workspace.** Register, verify your email, and associate a trusted PyTorch model with a labeled dataset. Supported inputs include CIFAR-10, ImageNet-style folders, and custom pickle datasets.
2. **Match the training inputs.** Set image size, normalization, and transformations in the visual preprocessing editor or in Python. Check the class order before running inference.
3. **Record a baseline.** Evaluate the original model. Inspect the confusion matrix and save the report for comparison.
4. **Change one setting.** Start with one structured pruning criterion and a small pruning budget. Evaluate the compressed model on the same split. For a hybrid comparison, quantize the pruned model and evaluate again.
5. **Compare and export.** Check whether reductions in parameters or FLOPs translate into lower runtime or energy use. Inspect the network visualization, then export the workspace or download a PDF report.

> **Trusted inputs only:** Python preprocessing code and serialized model or pickle files can execute code. Use trusted files in an isolated environment. Review workspace contents before making them public.

## Configuration

The API reads `backend/.env` when launched from the backend directory. Keep credentials out of version control.

| Variable | Purpose | Default or action |
| --- | --- | --- |
| `MONGODB_URL` | MongoDB connection URI | `mongodb://localhost:27017` |
| `DATABASE_NAME` | Database name | `cleanai_plus` |
| `ENVIRONMENT` | Runtime environment | `development` |
| `SECRET_KEY` | JWT signing key | Set a private, randomly generated value |
| `ALGORITHM` | JWT signing algorithm | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Access token lifetime | `480` |
| `SMTP_SERVER`, `SMTP_PORT` | Outgoing mail server | `smtp.gmail.com`, `587` |
| `SENDER_EMAIL`, `SENDER_PASSWORD` | Mail account and application password | Configure for verification emails |
| `FRONTEND_URL` | Base URL for links in emails | `http://localhost:5173` |

## API

See [Swagger UI](http://localhost:8000/docs) for request bodies, authentication, and response schemas. The following paths are relative to `http://localhost:8000`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Check API availability |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/verify-email` | Verify an email address |
| POST | `/api/auth/login` | Obtain an access token |
| POST | `/api/workspaces/{workspace_id}/export` | Start a workspace export |
| GET | `/api/workspaces/{workspace_id}/export/{task_id}/progress` | Check export progress |
| GET | `/api/workspaces/{workspace_id}/export/{task_id}/download` | Download the completed export |

Workspace routes also group operations under `datasets`, `preprocessing`, `executions`, `optimizations`, and `quantizations`.

## Repository guide

| Location | Contents |
| --- | --- |
| [backend/main.py](backend/main.py) | FastAPI entry point, database initialization, and route registration |
| [backend/app/config.py](backend/app/config.py) | Environment settings and defaults |
| [backend/app/routers](backend/app/routers) | Authentication, models, datasets, and workspace APIs |
| [backend/app/services/workspace](backend/app/services/workspace) | Preprocessing, inference, pruning, quantization, and exports |
| [frontend/src/pages](frontend/src/pages) | React application pages |
| [frontend/src/components/workspace](frontend/src/components/workspace) | Workspace controls and visualizations |
| [frontend/src/services](frontend/src/services) | API clients |

## Citation

If you use CleanAI+ in your research, please cite the accompanying article:

> Osman Çağlar, Uğur Yayan, and Ahmet Yazıcı (2027). **CleanAI+: A Green AI Platform for Structured Pruning, Hybrid Pruning–Quantization, and Sustainable Deep Learning Evaluation.** *Applied Sciences*, 17(1), Article 245. [https://doi.org/10.3390/app0004759735](https://doi.org/10.3390/app0004759735)

[Read the article](https://www.mdpi.com/2076-3417/17/1/245) · [Download the PDF](https://www.mdpi.com/2076-3417/17/1/245/pdf) · [Citation metadata](CITATION.cff)

```bibtex
@article{CaglarCleanAIPlus,
  author  = {Çağlar, Osman and Yayan, Uğur and Yazıcı, Ahmet},
  title   = {{CleanAI+}: A Green {AI} Platform for Structured Pruning, Hybrid Pruning–Quantization, and Sustainable Deep Learning Evaluation},
  journal = {Applied Sciences},
  year    = {2027},
  doi     = {10.3390/app0004759735},
  volume  = {17},
  number  = {1},
  pages   = {245},
  url     = {https://www.mdpi.com/2076-3417/17/1/245}
}
```

## License

MIT

