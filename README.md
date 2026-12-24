# Team Tracker

A kanban board for small teams, with pages for clients to send files and review designs. Built in vanilla JavaScript with no build step, on a self-hosted Supabase backend.

## What it does

- **Board:** tasks with priorities, comments, attachments and a work-in-progress limit.
- **Teams:** separate boards per team, member invites and a workload view.
- **Standup:** post what you finished, what is next and what is blocked.
- **Git view:** link pull requests to tasks.
- **Client pages:** `client-upload.html` collects files, and `client-review.html` is a design review page opened with a link that expires after 30 days.
- **Alerts:** Telegram and Slack messages.

## Engineering notes

- Saves use compare-and-swap, so two people editing the same task do not silently overwrite each other.
- Unsaved large tasks are kept in the browser and restored if the tab closes early.
- The Supabase key in the source is the public `anon` key, which is meant for browsers. Access control belongs in the database's row-level security policies.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The board |
| `client-upload.html` | Client file upload |
| `client-review.html` | Client design review |

## Run it

Set `SB_URL` and `SB_KEY` in each HTML file to your own Supabase project, then serve the folder with any static server:

```bash
python3 -m http.server 8000
```

The database schema is not included in this repository.
