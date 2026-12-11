# WordPress comment deletion automaton

A Python script that permanently deletes every pending (held for moderation) comment on a WordPress site through the REST API.

It is meant for clearing a backlog that is too big to handle from the admin screen. I wrote about building it here: [How I automated bulk deletion of pending WordPress comments](https://jamith.com/writing/how-i-automated-bulk-deletion-of-pending-wordpress-comments/).

## What it does

- Fetches pending comments 100 at a time from `/wp-json/wp/v2/comments?status=hold`.
- Deletes them in parallel with a thread pool.
- Deletes with `force=true`, so comments skip the trash and are gone for good.
- Retries failed requests (HTTP 429, 500, 502, 503, 504) up to 3 times with backoff.
- Shows a progress bar per page and prints a summary of deleted and failed comments at the end.
- Keeps going until a fetch of the first page returns no pending comments.

It only touches comments with the `hold` status. Approved, spam and trashed comments are left alone.

## Requirements

- Python 3.9 or newer (`python-dotenv` 1.1 needs 3.9)
- A WordPress site with the REST API enabled
- A user who can moderate comments. WordPress core accepts HTTP Basic auth with an [application password](https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/) (WordPress 5.6+). Your normal login password will not work unless a plugin enables Basic auth.

## Setup

```bash
git clone https://github.com/JamithNimantha/wordpress-automaton.git
cd wordpress-automaton
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Configuration

The script reads three variables from the environment or from a `.env` file in the project folder:

```env
WP_SITE_URL=https://example.com
WP_ADMIN_USER=your-username
WP_ADMIN_PASS=xxxx xxxx xxxx xxxx xxxx xxxx
```

| Variable | What it is |
| --- | --- |
| `WP_SITE_URL` | Site root, without `/wp-json`. A trailing slash is fine. |
| `WP_ADMIN_USER` | WordPress username. |
| `WP_ADMIN_PASS` | Application password for that user. |

If any of them is missing, the script prints a message and exits. Keep `.env` out of version control.

## Usage

```bash
python comment-delete.py
```

Output looks like this:

```
Starting comment deletion process...
Processing page 1: 100%|██████████| 100/100 [01:10<00:00,  1.41it/s]
Processing page 2: 100%|██████████| 100/100 [01:07<00:00,  1.48it/s]

Deletion Process Complete
Total comments successfully processed: 200
Total failed deletions: 0
```

There is no dry run and no confirmation prompt. Take a backup first if you care about any held comment.

## How it works

`WordPressAPI` wraps a `requests.Session` with a connection pool of 100 and a `urllib3` retry policy. For each page of up to 100 held comments, the script picks a thread count from `os.cpu_count()` (between 10 and 50, never more than the number of comments), splits the page into chunks of that size, and hands each chunk to a `ThreadPoolExecutor`. A delete counts as a success on HTTP 200 or 410.

## Known limitations

- Pagination moves forward while comments are being deleted, so later pages skip some comments. The script makes up for it by going back to page 1 when a page comes back empty, so it gets there, just with extra passes.
- A failed fetch is treated the same as an empty page. If the first fetch fails (wrong URL or bad credentials), you get "No pending comments found." after the error message.
- Past the last page, WordPress returns an error, so you will see an "Error fetching comments" line before each restart from page 1.
- Each chunk is processed one comment at a time in its own thread, so real concurrency is the number of chunks per page (on most machines only a few), not the thread count.
- If a whole batch raises an exception, the error handler refers to an undefined `chunk` variable and the script will crash instead of counting the failures.
- There are no tests.
