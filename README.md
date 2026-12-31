# Digest AI (digestai.news)

**[Digest AI](https://digestai.news) cuts through the AI noise.** It reads about 90 sources every
20 minutes, merges the outlets that report the same news into one story, and links every source,
so you read each story once and can check it against the original reporting. Free, no account.

<!-- today-in-ai:start -->
## Today in AI, 31 December 2026

The stories that matter today, each merged from every outlet that reported it. Read them with all their sources at **[digestai.news/today](https://digestai.news/today)**.

1. [Anthropic may accept slower model development to prioritize security, Amodei says](https://digestai.news/story/anthropic-may-accept-slower-model-development-to-prioritize-security-a) (5 sources)
2. [NSA names four cryptographic algorithms vulnerable to AI-assisted discoveries, urges faster shift to post-quantum standards](https://digestai.news/story/nsa-identifies-cryptographic-algorithms-vulnerable-to-ai-assisted-atta) (3 sources)
3. [SpaceX reportedly trained Grok on Claude outputs, causing stock dip](https://digestai.news/story/elon-musk-s-spacex-cut-off-from-anthropic-s-claude-over-misuse-claims) (17 sources)
4. [No Claude license hits 25,000 GitHub stars in 10 days before updating](https://digestai.news/story/no-claude-license-hits-25-000-github-stars-in-10-days-before-updating) (1 source)
5. [Synthesys releases free Pulse desktop app for AI video editing](https://digestai.news/story/synthesys-releases-free-pulse-desktop-app-for-ai-video-editing) (1 source)

More: [AI at Work](https://digestai.news/work) · [Model releases](https://digestai.news/models) · [Funding](https://digestai.news/funding) · [Daily audio briefing](https://digestai.news/listen)
<!-- today-in-ai:end -->

## How it is built

An AI news desk that runs on free tiers: a scheduled Python pipeline gathers, extracts,
enriches, clusters and ranks AI news, and a static Astro site publishes it on GitHub Pages.

```
pipeline/   Python ingestion pipeline (GitHub Actions, every 20 minutes)
site/       Astro static site (week 2)
supabase/   SQL to run once in the Supabase project (indexes, row security, editor views)
```

## Pipeline steps

| step    | what it does                                                                   |
|---------|--------------------------------------------------------------------------------|
| fetch   | pulls new links from `pipeline/digest/sources.yaml` (RSS, Hacker News, Reddit)  |
| extract | fetches each page and extracts the article body (JSON-LD, trafilatura, readability) with boilerplate scrubbing and validation |
| gate    | English only, AI relevance score, spam and press-release filters, date sanity, duplicate titles |
| enrich  | one Gemini Flash call per article (Ollama Cloud, then Groq, then Cloudflare Workers AI on its free daily neurons, then OpenRouter's free models, then Mistral's Ministral 8B under a $9 monthly spend cap, then a local model as fallbacks): headline, digest, key points, why it matters, category, entities, importance, and a practical AI at Work card when a small team can act on it. The waiting articles are ranked first, so the strongest provider reads the ones most likely to lead a story (a company's own announcement, a high-weight source, a continuation of a front-page story, the focus category, what the web is reacting to); every answer is then checked against its article (`checks.py`) and a figure or a name the article does not contain is asked about again or taken out |
| cluster | local sentence embeddings group articles covering the same event into one story |
| threads | groups stories about the same saga over 14 days into developing threads ("the story so far") |
| pulse   | summarises the top Hacker News comments on well-discussed stories (LLM, budgeted) |
| discuss | finds the Hacker News thread for articles that arrived via feeds (Algolia API) |
| rank    | learns from reader events which articles perform, predicts for new ones, scores stories, adjusts source weights, spins up discovery feeds for hot topics |
| upgrade | rewrites the digest of a story that turned out to matter (several independent sources, a high score, or readers engaging with it) with OpenRouter's free Nemotron 3 Ultra for the day's few most important stories and Cloudflare Workers AI (Nemotron 3 120B, on its free daily neurons) for the rest first, then the strongest provider that is ahead of its daily pace, with Mistral as a last resort for multi-source digests only, and writes it from the best three or four sources together where the story has them, so it says what the sources agree on and where they differ. Bounded per run and per day, never twice for the same material, and it never touches a story's dates |
| export  | writes `site/src/data/*.json` for the site build, including the daily briefing selection and the AI at Work section (`work.json`, `work-briefing.json`) |
| push    | sends one breaking story per run (three a day at most) to browsers that turned on alerts, via Web Push with our own VAPID keys; prunes dead subscriptions |
| topics  | writes model-authored introductions for topic hubs (companies, models, people) |
| intros  | writes introductions for weekly recaps, the model and funding trackers and the AI at Work tool directory |
| images  | renders a 1200×630 share card per story into `site/public/og/` |
| audio   | reads two shows aloud with the same voice (Kokoro on the runner, Piper as fallback, MP3): the briefing once a day (/podcast.xml, /listen) and the AI at Work week once a week, on Monday, from what the export already wrote (/work/podcast.xml, a player on /work). Synthesis is resumable and both shows share one time budget, the briefing first, so a long episode is finished by the next run and the run is never delayed |
| newsletter | builds the daily briefing email and sends it through Kit once a day at `NEWSLETTER_HOUR_UTC` |

## Local run

```bash
python -m venv .venv
.venv/Scripts/pip install -r pipeline/requirements.txt      # Windows
cd pipeline && ../.venv/Scripts/python -m digest.run all
```

Without any keys it runs end to end against a local SQLite file (`pipeline/data/digest.db`)
using heuristic summaries. Add a `.env` at the repo root to use the real services:

```
DATABASE_URL=postgresql://...        # Supabase > Project Settings > Database > connection string (session mode)
GEMINI_API_KEY=...                   # https://aistudio.google.com/apikey (free tier)
GROQ_API_KEY=...                     # https://console.groq.com/keys (free tier, fallback)
MISTRAL_API_KEY=...                  # https://console.mistral.ai (Free plan, $10/month; capped at MISTRAL_MONTHLY_CAP_USD=9)
CLOUDFLARE_ACCOUNT_ID=...            # Workers AI (free plan, 10,000 neurons/day; capped at CLOUDFLARE_DAILY_NEURONS=9000)
CLOUDFLARE_AI_TOKEN=...
OPENROUTER_API_KEY=...               # https://openrouter.ai (free ":free" models only, 50 requests/day; capped at OPENROUTER_DAILY_REQUESTS=45)
```

Test extraction on one URL:

```bash
cd pipeline && ../.venv/Scripts/python tests/run_harness.py --url https://example.com/article
```

Run the tests as CI does (`.github/workflows/postgres-tests.yml`). The runner finds every
`tests/test_*.py` itself, so a new test file needs no list entry anywhere:

```bash
cd pipeline && ../.venv/Scripts/python tests/run_all.py --group python
# The built-site checks, on made-up test data instead of a real export
# (--force replaces what is in site/src/data):
../.venv/Scripts/python tests/site_fixture.py --force
(cd ../site && npm run build) && ../.venv/Scripts/python tests/run_all.py --group site --strict
```

## Site

```bash
cd site && npm install
npm run build        # reads site/src/data/*.json written by the pipeline's export step
npm run preview      # http://localhost:4321
```

Pages: front page, `/today`, `/story/<slug>` (digest, key points, why it matters, community pulse,
the story so far, credited full text, coverage and discussion), `/thread/<slug>` and `/threads`
(developing stories with timelines), `/models` and `/funding` (trackers extracted from the news),
`/week/<iso-week>` (weekly recap), `/river` (five days of headlines), `/category/<key>`,
`/topic/<entity>`, `/daily/<date>`, `/saved`, `/search` (Pagefind, static), `/rss.xml`,
`/work` (AI at Work: practical AI for marketing, customers and small-business admin, with its own
briefing, sub-menu and accent), `/work/tools` (tool directory), `/work/week/<iso-week>` (playbook),
`/work/rss.xml`, `/work/podcast.xml` (the section's own weekly podcast),
`/news-sitemap.xml` (Google News, last 48 h), `/sitemap-index.xml`, `/about`, `/sources`.

LLM usage is paced: a daily budget per provider (`GEMINI_DAILY_BUDGET`, default 1,200 of the
1,500 free requests) is spread over the day's runs; unused allowance rolls forward within the
day, and a quota error stops calls until the next day.

Reader events (view, dwell, click to source, share, save, follow) are posted to the Supabase `events` table when
`PUBLIC_SUPABASE_URL` and `PUBLIC_SUPABASE_ANON_KEY` are set at build time; `rank.py` learns from them.

Retention features, all without accounts (browser storage): `/today` briefing, Follow on topic and
category pages feeding a "Your topics" strip on the front page, "new since your last visit" badges,
Save to `/saved`, share buttons, live timestamps, Hacker News and Reddit discussion links, coverage bar
by source type with a "primary source" badge, Giscus comments (when `PUBLIC_GISCUS_*` are set),
per-story share images.

## Production setup (once)

1. Create a free Supabase project. Put its Postgres connection string in the `DATABASE_URL`
   repository secret. Run the pipeline once, then run `supabase/schema.sql` in the SQL editor.
2. Create a Gemini API key (AI Studio) and a Groq key. Add both as repository secrets.
3. Make the repository public so GitHub Actions minutes are unlimited, and enable the
   `Ingest and publish` workflow.
4. Add Cloudflare Pages deploy secrets (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`).
5. Newsletter: create a Kit account, a form, and a v4 API key. Secret `KIT_API_KEY`; repository
   variables `PUBLIC_KIT_FORM_URL` and optionally `NEWSLETTER_HOUR_UTC`.
6. Comments: enable Discussions on the repo, install the giscus app, and set the four
   `PUBLIC_GISCUS_*` repository variables from https://giscus.app.
7. Site events: repository secrets `PUBLIC_SUPABASE_URL` and `PUBLIC_SUPABASE_ANON_KEY`
   (the anon key is public by design; `supabase/schema.sql` restricts it to inserting events).

## Admin dashboard

`https://digestai.news/admin` (not indexed, not in the sitemap). Built from `admin.json`, which the
pipeline writes on every run: last-run health, the article funnel per day, who wrote the summaries,
model calls against budgets, run durations, category mix, source performance (7-day fetched /
published / discussed on the web, weight, learned performance, errors), top stories by feed
score, recent runs step by step, and reader engagement once Supabase records events.

Actions on the page (run the pipeline now, pin, unpublish) commit through GitHub's API and need a
personal token with `repo` and `workflow` scopes, stored only in that browser. Pin and unpublish
edit `pipeline/digest/moderation.yaml`; the next run applies them.

## How ranking learns

`rank.py` scores every story from two signal families. External popularity: Hacker News points,
Reddit score, Mastodon trending shares, number of outlets covering the story, whether the primary
source is in it, and how fast that popularity arrived. Internal engagement: views, time on page,
clicks to source, saves, follows and shares from the events table. A ridge regression from
[story embedding + those features] predicts how new stories will do; it trains on reader
engagement when there is enough of it and on web popularity until then. Source weights drift
toward sources whose stories perform, and the hottest entities become temporary search feeds.

## Editorial control

Supabase Studio is the admin panel. `live_stories` shows what is on the site in site order.
`update stories set status='unpublished' where id=...` removes a story on the next build;
`pinned=true` keeps it on the front page.
