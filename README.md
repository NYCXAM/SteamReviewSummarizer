# Steam Review Summarizer

Find recurring praise and complaints in a Steam game's reviews, then follow each finding back to the reviews it cites. The results separate recent player reception from older reviews when Steam provides comparable counts.

**[Try the live app](https://steamreviewsummarizer.maxcai.dev/?ref=github)** · [Portfolio write-up](https://maxcai.dev/?ref=github)

Start with **Portal 2**, or enter a game name, Steam app ID, or store link.

## How an analysis works

1. **Resolve the game.** Search Steam by title or use an app ID directly.
2. **Queue the work.** Express returns a stable `/games/<app-id>` URL as soon as the analysis is queued. Concurrent requests for the same game share one job instead of repeating the same API calls.
3. **Build the result.** The worker samples and deduplicates recent and helpful reviews, then uses structured model output to extract themes with review references. A separate comparison uses Steam's date-filtered review counts and is omitted when those counts are missing or inconsistent.
4. **Reuse and refresh.** MongoDB persists jobs and completed analyses. Results remain available at the same URL and become eligible for refresh after 24 hours. Unfinished jobs can resume after a service restart.

The summary reflects a **sample**, not every Steam review. Source links let readers check the evidence for a finding.

Co-built by **Arthur You and Max Cai**. Stack: Node.js, Express, MongoDB, Steam APIs, OpenAI API, Docker Compose, and Caddy.

## Run locally

Use Node.js 24. Copy `.env.example` to `.env` and set
`MONGO_CONNECTION_STRING` and `OPENAI_API_KEY`. Existing deployments can
continue to use the `OPENAI_API` variable. If you set `OPENAI_MODEL`, use a
model that supports Chat Completions Structured Outputs. The default is
`gpt-6-luna`. Replace any `OPENAI_MODEL=gpt-4.1-nano` entry in an older `.env`
file because that model has been retired.

```sh
npm ci
npm start
```

Open http://localhost:3000. The server also honors `HOST` and `PORT` when
running directly. The MongoDB user needs read/write and index creation
permissions in `MainDB`. Older results remain readable from `GameInfo`.
New jobs and their results live in `AnalysisJobs`, which the app initializes
on startup.

## Deploy to a VPS

Install Docker Engine and the Compose plugin on the VPS. Point your
domain's A record (and AAAA record, if using IPv6) at the VPS. Allow incoming
TCP ports 80 and 443, and optionally UDP 443 for HTTP/3. For MongoDB Atlas,
allow the VPS's outbound IP in your project's IP access list. Compose
expects ports 80 and 443 to be available on the host.

```sh
cp .env.example .env
chmod 600 .env
```

Edit `.env` with your MongoDB URI, OpenAI key, and public hostname in
`SITE_ADDRESS` (for example, `reviews.example.com`). Use the host's
existing MongoDB service or a managed instance reachable from the app
container. If a value contains a literal dollar sign, single-quote it
in the Compose `.env` file. Then run:

```sh
docker compose config --quiet
docker compose up --build -d
docker compose ps
docker compose logs --tail=50 app caddy
curl -fsS https://reviews.example.com/healthz
```

Caddy obtains and renews HTTPS certificates. The Node server is reachable
only on the Compose network. The health endpoint checks HTTP and MongoDB
connectivity. Search for a game that isn't already cached, select it, and
open its result link in a second tab to verify Steam, OpenAI, and the queue.
Re-run `docker compose up --build -d` after an update.

Run a single app instance per database. It owns the queue and resumes
unfinished jobs after a restart. Queue capacity is 30 waiting jobs, with
up to three active jobs and `ANALYSES_PER_MINUTE` starts per minute.
Concurrent requests for the same game share one job. Completed analyses
can be read at their links and become eligible for refresh after 24 hours.
For a public deployment, set an appropriate project spending alert or
usage limit with your model provider.

The bundled legacy `node_modules` tree is excluded from Docker builds.
The image installs locked dependencies with `npm ci`.
