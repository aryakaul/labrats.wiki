# Your first digest

You've installed `labrats` and picked an engine. Time to make it read
some papers.

---

## Step 1 — Launch the web UI

In your Terminal / PowerShell:

```bash
labrats serve
```

Your browser opens to `http://localhost:8485`. Leave the Terminal
window running in the background — closing it shuts down labrats.

---

## Step 2 — (Cloud users only) Add your API key

If you're using a cloud model (OpenAI, Anthropic, Google):

1. Click **Settings** in the sidebar.
2. Open the **Models** tab.
3. Expand **API keys** and paste your key into the matching slot.
4. Set **Default model** to a model your provider supports
   (e.g. `gpt-4o-mini`, `claude-haiku-4-5`, `gemini-2.5-flash`).
5. Click **Save**.

> ℹ️ Using a local model? Skip this step — see
> [Local LLM Setup](Local-LLM-Setup) instead.

> 🔒 Keys are saved to `~/.config/labrats/settings.yaml` do
> NOT SHARE THIS ONLINE OR PUBLICLY.

---

## Step 3 — Pick or create a profile

A **profile** is a topic you care about. labrats ships with a few
example profiles (CRISPR & Gene Editing, Neuroscience & Cognition,
AI / ML Research, Computational Biology). Pick one that's close to
your interests, or make a new one.

To create a new profile:

1. Click **Settings** → **Profiles** tab.
2. Click **New profile**.
3. Fill in:
   - **Name** — anything, e.g. "Cell-free synthetic biology".
   - **Keywords** — terms that should appear in titles or abstracts
     (e.g. `cell-free`, `TX-TL`, `in vitro transcription`).
   - **Categories** — tick the bioRxiv / arXiv categories that
     match your field.
   - **Purpose** — a sentence or two in your own voice describing
     what's interesting to you and what's not. The labrats read
     this and adjust their reading and scores.
   - **Max papers** — how many to evaluate per run. Start small
     (`5`) until you see what you get.
   - **Personas** — tick which labrats should read this profile.
4. Click **Save**.

> 💡 **Don't sweat the keyword list.** You can edit it any time. The
> "Purpose" field is what most strongly shapes how the labrats read.

---

## Step 4 — Press Run

Top-right corner of the UI: a big **Run** button.

Click it.

A progress bar appears. labrats will:

1. **Scrape** new preprints from bioRxiv and arXiv that match your
   profile.
2. **Read** each one with each labrat in parallel.
3. **Score and rank** them.

Cards appear in the feed as they finish — you don't have to wait for
the whole run.

You can leave the page and come back later. If labrats is still
running when you return, the progress bar reconnects.

---

## Step 5 — Read the cards

Each card shows:

- **The paper title** and authors.
- **A team headline score** — average across all labrats.
- **A "disputed" flag** — if the labrats disagreed sharply on any
  axis. 
- **A button per labrat.** Click one to see that labrat's score
  breakdown, written take, and the model they used.

You can:

- **Sort** by score or date (toggle ascending / descending by
  clicking again).
- **Click the title** to open the full paper on bioRxiv / arXiv.
- **Switch tabs** between the original abstract and labrats'
  AI-generated summary.

---

## Step 6 — Tomorrow

The next day, just `labrats serve` again and press **Run** — labrats
remembers what it's already seen and only fetches new preprints.

You can also turn on **auto-run**:
"auto : N hours" to the left of the Run button. As long as `labrats` is
running it will automatically trigger a run if the last one was more than N hours ago.

For truly hands-off operation (running while your laptop is closed),
schedule `labrats run` via cron / launchd / Task Scheduler.

---

## What now?

- Edit the **labrats** themselves: Settings → Personas. You can
  rewrite their personalities, change which fields they score, or
  add your own.
- **Give a custom labrat a face.** Drop a PNG into
  `~/.config/labrats/personas/` named after the persona's name
  (e.g. `the_translator.png` for "The Translator"). It'll show up
  in the persona panel automatically. You can also use this to
  override the bundled images.
- Make several profiles for different parts that interest you.

---

## Trouble?

See **[Troubleshooting](Troubleshooting)**.
