# Deployment

| I want to... | Go to |
|---|---|
| See where the app runs now | [Part 1](#part-1-where-it-runs-now) |
| Move it to Render in April 2027 | [Part 2](#part-2-april-2027-move-to-render) |
| Fix a problem | [Part 3](#part-3-troubleshooting) |
| Set it up on Azure from the start | [Part 4](#part-4-set-up-on-azure-from-the-start) |

**In short:** the app runs on Azure student credit until **6 May 2027**. Start moving it to Render (free) on **20 April 2027**. The database does not move.

---

## Part 1: Where it runs now

Last checked: December 2026.

| Part | Where | Cost |
|---|---|---|
| Website (React) | Azure Static Web Apps: `ai-assistant-ui` | Free |
| API (Django) | Azure App Service: `ai-assistant-api-in`, plan B1, Central India | About $13 a month, from the credit |
| Database (PostgreSQL + pgvector) | Neon: project `ai-assistant`, AWS Singapore | Free |
| AI model | OpenAI | **Real money**, paid per use |
| Code | GitHub, **`prod` branch** in both repos | Free |

- Website: <https://brave-pond-04cc21b00.4.azurestaticapps.net>
- API check: <https://ai-assistant-api-in-eef5g2ccbaf8fygt.centralindia-01.azurewebsites.net/api/health/>
- Azure resource group: `ai-assistant-rg`

**How it connects:** browser → website → API → Neon and OpenAI.

**How it updates:** a push to `prod` deploys by itself through GitHub Actions. A push to `dev` does not change the live app.

**Avoid surprise bills**

- **Do not** add a card or upgrade Azure to pay-as-you-go. With the spending limit on, Azure stops the app instead of billing.
- Set a monthly limit in OpenAI and keep auto-recharge off. Azure credit does not pay for OpenAI.
- Once a month, check the credit left in Azure and open the website.
- Before a demo, ask the app one question to check it works.

---

## Part 2: April 2027, move to Render

| Part | Now | After |
|---|---|---|
| Website | Azure | Render Static Site |
| API | Azure | Render Web Service (Free) |
| Database | Neon | Neon, no change |

**What will be different**

- The API sleeps after 15 minutes without visitors, and the next visit takes about 1 minute. Open the site before a demo.
- The free plan gives 750 hours a month, enough for this one API.
- Free plans can change. Check <https://render.com/docs/free> before you start.

### Move 1: Create the API on Render

New → **Web Service** → choose the `AI_Assistant_Backend` repo.

| Field | Value |
|---|---|
| Branch | `prod` |
| Region | Singapore (near the database) |
| Build command | `pip install -r requirements.txt` |
| Start command | `bash startup.sh` |
| Plan | Free |

If Render asks for a card, stop and decide first.

### Move 2: Add the API settings

Copy the secret values from Azure: `ai-assistant-api-in` → Environment variables. Never put them in GitHub.

| Setting | Value |
|---|---|
| `PYTHON_VERSION` | A full 3.12 version, such as `3.12.10` |
| `DJANGO_ENV` | `prod` |
| `SECRET_KEY` | Copy from Azure |
| `DATABASE_URL` | Copy from Azure (the Neon address) |
| `OPENAI_API_KEY` | Copy from Azure |
| `INGEST_API_KEY` | Copy from Azure |
| `ALLOWED_HOSTS` | New API address, without `https://` |
| `CSRF_TRUSTED_ORIGINS` | New API address, with `https://` |
| `CORS_ALLOWED_ORIGINS` | New website address, with `https://` and no `/` at the end (fill in after Move 3) |
| `SEED_DEMO` | `false` (the documents are already in Neon) |
| `GUNICORN_WORKERS` | `1` (uses less memory) |

Copy any other settings you see in Azure that belong to the app, such as `LLM_PROVIDER`.

### Move 3: Create the website on Render

New → **Static Site** → choose the `AI_Assistant_Frontend` repo.

| Field | Value |
|---|---|
| Branch | `prod` |
| Build command | `npm ci && npm run build` |
| Publish directory | `dist` |
| Setting `VITE_API_BASE` | New API address, with `https://` and no `/` at the end |

Then put the new website address in `CORS_ALLOWED_ORIGINS` on the API.

### Move 4: Test

- [ ] `/api/health/` on the new API opens without an error
- [ ] The website shows the document list
- [ ] RAG, Agent and LangChain each answer one question
- [ ] Adding a small document works with the access key
- [ ] The hourly limit is counted per visitor. The code reads the visitor's address the way Azure sends it, and Render may send it differently. If so, all visitors share one limit, and `rag_app/throttling.py` needs a small fix.

### Move 5: Finish

- [ ] Replace the old website link everywhere you shared it (resume, LinkedIn, GitHub)
- [ ] Change the "free Azure plan" text in the frontend's `src/messages.js`
- [ ] Turn off the old Azure workflows in GitHub Actions, in both repos
- [ ] Keep Azure running for a few days as a backup
- [ ] Then, with the Azure account owner's OK, delete the resource group `ai-assistant-rg` before 6 May. **Do not delete the Neon project.**

---

## Part 3: Troubleshooting

On Azure, start with App Service → **Monitoring** → **Log stream**. After changing a setting, wait 2 to 3 minutes before testing.

| Symptom | Cause and fix |
|---|---|
| `400 Bad Request` for every URL | `ALLOWED_HOSTS` does not match the host you called. Use the bare host name, no `https://`. |
| Browser console shows a **CORS** error | `CORS_ALLOWED_ORIGINS` is missing or has a trailing slash or `http://`. It must exactly match the website URL. |
| `bash: startup.sh: No such file or directory` | The last deployment was cut off, so the files are not in place. Deploy again. On F1, check whether the daily CPU limit ran out. |
| `extension "vector" is not allow-listed` in logs | Azure PostgreSQL only: allow `VECTOR` in `azure.extensions`. |
| `connection ... timeout` / `no pg_hba.conf entry` | Check that the Neon project still exists and that `DATABASE_URL` matches it. Azure PostgreSQL only: tick *Allow public access from any Azure service*. |
| Render: the API does not start | Check the Render logs, then `DATABASE_URL`, `SECRET_KEY` and `PYTHON_VERSION`. |
| First visit is slow | Normal if the API (Render or F1) or Neon was asleep. |
| `KeyError: 'SECRET_KEY'` | `SECRET_KEY` app setting is missing. |
| `ModuleNotFoundError: No module named 'django'` | The build did not install requirements: set `SCM_DO_BUILD_DURING_DEPLOYMENT=true` and redeploy. |
| Answers say *The AI service is not configured* | `LLM_PROVIDER` and its key/endpoint/deployment settings are missing or misspelled. |
| Log shows `403 unsupported_country_region_territory` | OpenAI blocks the App Service's region (e.g. East Asia = Hong Kong). Recreate the app in a supported region such as Central India or Southeast Asia. |
| Documents load but every answer fails (`502`), and the log shows `401` | The OpenAI key is wrong or was deleted. Put a working key in `OPENAI_API_KEY`, then wait 2 to 3 minutes. |
| *The AI service request failed* | Wrong key, wrong Azure deployment name, or the OpenAI budget is used up. Log stream shows the provider's status code. |
| UI says *An access key is required to add documents* | Expected on the public demo. Type your `INGEST_API_KEY` into the *Access key* field. |
| `429 Too Many Requests` | The per-IP rate limit. Adjust `THROTTLE_ASK_RATE` / `THROTTLE_INGEST_RATE` (e.g. `60/hour`). |
| Site shows *Application Error* | The startup script failed. Log stream shows which command (migrate, collectstatic, gunicorn). |

---

## Part 4: Set up on Azure from the start

You only need this to build the Azure setup again. Allow about an hour. Do the steps in order: each one produces a value the next one needs.

### Step 0: Before you start

- **Rotate any key that was ever committed.** Azure OpenAI settings were once committed to this repo's history. If that Azure OpenAI resource still exists, open it → **Keys and Endpoint** → **Regenerate**. If the resource has been deleted, the old key no longer works. Deleting the file does not remove it from git history.
- **Check what already exists.** In the portal open **All resources**. If an older App Service or database is there, either reuse it (skip its create step and just apply the settings below) or delete it so you are not paying twice.
- **Pick regions close to each other**, e.g. *Central India* for the API and *Singapore* for the database. **Do not use *East Asia*** with the OpenAI API: it is in Hong Kong, which OpenAI does not serve, so every AI call fails with `403 unsupported_country_region_territory`. Azure for Students subscriptions only allow some regions; if a create fails with `RequestDisallowedByAzure` or a policy error, try another region.
- **Set a budget alert:** search **Cost Management** → **Budgets** → **Add**, e.g. $20/month with an email alert at 80%.

Keep a text file open and paste values into it as you go: database connection string, app URL, keys. Never commit that file, and delete it when you finish.

### Step 1: Create the resource group

Search **Resource groups** → **Create**.

- Name: `ai-assistant-rg`
- Region: your chosen region

Put every Azure resource below in this group, so you can delete everything at once later.

### Step 2: Create the PostgreSQL database (Neon)

1. Sign in at <https://console.neon.tech> → **New project**.

   | Field | Value |
   |---|---|
   | Project name | `ai-assistant` |
   | PostgreSQL version | 16 or newer |
   | Cloud and region | AWS, Singapore (or the closest to your API) |

2. Open the project → **Connect** → turn **Connection pooling** off → copy the connection string. It looks like this:

   ```
   postgresql://<user>:<password>@<host>.neon.tech/<database>?sslmode=require
   ```

This is your `DATABASE_URL`. It contains the password, so treat it as a secret.

You don't need to turn on pgvector or create any tables. The first migration runs `CREATE EXTENSION vector`, and `startup.sh` runs the migrations.

> The free database sleeps after about 5 minutes without use, so the first request after a break is slower.

**Alternative: Azure Database for PostgreSQL Flexible Server** (paid). Three extra settings are needed:

- **Networking:** tick *Allow public access from any Azure service within Azure to this server*.
- **Server parameters:** `azure.extensions` → tick **VECTOR**. Without it, the first migration fails.
- **Databases:** add one named `aiassistant`. The connection string is `postgres://<admin>:<password>@<server>.postgres.database.azure.com:5432/aiassistant`. URL-encode special characters in the password, e.g. `@` becomes `%40`.

### Step 3: Choose the AI provider

#### Option A — OpenAI API (simplest)

1. Create a key at <https://platform.openai.com/api-keys>.
2. **Set a monthly budget** at <https://platform.openai.com/settings/organization/limits> (e.g. $5), and keep auto-recharge off. Azure credit does not pay for this. Your demo is public; the rate limit helps, but the budget is your hard stop.

App settings you will use: `LLM_PROVIDER=openai`, `OPENAI_API_KEY=<key>`.

#### Option B — Azure OpenAI (billed to your Azure credits)

Some student subscriptions cannot create Azure OpenAI resources. If creation is blocked, use Option A.

1. Search **Azure OpenAI** → **Create** → resource group `ai-assistant-rg`, a region that offers the models, Standard tier.
2. Open the resource → **Go to Azure AI Foundry portal** → **Deployments** → **Deploy model**:
   - `text-embedding-3-small` — name the deployment `text-embedding-3-small`
   - `gpt-4o-mini` — name the deployment `gpt-4o-mini`
3. Back in the Azure portal: resource → **Keys and Endpoint** → copy **Key 1** and the **Endpoint**.

App settings you will use:

```
LLM_PROVIDER=azure
AZURE_OPENAI_ENDPOINT=https://<resource>.openai.azure.com
AZURE_OPENAI_API_KEY=<key 1>
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=text-embedding-3-small
AZURE_OPENAI_CHAT_DEPLOYMENT=gpt-4o-mini
```

> The embedding model must produce 1536-dimension vectors (`text-embedding-3-small` and `text-embedding-ada-002` do).

### Step 4: Create the API (App Service)

Search **App Services** → **Create** → **Web App**.

| Field | Value |
|---|---|
| Resource group | `ai-assistant-rg` |
| Name | e.g. `ai-assistant-api-in` |
| Publish | **Code** |
| Runtime stack | **Python 3.12** |
| Operating system | Linux |
| Region | your region |
| Pricing plan | **Basic B1** (recommended) or **Free F1** |

> **F1 vs B1:** F1 is free but limited to 60 CPU minutes a day, and it sleeps when idle. When the limit runs out, the app stops until the next day, and a deployment can be cut off halfway. B1 uses credit but has no daily limit and supports **Always On**.

**Review + create** → **Create**. Then copy the **Default domain** from the app's **Overview** page. Azure may add a random part and the region to it, so don't guess it. This guide writes it as `<api-host>`.

#### 4a. Environment variables

Open the app → **Settings** → **Environment variables** → **App settings** → add each one → **Apply**.

Generate the two random values on your laptop:

```bash
python -c "import secrets; print(secrets.token_urlsafe(50))"   # SECRET_KEY
python -c "import secrets; print(secrets.token_urlsafe(24))"   # INGEST_API_KEY
```

| Name | Value |
|---|---|
| `DJANGO_ENV` | `prod` |
| `SECRET_KEY` | the first random value |
| `DATABASE_URL` | the connection string from step 2 |
| `ALLOWED_HOSTS` | `<api-host>` (no `https://`) |
| `CSRF_TRUSTED_ORIGINS` | `https://<api-host>` |
| `CORS_ALLOWED_ORIGINS` | leave empty for now — filled in step 6 |
| `INGEST_API_KEY` | the second random value — you type this in the UI to add documents |
| `SEED_DEMO` | `true` — indexes the sample documents on startup |
| `SCM_DO_BUILD_DURING_DEPLOYMENT` | `true` — Azure installs `requirements.txt` on deploy |
| + the AI provider settings | from step 3 |

#### 4b. General settings

App → **Settings** → **Configuration**:

- **Stack settings** tab → **Startup command:** `bash startup.sh`
- **General settings** tab → **HTTPS Only:** On, **Always On:** On (B1 only)

**Save**.

#### 4c. Health check

App → **Monitoring** → **Health check** → Enable → path `/api/health/` → **Save**.

#### 4d. Deploy the code

**Recommended — from GitHub (redeploys on every push):**

1. Push this repo's latest code to the `prod` branch on GitHub.
2. App → **Deployment** → **Deployment Center** → Source **GitHub** → authorize → organization, repository `AI_Assistant_Backend`, branch `prod` → **Save**.
3. Azure commits a workflow file under `.github/workflows/` to your repo and starts a run. Watch it in the repo's **Actions** tab. Run `git pull` afterwards so your local copy has that file.

To deploy again without a code change, open the run in the **Actions** tab → **Re-run all jobs**.

**Alternative — Azure CLI from your laptop:**

```bash
az login
git fetch origin
git archive -o app.zip origin/prod      # zips only committed files, so no venv or .env
az webapp deploy --resource-group ai-assistant-rg --name <app-name> --src-path app.zip --type zip
```

#### 4e. Verify

Startup runs migrations and seeds the demo documents, so the first boot takes a few minutes. Watch it in App → **Monitoring** → **Log stream**. After any restart or settings change, wait 2 to 3 minutes before testing: the old version can keep answering until the new one is ready.

```bash
curl https://<api-host>/api/health/
# {"status":"ok"}

curl https://<api-host>/api/documents/
# [{"id":2,"title":"US Healthcare Claims and EDI Primer","chunks":...}, ...]

curl -X POST https://<api-host>/api/ask/ \
  -H 'Content-Type: application/json' \
  -d '{"question": "What is an 835?"}'
```

Once the documents list shows the samples, set `SEED_DEMO` to `false` (optional — seeding skips documents that already exist, but turning it off makes restarts faster).

### Step 5: Create the UI (Static Web Apps)

1. In the **frontend** repo, set the API URL in `.env.production`, then commit and push to `prod`:

   ```dotenv
   VITE_API_BASE=https://<api-host>
   ```

2. Portal: search **Static Web Apps** → **Create**:

   | Field | Value |
   |---|---|
   | Resource group | `ai-assistant-rg` |
   | Name | `ai-assistant-ui` |
   | Plan type | **Free** |
   | Source | GitHub → repo `AI_Assistant_Frontend`, branch `prod` |
   | Build presets | **Custom** |
   | App location | `/` |
   | Api location | *(empty)* |
   | Output location | `dist` |

3. **Review + create**. Azure adds a GitHub Actions workflow to the frontend repo and builds it. When the run finishes, open the resource's **URL**, e.g. `https://<random-name>.azurestaticapps.net`.

### Step 6: Connect the UI to the API (CORS)

App Service → **Environment variables** → set:

```
CORS_ALLOWED_ORIGINS=https://<random-name>.azurestaticapps.net
```

No trailing slash. **Apply**; the app restarts.

Open the Static Web App URL, click a sample question, and you should get an answer with sources.

**To remove everything later:** delete the `ai-assistant-rg` resource group. The Neon database is separate and is not deleted with it.
