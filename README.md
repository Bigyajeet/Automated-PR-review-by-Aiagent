# Automated PR Code Reviews 

**What this does (in one line):**  
When someone opens or updates a Pull Request, n8n sends the code diffs to an AI model, posts a review comment on the PR, and adds a label (e.g., `reviewed-by-ai`) — automatically.


<img width="1737" height="866" alt="image" src="https://github.com/user-attachments/assets/1afa2fdf-7696-4352-adc8-6c6ecc3ce749" />

pr review test on this repo you can go and check:https://github.com/Bigyajeet/n8ndemopr

**output
<img width="1905" height="881" alt="image" src="https://github.com/user-attachments/assets/3b1da998-a41c-41e0-a598-2f8248d6ee9c" />



---

## How it works (simple flow)

1) **PR Trigger** → listens to GitHub Pull Request events  
2) **Get file's Diffs from PR** → fetches changes  
3) **Create target Prompt from PR Diffs** → builds an AI prompt  
4) **OpenAI Chat Model / Code Review Agent** → generates review feedback  
5) **GitHub Robot (create: review)** → posts the review comment on the PR  
6) **Add Label to PR (edit: issue)** → adds a label to the PR

---

## What you’ll need

- **Admin access** to this GitHub repo (see the repo “Settings” tab).
- **n8n Cloud** workspace (or self-hosted n8n).
- **GitHub Personal Access Token (PAT)** with scopes:  
  - `repo`  
  - `admin:repo_hook`
- **OpenAI API Key** (or the model provider you use in n8n).

---

## Setup (one-time)

### 1) Create GitHub Token
- GitHub → **Settings → Developer settings → Personal access tokens (classic)** → *Generate new token*  
- Scopes: **repo** and **admin:repo_hook**  
- Copy the token.

### 2) Add credentials in n8n
- n8n → **Credentials → New → GitHub** → choose **Personal Access Token** → paste token → **Save**.  
- n8n → **Credentials → New → OpenAI** → paste **OpenAI API Key** → **Save**.

### 3) Open the workflow and wire credentials
- **PR Trigger** node → select your **GitHub** credential.  
  - Owner: `<your-github-username-or-org>`  
  - Repo: `<this-repo-name>`  
  - Events: **Pull Request**  
  - Click **Execute step** (this registers/refreshes the GitHub webhook).
- **OpenAI Chat Model / Code Review Agent** → select your **OpenAI** credential.
- **GitHub Robot** and **Add Label to PR** → select the **same GitHub** credential.

### 4) Activate the workflow
- Top-right toggle in n8n → **Active = ON**.  
- You can now close n8n. It runs in the cloud.

---

## Test (no manual “Execute workflow” needed)

**Option A — via Git:**
```bash
git checkout -b pr-test
echo "hello" >> README.md
git add README.md
git commit -m "test: trigger AI PR review"
git push -u origin pr-test
