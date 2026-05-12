# 100Hires AI Workflow Setup

Documentation of the local environment and toolchain prepared for the **100Hires AI workflow** assignment. This repository records what was installed, how it was configured, and what was learned while standing up a reproducible workflow on Windows.

---

## Objective

The goal of this setup was to:

- Install and become productive in **Cursor** as the primary AI-assisted IDE.
- Establish **GitHub** as the remote for version control and assignment delivery.
- Turn on the **AI models** required for the workflow (including **Sonnet 4.6** and **Codex 5.3**).
- Install **Git for Windows**, verify it from the terminal, and **clone** this repository locally so work can continue inside a proper dev environment.

Success means a working loop: **edit in Cursor → commit locally → push to GitHub**, with integrations and models configured for the assignment.

---

## Tools Installed and Configured

| Tool | Role |
|------|------|
| **Cursor IDE (Windows)** | AI-native editor for the assignment; marketplace and settings used for extensions and models. |
| **GitHub** | Remote Git hosting; public repo `Shaikh-Javeriya/100hires-ai-workflow-setup`. |
| **Git for Windows** | Command-line Git used from PowerShell to verify installation and clone the repo. |
| **Cursor ↔ GitHub integration** | Source control connection under Cursor **Integrations** (GitHub authorized for the account). |
| **Cursor models** | **Sonnet 4.6** and **Codex 5.3** enabled (alongside other selected models) under **Models** in settings. |

Supporting material for this document lives in the [`screenshots`](./screenshots/) folder (successful steps only; error states are described in text below).

---

## Step-by-Step Setup Process

### 1. Install Cursor on Windows

Installed the **Cursor** desktop application for Windows and completed the initial onboarding. Opened the **Marketplace** to review available plugins and integrations and confirm the environment was usable for the assignment.

![Cursor Marketplace after install](./screenshots/cursor-marketplace.png)

### 2. Create a GitHub account and initialize the repository

Created a **GitHub** account and a **public** repository named `100hires-ai-workflow-setup` under the user **Shaikh-Javeriya**, with an initial commit containing this project’s `README.md`.

![GitHub repository on github.com](./screenshots/github-repository.png)

### 3. Enable AI models in Cursor

In Cursor **Settings → Models**, enabled the models needed for the workflow. In particular, **Sonnet 4.6** and **Codex 5.3** were turned on so they are available for agent and coding tasks during the assignment.

![Cursor Models settings with Sonnet 4.6 and Codex 5.3 enabled](./screenshots/cursor-models-configuration.png)

### 4. Connect Cursor to GitHub

Under **Integrations → Source Control**, connected **GitHub** and authorized access for the **Shaikh-Javeriya** account so Cursor can work with repositories in that namespace.

![GitHub connected in Cursor Integrations](./screenshots/cursor-github-integration.png)

### 5. Install Git for Windows and clone this repository

After Git was available on the system PATH:

1. Verified the installation from PowerShell (either `git --version` or `git version` prints the installed version):

   ```bash
   git --version
   ```

2. Cloned the assignment repository into the local workspace:

   ```bash
   git clone https://github.com/Shaikh-Javeriya/100hires-ai-workflow-setup.git
   ```

The terminal session below shows a successful version check and a completed clone into the `100hires-ai-workflow-setup` directory.

![Git version check and successful git clone](./screenshots/git-verify-and-clone.png)

### 6. Document the setup with screenshots

Created a [`screenshots`](./screenshots/) folder in this repository and added captures for each **successful** milestone above so the setup can be reviewed without repeating the full process.

---

## Issues Encountered During Setup

- **GitHub connection (rate limiting)**  
  When first linking Cursor to GitHub, the flow failed with a message indicating **high volume / rate limits** and suggested trying again later.

- **`git` not recognized in PowerShell**  
  Before Git for Windows was installed (or before the shell picked up an updated `PATH`), running `git clone …` produced: *The term 'git' is not recognized…* (`CommandNotFoundException`).

---

## How the Issues Were Solved

- **GitHub / Cursor**  
  Waited and **retried** the GitHub authorization flow. On a later attempt, the OAuth / connection step completed successfully, and Integrations showed GitHub **connected as Shaikh-Javeriya** (see screenshot in step 4).

- **Missing Git CLI**  
  Installed **Git for Windows** using the official installer, accepted the option to integrate with the terminal / PATH as appropriate, and opened a **new** PowerShell session. Re-ran **`git --version`** to confirm the binary was visible, then ran **`git clone`** again; the clone completed without errors (see screenshot in step 5).

---

## What I Learned

- **IDE + cloud accounts are separate concerns**  
  Installing Cursor does not automatically provide Git on the machine; **Git for Windows** is still required for command-line clone, branch, and commit workflows.

- **Transient platform limits are normal**  
  Third-party OAuth and API paths can return **rate limit** or capacity messages that are not bugs in local configuration. **Retrying after a delay** is often the right first response before changing deeper settings.

- **Verification beats assumptions**  
  A quick **`git --version`** (or opening Integrations to confirm GitHub) saves time compared to repeating failing clone or sync steps.

- **Documentation as you go**  
  Keeping a **`screenshots`** folder and a short written log makes it easier to hand off the setup story to reviewers (as in this README).

---

## Reflection: Troubleshooting and Self-Learning

Two themes stood out: **separating symptoms from root causes**, and **using the smallest check that proves progress**. A red error in the terminal (“git not recognized”) had a clear fix once framed as “Git not installed or not on PATH,” whereas the GitHub rate-limit message pointed to **external capacity**, where patience and retry were more appropriate than changing passwords or reinstalling the editor. That distinction—**local toolchain vs. remote service behavior**—is a habit worth keeping for later assignments and production work.

---

## Repository

- **Remote:** [https://github.com/Shaikh-Javeriya/100hires-ai-workflow-setup](https://github.com/Shaikh-Javeriya/100hires-ai-workflow-setup)  
- **Clone:**

  ```bash
  git clone https://github.com/Shaikh-Javeriya/100hires-ai-workflow-setup.git
  ```

---

*Prepared as setup documentation for the 100Hires AI workflow assignment.*
