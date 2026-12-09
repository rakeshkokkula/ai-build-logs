[← All guides](../)

# Free Qwen 3.6 Coder API on Kaggle 🔥

**API limit malli exceed ayindha? Mee own free AI API idhigo.**

This notebook turns Kaggle's **free GPUs** (2 × T4) into a private AI API with your own URL and API key.
It runs **Qwen 3.6 Coder (35B)**, and you can use it in:

- **Claude Code**
- Your own apps (Python, JS, anything)
- Any app with an **"OpenAI compatible"** option

No credit card. No coding. Just **Run All**. ⏱️ Setup takes about 15–20 minutes the first time.

---

## What you need
- A free [Kaggle](https://www.kaggle.com) account
- A phone number to verify that account (one time only)
- The notebook: [`Free-Qwen-API-Kaggle.ipynb`](Free-Qwen-API-Kaggle.ipynb)

---

## Step 1: Verify your phone (one time only)
Kaggle → your profile picture → **Settings** → **Phone verification**.

> Without this, the **GPU** and **Internet** options won't appear.

## Step 2: Import the notebook
1. On Kaggle, click **Create → New Notebook**
2. Menu **File → Import Notebook**, then upload `Free-Qwen-API-Kaggle.ipynb`

<!-- If you publish the notebook on Kaggle, replace the two lines above with:
     "Open <KAGGLE NOTEBOOK LINK> and click Copy & Edit" -->

## Step 3: Check 2 settings
In the right-side panel → **Session options**:

| Setting | Set it to |
|---|---|
| **Accelerator** | `GPU T4 x2` (not P100) |
| **Internet** | `On` |

## Step 4: Run All ▶️
Click **Run All** at the top, then wait. The model download (~24 GB) is the slow part.
It happens on **Kaggle's server**, not your laptop, so it won't use your data. 😄

## Step 5: Copy your details
At the bottom you'll see:

```
✅ YOUR API IS READY
API URL (Base URL) : https://something.trycloudflare.com/v1
API KEY            : sk-xxxxxxxxxxxx
MODEL NAME         : qwen-coder
```

**Keep the Kaggle tab open.** If the notebook stops, your API stops.

---

## Use it in Claude Code
The notebook prints a ready-made command for **Windows (PowerShell)** and **Mac / Linux**.
Open a **new** terminal, paste it, and press Enter. Claude Code then starts using your Qwen server.

> If Claude Code warns that you're also logged in, type `/logout` once, then run the command again.

## Use it in your own code (Python)
```python
from openai import OpenAI

client = OpenAI(base_url="YOUR_API_URL", api_key="YOUR_API_KEY")
reply = client.chat.completions.create(
    model="qwen-coder",
    messages=[{"role": "user", "content": "Hi!"}],
)
print(reply.choices[0].message.content)
```

## Use it in other apps
Find the **"OpenAI compatible"** option and paste the **API URL**, **API KEY** and model name `qwen-coder`.

---

## ⚠️ Good to know
- **Free GPU hours:** Kaggle gives about **30 hours per week**. They count while the notebook is running, even if you aren't using it. **Stop the notebook when you're done.**
- **One session lasts at most 12 hours.** After that, Run All again.
- **You get a new URL and key every run.** Update them in your apps each time.
- **Never share your key.** Anyone who has it can use your GPU hours.
- **Use it for personal use and testing**, not for a real product with real users. Follow Kaggle's rules, because Kaggle can stop sessions it thinks are misuse.
- **Speed:** it's slower than paid APIs, but good enough for learning, side projects and testing.

---

## Something went wrong?

| What you see | What to do |
|---|---|
| ❌ in **Step 0** | Check Accelerator = `GPU T4 x2` and Internet = `On`, then Run All again |
| No GPU / Internet option | Verify your phone number first (Step 1 of this guide) |
| ⚠️ *"Part of the model is on the CPU"* in **Step 3** | In the SETTINGS cell set `CONTEXT = 32768`, then **Run → Restart & clear cell outputs → Run All** |
| ❌ in **Step 5** (public link) | The free link service was busy. Click that cell and press ▶ again |
| *"Public link down"* in KEEP-ALIVE | Run the Step 5 cell and the Step 6 cell again (you'll get a new URL) |
| Anything else | **Run → Restart & clear cell outputs**, then **Run All** |

---

[← All guides](../)  ·  Made by **[@rkkokkula.dev](https://www.instagram.com/rkkokkula.dev/)**. Telugu lo AI build logs + free tools 🛠️
Did it work? Comment on the reel, and follow for more free AI tools! 🙌
