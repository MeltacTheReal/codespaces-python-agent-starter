# codespaces-python-agent-starter
Template for using Codespaces with Python and Cline extension for Agentic Coding

# 🐍 Welcome to Your Python & AI Coding Workspace!

Everything you need is already set up in your browser—no downloads or installations required.

## Step 1: Run Your First Python Script (30 Seconds)
1. In the file list on the left, click **`main.py`**.
2. Click the **▶ Play button** in the top-right corner of the editor window.
3. Look at the bottom panel (the Terminal)—you should see your first Python output appear!

---

## Step 2: Connect Your AI Coding Agent (2 Minutes)
On the far-left vertical toolbar, click the **Cline robot icon** 🤖 to open your AI coding assistant. To power the agent, choose **Option A (Free)** or **Option B (Your Own Account)**:

### Option A: Free AI Setup with OpenRouter (No Credit Card Needed)
OpenRouter gives you free access to powerful coding models (up to 50 free requests/day) without requiring payment details.
1. Go to [openrouter.ai](https://openrouter.ai/) and sign in with your Google or GitHub account.
2. Go to [openrouter.ai/keys](https://openrouter.ai/keys), click **Create Key**, give it any name (e.g., `Python Class`), and **copy the key** (`sk-or-...`).
3. Back in this editor, open **Cline** 🤖 on the left sidebar (click the **⚙ Settings gear** if you don't see the setup screen):
   - **API Provider:** Select **`OpenRouter`**
   - **OpenRouter API Key:** Paste your copied key
   - **Model:** Search for **`openrouter/free`** (automatically picks an available free model that supports coding tools) or pick any model ending in **`:free`** (such as `z-ai/glm-5.3:free` or `nvidia/nemotron-3-ultra-550b-a55b:free`)
4. Click **Done** (or **Save**).

### Option B: Use Your Own OpenAI or Anthropic Account
*Note: Standard ChatGPT Plus or Claude Pro web subscriptions do not include API keys. Use this option only if you have an API key from [https://openai.com](https://openai.com) or [https://anthropic.com](https://anthropic.com).*
1. In **Cline** 🤖 settings (⚙), change **API Provider** to **OpenAI** or **Anthropic**.
2. Paste your API key and select your preferred model (e.g., `gpt-4o-mini` or `claude-sonnet-4-5`).
3. Click **Done**.

---

## Step 3: Build Something with Plain English!
In the Cline chat box on the left, try typing a goal like:
> *"Write a simple number guessing game in `main.py` and run it for me so I can play."*

When Cline asks for permission to edit `main.py` or run a command in the terminal, click **Approve** (or **Save**) and watch your program come to life!

---

## 💡 Quick Tips
- **Closing your browser:** Your work saves automatically. To return later, go to [https://github.com](https://github.com) and click your workspace.
- **Free tier limit:** OpenRouter's free models allow up to 20 requests/minute and 50 requests/day—plenty for a class session, though you may occasionally need to wait a few seconds if a free model is busy.

