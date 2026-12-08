# Storyboard

A storyboard and timeline editor for video projects. Organize clips, images and
audio into nested collections, arrange them on a timeline, preview the cut, and
render it to a video file. The same timelines can be read and edited by an AI
agent through an MCP connector.

The app lives in [`apps/timeline-gstudio001`](apps/timeline-gstudio001). Everything
else in this repo is either a package it is built from, a second app, or tooling.

## What the app does

- **Projects and timelines.** Sign in with a passwordless email link, then open a
  project's timelines. Timelines are saved to Firestore.
- **Nested collections.** Clips live in collections that can hold other
  collections. Drag to reorder or move anything, with undo/redo for every edit.
- **Media.** Upload video, images and audio. Files are stored in Cloudinary;
  Firebase Storage is the fallback when Cloudinary is not configured.
- **Preview.** Scrub and play the timeline in the preview pane, with trims,
  lanes, layers and disabled clips taken into account.
- **Render.** Compile a timeline into a cut list and queue a render. A separate
  render worker (see [Rendering](#rendering)) picks up the job, builds the video
  with ffmpeg, and attaches the finished file back to the timeline.
- **Trash.** Deleted items go to a trash you can restore from. A scheduled sweep
  cleans up uploaded files once their items are gone for good.
- **Agent access (MCP).** `/api/mcp` is a remote MCP server (OAuth or a static
  bearer token) with tools to list projects, read and show a timeline, attach
  and upload media, create collections, move, trim, remove and rename clips, set
  lanes, layers, tags and start times, and start a render and check on it. In
  the browser, the same edits are also exposed as WebMCP tools — see
  [`docs/webmcp-agent-tools.md`](docs/webmcp-agent-tools.md).

## Run locally

**Prerequisites:** Node.js, and ffmpeg on your `PATH` if you want to render.

1. Install dependencies once, at the repo root:

   ```bash
   npm install
   ```

2. Copy [`apps/timeline-gstudio001/.env.example`](apps/timeline-gstudio001/.env.example)
   to `apps/timeline-gstudio001/.env` and fill in:
   - `FIREBASE_WEB_API_KEY`: for email-link sign-in.
   - `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`: the
     Admin SDK, for saved timelines. Or set `GOOGLE_APPLICATION_CREDENTIALS`
     instead.
   - `CLOUDINARY_URL`: for uploaded media. Without it, set
     `FIREBASE_STORAGE_BUCKET`.

   The MCP and cron variables are not needed for local development. The example
   file explains each one.

3. Start the app on http://localhost:3000:

   ```bash
   npm run dev:frontend
   ```

**Working without Firestore.** Firestore's free tier allows 50,000 reads a day,
and a day of work on a large project can use that up. Set
`GSTUDIO_FIXTURE_TIMELINES` to serve timelines from a JSON file instead
(development only; writes are kept in memory and lost on restart). Build the file
with `npm run fixture:build` in the app folder.

## Rendering

The app does not render video itself. It queues a job, and a render worker
claims it, assembles the video with ffmpeg and uploads the result. Every
connection the worker makes is outbound, so it can run on your own machine
against a deployed app. A job stays `queued` until a worker is running.

Set the same `RENDER_WORKER_SECRET` in the app's `.env` and in the worker's
environment, then start the worker from `apps/timeline-gstudio001` (PowerShell):

```powershell
$env:RENDER_APP_URL = "http://localhost:3000"
$env:RENDER_WORKER_SECRET = "<same value as the app's>"
node scripts/render-worker/index.mjs
```

Optional settings: `RENDER_WORKER_ID`, `RENDER_PROVIDER_ID` (default `local`)
and `RENDER_POLL_SECONDS` (default 10).

## Repo layout

npm workspaces monorepo.

| Path | What it is |
| --- | --- |
| `apps/timeline-gstudio001` | **The Storyboard app** (Next.js). |
| `apps/media-monster` | A second, smaller Next.js app for browsing media (port 3001). |
| `apps/storybook` | Storybook for the shared UI components (port 6006). |
| `packages/timeline-model` | The stored timeline model: document and clip types and pure functions. No dependencies. |
| `packages/collections-core` | The drag-and-drop collections engine: graph, commands, patches, history. No React. |
| `packages/timeline-domain` | Converts between a timeline document and a collections graph. |
| `packages/nested-collections` | A standalone typed engine for nested collections. |
| `packages/timeline-widget` | The timeline view shown inside MCP clients, built as one self-contained HTML file. |
| `packages/ui` | Shared React UI components, including the dnd-collections bindings. |
| `docs/` | Architecture notes: the graph model, asset providers, the details bar, WebMCP tools. |

## Common commands

Run these from the repo root unless noted.

| Task | Command |
| --- | --- |
| Run the Storyboard app | `npm run dev:frontend` |
| Run Media Monster | `npm run dev:media-monster` |
| Run Storybook | `npm run storybook` |
| App tests | `npx vitest run` in `apps/timeline-gstudio001` |
| App end-to-end tests (Playwright) | `npx playwright test --project=graph-view` in `apps/timeline-gstudio001` |
| Lint the app | `npm run lint` in `apps/timeline-gstudio001` |
| Typecheck the packages | `npm run typecheck:packages` |
| Find unused UI / app modules | `npm run audit:ui`, `npm run audit:app` |

See [`CLAUDE.md`](CLAUDE.md) for the full command list, the testing strategy and
the architecture rules.

## Deployment

The app deploys to Vercel. Production needs the Firebase and Cloudinary
variables above, plus the `MCP_*` variables for the agent connector and
`CRON_SECRET` for the trash sweep (its schedule is in
[`apps/timeline-gstudio001/vercel.json`](apps/timeline-gstudio001/vercel.json)).
