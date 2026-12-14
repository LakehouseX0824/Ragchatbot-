# RAG Chatbot – Operations Guide

Complete runbook for the **acme-docs-assistant** RAG chatbot: starting/stopping the app, running the data pipeline, making code changes, deploying, and debugging.

## Project facts

| Item | Value |
| --- | --- |
| App name | `acme-docs-assistant-naga98086` |
| App URL | https://acme-docs-assistant-naga98086-7474650868860834.aws.databricksapps.com |
| Bundle root | `/Workspace/Users/naga98086@gmail.com/Ragchatbot-nagasajja/chatbot` |
| Git repo | https://github.com/LakehouseX0824/Ragchatbot- (branch `main`) |
| VS endpoint | `rag_vs_endpoint` |
| VS index | `rag_chatbot_dev.bronze.pdf_chunks_index` (Delta Sync from `rag_chatbot_dev.bronze.pdf_chunks`) |
| Embedding model | `databricks-gte-large-en` |
| LLM endpoint | `databricks-meta-llama-3-3-70b-instruct` |
| Pipeline job | `rag_chatbot_pipeline` (ingest_Chunk → Vectorsearch_Creating_index_table) |

> IMPORTANT: this workspace requires **Git-backed apps**. App code deploys come from GitHub, not from the workspace copy directly. `bundle deploy` is source-linked and will NOT pick up app-code-only changes.

## 1. Start / Stop the app

The app runs on Databricks-managed serverless compute. You do not start the Streamlit server yourself — you start/stop the app's compute.

**Start:**
```
databricks apps start acme-docs-assistant-naga98086
```
Then open the App URL above. First load may take ~30–60s while compute spins up.

**Stop:**
```
databricks apps stop acme-docs-assistant-naga98086
```
Stopping saves cost (no compute billed while stopped). The app URL returns an error until started again.

**Check status:**
```
databricks apps get acme-docs-assistant-naga98086
```
Look for `app_status.state` = RUNNING and `compute_status.state` = ACTIVE. In the UI: **Catalog > Apps** (or Workspace > Apps) → click the app.

## 2. Refresh the knowledge base (data pipeline)

To ingest new/changed PDFs and re-embed them into the Vector Search index, run the pipeline job:

1. UI: **Jobs** → `rag_chatbot_pipeline` → **Run now** (task 1 `ingest_Chunk`, task 2 `Vectorsearch_Creating_index_table`).
2. CLI: `databricks jobs run-now --job-name rag_chatbot_pipeline`

The VS index is a Delta Sync index: it syncs automatically from `rag_chatbot_dev.bronze.pdf_chunks` (CDF enabled) after ingestion. No manual index rebuild is needed for content updates.

## 3. Make code changes and deploy

The app code lives in `app/` (app.py, app.yaml). Because the app is Git-backed, changes must be **committed and pushed to GitHub** before deploying.

**Step-by-step:**
1. Edit files under `Ragchatbot-nagasajja/chatbot/app/` in the workspace (or edit in the Git repo UI).
2. Commit & push from the Git folder root `/Workspace/Users/naga98086@gmail.com/Ragchatbot-nagasajja` (UI: Git sidebar → select `main` → commit → Push).
3. Deploy the new code:
```
databricks apps deploy acme-docs-assistant-naga98086 --git-branch main --git-source-code-path chatbot/app
```
   - ALWAYS pass `--git-source-code-path chatbot/app`. Without it, the deploy pulls the repo ROOT and fails with "No command to run and no Python file found".
4. Watch the deployment reach SUCCEEDED, then reload the app URL.

**Gotcha:** `databricks bundle deploy --target dev` from the bundle folder reports "0 changed" for app-code-only edits — it does not redeploy the app. Use the `apps deploy` command above for code changes.

## 4. Change bundle configuration (databricks.yml, resources/*.yml)

Use this for changes to the app definition (env vars, resources/permissions, git config), jobs, or targets:
```
cd /Workspace/Users/naga98086@gmail.com/Ragchatbot-nagasajja/chatbot
databricks bundle validate --target dev
databricks bundle deploy --target dev
```
Also commit & push the yml changes to Git so the repo stays the source of truth.

## 5. Debugging

**App logs (best first stop):**
```
databricks apps logs acme-docs-assistant-naga98086 --tail-lines 200
```
Add `-f` to stream live while you click around the app. In the UI: app detail page → **Logs** / **Events** tab.

**Deployment history:**
```
databricks apps list-deployments acme-docs-assistant-naga98086
```

**Job failures:** Jobs → `rag_chatbot_pipeline` → failed run → task error/stack trace.

### Common errors and fixes

| Symptom | Cause | Fix |
| --- | --- | --- |
| "Could not connect to Vector Search: [PERMISSION_DENIED]" on the index | App service principal lacks UC privileges | It already has USE CATALOG, USE SCHEMA, SELECT on the index (granted 2026-12-14). If it recurs for a new index, grant the same three (UC permissions API or SQL GRANT to the app SP's UUID `70c27210-af54-420c-ada9-ec851a9dcf17`) |
| Deploy fails "No command to run and no Python file found" | Deployed from repo root instead of subfolder | Re-run with `--git-source-code-path chatbot/app` |
| Deploy pulls old code | Changes not pushed to GitHub | Commit & push first, then deploy |
| "Git repository is required for Databricks Apps" | Workspace-folder deploy attempted | This workspace only supports Git-backed apps — keep the git_repository + git_source config in `resources/app.yml` |
| `${var.app_name}` unresolved error | Missing variables block | Keep the `variables` block in `databricks.yml`; app names must be lowercase with hyphens only (no underscores) |
| App page stuck on connect error | Streamlit cached a failed connection | Just reload the page — the failed get_index is not cached; a rerun retries |

## 6. Durable permission management (optional)

The index grants were applied directly and persist. To manage them as code instead, declare the index as an app resource in `resources/app.yml` under the app's `resources` list using a `uc_securable` entry (securable_full_name: `rag_chatbot_dev.bronze.pdf_chunks_index`, securable_type: TABLE, permission: SELECT), then `bundle deploy` re-applies the grant on every deploy. Note USE CATALOG / USE SCHEMA still need separate grants.

## 7. Quick reference

```
# start / stop / status
databricks apps start acme-docs-assistant-naga98086
databricks apps stop acme-docs-assistant-naga98086
databricks apps get acme-docs-assistant-naga98086

# deploy code changes (after git push)
databricks apps deploy acme-docs-assistant-naga98086 --git-branch main --git-source-code-path chatbot/app

# logs
databricks apps logs acme-docs-assistant-naga98086 -f

# refresh knowledge base
databricks jobs run-now --job-name rag_chatbot_pipeline

# bundle changes (from chatbot/ folder)
databricks bundle deploy --target dev
```
