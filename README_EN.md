<h1 align="center"><img src="docs/readme/cover.svg" width="100%" alt="WelOPC"/></h1>

<p align="center"><a href="README.md">简体中文</a>　 /　 <b>English</b></p>

<p align="center"><strong>Turn RSS feeds, GitHub projects and community posts into a daily AI briefing for independent builders.</strong></p>

<p align="center"><a href="#quick-start">Quick start</a> · <a href="#web-apps">Web apps</a> · <a href="#ranking">Ranking</a> · <a href="#deployment">Deployment</a> · <a href="#npm-packages">npm</a> · <a href="LICENSE">MIT</a></p>

## Demo

![Browse Agent packs, follow a five-step workflow and inspect a sample output](docs/readme/demo.gif)

*Recorded from the bundled [Agent packs page](web-dist/agent). The tour shows sample outcomes. It installs no packages and sends no data to external systems.* [Still image](docs/readme/preview.png)

| Question | Where to look |
| --- | --- |
| What shipped today? | The daily digest groups model releases, product updates and open-source projects by date. |
| Why do I see just one story about a launch? | The featured feed groups similar titles, links and topics, then ranks coverage by source and recency. |
| What could I use in a solo business? | The OPC channel highlights acquisition, content production and delivery tools. Agent packs illustrate specific workflows. |

## npm packages

| Source | npm version | Purpose |
| --- | --- | --- |
| [@ai-welopc/cli](https://github.com/lowpoint01/ai-welopc-cli) | [0.1.4](https://www.npmjs.com/package/@ai-welopc/cli) | Scenario pack installer |
| [welopc-cli](https://github.com/lowpoint01/welopc-cli) | [0.1.1](https://www.npmjs.com/package/welopc-cli) | Earlier CLI for AI news and social media packs |
| [@ai-welopc/opc-content-factory](https://github.com/lowpoint01/ai-welopc-opc-content-factory) | [0.1.0](https://www.npmjs.com/package/@ai-welopc/opc-content-factory) | Article preparation and draft export |
| [@ai-welopc/opc-womenswear-tryon-video-factory](https://github.com/lowpoint01/ai-welopc-opc-womenswear-tryon-video-factory) | [0.1.0](https://www.npmjs.com/package/@ai-welopc/opc-womenswear-tryon-video-factory) | Fashion try-on storyboards and cost estimates |
| [@ai-welopc/writing-method-scene-pack](https://github.com/lowpoint01/ai-welopc-writing-method-scene-pack) | [0.1.0](https://www.npmjs.com/package/@ai-welopc/writing-method-scene-pack) | Writing templates and review checklists |
| [welopc-opc-drama-agent](https://github.com/lowpoint01/welopc-opc-drama-agent) | [0.1.0](https://www.npmjs.com/package/welopc-opc-drama-agent) | Short drama planning and delivery templates |

## Quick start

Use Python 3.12 or newer for the backend, plus Node.js and npm for the web apps. The repository excludes the production database. A fresh installation may have an empty feed.

```bash
git clone https://github.com/lowpoint01/welopc.com.git
cd welopc.com/app
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -e .
cp -n ../.env.example .env
python -m ecom_research.aihot_service init
python -m ecom_research.aihot_service serve --host 127.0.0.1 --port 8790
```

In Windows PowerShell, replace the activation and copy commands above with these two commands at their respective steps.

```powershell
.\.venv\Scripts\Activate.ps1
if (!(Test-Path .env)) { Copy-Item ../.env.example .env }
```

Keep local paths and provider settings in `app/.env`. Do not commit credentials, API keys, authorization cookies, databases, backups or logs.

## Web apps

### AI HOT dashboard

> The [Vite proxy](app/frontend-vue/vite.config.ts) sends `/ai-hot/api` requests to `https://welopc.com` by default. To work locally, change its `target` to `http://127.0.0.1:8790` before starting Vite.

Keep the backend running. In a separate terminal at the repository root, run the commands below and open the printed Vite URL at `/ai-hot/`.

```bash
cd app/frontend-vue
npm install
npm run dev
```

### Agent packs

Start the second Vue app from the repository root and open `/ai-hot/agent/` on its Vite server.

```bash
cd app/agent-vue
npm install
npm run dev
```

## Ranking

```mermaid
flowchart LR
  A[Feeds and APIs] --> B[Normalize and deduplicate]
  B --> C[Score and filter]
  C --> D[Featured feed]
  C --> E[Daily digest]
  C --> F[Solo business channel]
  C --> G[WeChat highlights]
```

1. **Collect.** The [Python service](app/src/ecom_research/aihot_service.py) ingests RSS, GitHub, Product Hunt, Reddit, YouTube, blogs and custom JSON feeds. WeChat sources require authorization.
2. **Normalize.** Extract titles, summaries, URLs, publication dates and source metadata. Clean up HTML and group duplicate links and similar stories.
3. **Rank.** Source credibility, relevance, age, discussion and GitHub star growth affect the score. Primary sources get more weight. Older tutorials can remain relevant when they have lasting practical value.
4. **Select.** The general feed favors breadth. Featured items have stricter quality thresholds. The daily digest groups events by date, while the solo business channel favors actionable workflows. WeChat highlights draw on the configured account pool.
5. **Enrich optionally.** With a DeepSeek key, the service can refine titles, clean summaries, suggest tags and explain selections. Channel rules remain part of the final ranking.

The [admin interface](app/admin-web) covers source health, articles, reports, model evaluation, feedback and audit records. Browse the [dashboard](app/frontend-vue), [Agent packs](app/agent-vue) and [static build](web-dist) separately.

## Deployment

Run the Python service on `127.0.0.1:8790`, serve the static assets and proxy `/ai-hot/api/*` to the backend. Use [the environment template](.env.example) for your deployment paths and credentials. Schedule `python -m ecom_research.aihot_service import-latest` in the backend environment for daily updates.

## License

[MIT](LICENSE)
