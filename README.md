# @yuiseki/gyazocli

Gyazo Memory CLI for AI Secretary.

Requires Node.js 22.23.4, 24.22.1, or 26.12.1 or newer within those release
lines. These minimum versions include the October 2026 security fixes.

## Install

```bash
npm i -g @yuiseki/gyazocli
```

## Usage

```bash
gyazo config set token your_personal_gyazo_access_token_here
gyazo sync --days 10
gyazo --help
```

### Shorthands

The first argument may stand on its own when it is unambiguous. A Gyazo
image ID is 32 hex characters, so it can never be mistaken for a path.

```bash
gyazo path/to/image.png                              # same as: gyazo upload path/to/image.png
gyazo 49a008e2f254f513063b6ec4d3082940               # same as: gyazo get 49a008e2f254f513063b6ec4d3082940
gyazo https://gyazo.com/49a008e2f254f513063b6ec4d3082940   # same as above
gyazo https://gyazo.com/collections/21ca16a1023c667a7a437be561a65018  # same as: gyazo collection <id>
```

A collection ID is 32 hex characters just like an image ID, so a bare ID is read
as an image. Only the `/collections/<id>` URL form is unambiguous. When a command
is given the wrong kind of ID it points at the other one.

Subcommand names always win, so `gyazo search` stays `gyazo search` even
if a file of that name exists in the working directory.

### Detail

- `gyazo config set token <token>`: Save your access token
- `gyazo config get token|me`: Show saved token (masked) or `me` profile info
- `gyazo ls` (`gyazo list`): List images (`--date`/`--today`, `--photos`, `--uploaded`, `-H` available; `--photos/--uploaded` can be combined with `--date`/`--today`)
- `gyazo search <query>`: Search images
- `gyazo collection <collection_id|url>` (`col`, `cols`, `collections`): Show a collection and the images in it (`--sort added|created|captured`, `-A`, `-j` available). `--ids` prints just the image IDs, one per line, to pipe into `restore`; with cookies (the default lookup or `--cookies <path>`) it reads the real IDs even for withheld images
- `gyazo get <image_id|url>`: Show image details (`--ocr`, `--objects`, `-j` available). Accepts a bare image ID, a `https://gyazo.com/<id>` permalink, or a `https://i.gyazo.com/<id>.png` URL
- `gyazo apps|domains|tags|locations`: Show rankings
- `gyazo summary`: Show day-by-day weekly summary in Markdown (`##`/`###` headings, image count, apps, domains, tags, locations per day)
- `gyazo stats`: Show weekly summary
- `gyazo stats cached`: Show how many images are in the local cache (`-j` available). Reads no token and hits no network
- `gyazo download`: Fetch the image bodies for the records already in the cache, saving each as `<id>.<ext>` right next to its `<id>.json` (needs cookies: `i.gyazo.com` answers 503 to anyone without one). Where it writes follows `GYAZO_CACHE_DIR`, so `GYAZO_CACHE_DIR=/big/disk/gyazo_data gyazo download` fills that tree. It tries the record's own `url` first (a private image lives under `i.gyazo.com/s/`), then `i.gyazo.com/<id>.<type>`, then the `gyazo.com/<id>/raw` redirect; every candidate 404ing counts the image as gone, and so does a body that Gyazo refuses for a capture that is lost: one that keeps 5xx-ing while its metadata (`gyazo.com/<id>.json`) 404s (Gyazo answers 503, not 404, for the body of a deleted capture), or one that 403s while its metadata answers 403 "suspended" (a capture Gyazo has suspended; its record is still available from the API, its body is not). A 403 or 5xx for a capture whose metadata is fine stays a failure, since that is an expired cookie or an outage. Each body is written to a `.part` file and renamed only when complete (the server's `Content-Length` must match what arrived, and the content type must be an image or video), so it is safe to interrupt, to re-run (images already present are skipped) and to run several at once: the temp file is unique to each attempt, a file another run fetched in the meantime is skipped, a `.part` left by a killed run is cleaned up once it is an hour old, and the report is only ever appended to (one `#` section per run), so a targeted slice such as `--month 2026-07` can run beside a long batch without stopping it. A capture whose record says `has_mp4` may have its body as a gif, as an mp4 only, or both, and its recorded `file_size` (often 0) cannot tell which, so the gif is always tried first and the mp4 is saved as `<id>.mp4` only as the stand-in when every gif URL 404s; `--mp4` also fetches the mp4 of a gif that has one, a derivative that can run to tens of MB each. `--jobs <n>` (default 4), `--max <n>`, `--year <yyyy>` / `--month <yyyy-mm>` to take it in slices, `--dry-run` to count first. 429/5xx are retried with exponential backoff, and 20 failures in a row stop the run (expired cookies); gone and failed images, and any whole body whose size differs from the record's `file_size` (Gyazo serves a different-sized valid file for some PNGs, so it is kept and noted rather than discarded), are listed in `download-report.tsv` in the cache directory as they happen, appended run after run
- `gyazo coverage`: Cache coverage against the account's true counts (from `images_summary`, needs cookies): true vs cached vs `withSize` (how many have `file_size`) vs missing, per year. `--month` breaks it down by month and `--incomplete` shows only rows still missing images, so a backfill can target exactly the months not yet fetched. The listing and search cannot enumerate the whole account, so this is the honest picture of what is still only on Gyazo. `-j` available
- `gyazo stats size`: Total the file size of cached images that have one, and how far that reaches. `file_size` comes in through `gyazo sync --web`; this only reports what is on disk. Reads the size markers (filenames only) when they are built, otherwise reads each record and suggests `gyazo sync --gen-marker`
- `gyazo upload [path]`: Upload an image (uses stdin when path is omitted). Prints the permalink URL alone; use `-j` for the full response
- `gyazo sync`: Sync cache. Detail source: `--web` (gyazo.com/<id>.json, fast, carries `file_size`), `--api` (OAuth API, carries addresses/domains/objects), or `--web-and-api` (both, merged). With cookies the default is `--web`; run `--api` afterwards to fill in what the web source lacks. The passes merge per field and never clobber each other, and a record already complete for a source is skipped (`--cookies <path>` for the web source). `--max-pages` caps the walk (default 10); `--all-pages` lifts the cap to fetch a whole bounded query such as `--query "month:2020-07"`. `--gen-marker` (no network) builds the readdir markers for every cached record so `coverage` and `stats size` run from filenames alone; it is idempotent, and ordinary syncs keep the markers current as they write

Date range notes:
- Default range for `apps|domains|tags|locations|stats` is from 8 days ago to yesterday
- Use `--today` for today only, or `--date <yyyy|yyyy-mm|yyyy-mm-dd>` for a custom range

JSON output:
- `-j, --json` is available for `config get`, `ls`, `get`, `search`, `apps`, `domains`, `tags`, `locations`, `summary`, and `upload`

### Anonymous access

A Gyazo ID is long enough to act as the key to the image, so public images and
collections read fine with no token. An access token, on the other hand, allows
things this CLI does not expose (deleting, for one), so the way to give an agent
read-only access is to give it no token at all.

```bash
gyazo collection <id>               # uses the token if there is one, otherwise reads anonymously
gyazo collection <id> --anonymous   # ignores the token even when one is configured
```

Anonymous reads have limits worth knowing:

- A collection or image set to `only_me` returns 404, indistinguishable from one
  that does not exist. That is deliberate: it keeps the ID from confirming what
  exists.
- An image with `metadata_is_public: false` still returns 200, but `metadata` and
  `created_at` come back `null`, so OCR, EXIF and location are gone. The web
  endpoint withholds these even from the owner's token; `gyazo get` uses
  `api.gyazo.com` for that reason.

Exit codes:
- `0` on success, `1` on a usage error or a failed API call

Environment variables:
- `GYAZO_ACCESS_TOKEN`: access token (takes precedence over the saved config)
- `GYAZO_CACHE_DIR`: cache location
- `GYAZO_API_ORIGIN` / `GYAZO_UPLOAD_ORIGIN` / `GYAZO_WEB_ORIGIN`: override the endpoints (used by the test suite)

## MCP server

`gyazo --mcp-server` runs the CLI as a Model Context Protocol server over
stdio, so an MCP client can search your captures. `--mcp`, `mcp-server` and
`mcp` start the same thing.

```bash
gyazo --mcp-server
```

It needs an access token before it starts, from `gyazo config set token` or
from `GYAZO_ACCESS_TOKEN` in the client's environment. stdout carries only
JSON-RPC; anything meant for a human goes to stderr.

Configured in a client:

```json
{
  "mcpServers": {
    "gyazo": {
      "command": "npx",
      "args": ["-y", "@yuiseki/gyazocli", "--mcp-server"],
      "env": { "GYAZO_ACCESS_TOKEN": "your_access_token" }
    }
  }
}
```

### Query syntax

Bare words match the OCR text, title and description. These operators were
checked against the live API, each with a value that should match, reading the
results back from the detail endpoint to confirm the filter had applied:

| Operator | Matches |
| --- | --- |
| `has:exif` | photographs rather than screenshots |
| `has:location` | captures with coordinates |
| `address:広島`, `address:Hiroshima`, `address:730-0041` | the reverse-geocoded address of a capture with GPS, in any language or case, postal codes included |
| `app:"Gyazo Android"` | the application the capture came from |
| `title:`, `url:`, `desc:` | the page it was captured from |
| `ocr:` | the text in the image |
| `type:png` | the file type |
| `date:2026-08-30`, `date:2026-08`, `date:2026` | the upload date, by day, month or year |
| `since:2026-08-30 until:2026-08-31` | the upload date, as a range |
| `-address:広島` | negation |
| `OR` | alternation; terms are ANDed otherwise |

To narrow to photographs, reach for `has:exif`. The application does not tell
them apart: `app:"Gyazo Android"` includes screenshots and screen recordings
from the same phone, and one page of `app:"Gyazo Android" -has:exif` came back
as 68 gif and 30 png against 2 jpg.

`has:exif` and `has:location` overlap without either containing the other. A
photo taken indoors has EXIF and no coordinates; 86 captures here carry
coordinates without the EXIF flag. `has:exif OR has:location` is the widest
reading of "a photo".

There is no coordinate or radius search. `location:`, `geo:`, `near:`,
`bbox:`, `city:`, `lat:` and the like all return nothing, exactly as an
invented operator does, so search by place with `address:`.

### Tools

- `gyazo_search`: full-text search over your captures. Arguments: `query`
  (required, up to 200 characters), `page` (default 1), `per` (default 20,
  max 100), `include_location`. See the query syntax below.
- `gyazo_image`: metadata for one capture. Argument: `id_or_url` (required),
  which accepts a bare 32-character ID, a `https://gyazo.com/<id>` permalink or
  a direct image URL.
- `gyazo_latest_image`: metadata for the capture uploaded most recently. No
  arguments.
- `gyazo_list`: the captures, newest first, with the same options as
  `gyazo list`: `page`, `limit`, `date`, `today`, `hour`, `photos`, `uploaded`,
  `max_pages`, `use_cache`. No arguments means the most recent page.
- `gyazo_summary`: what a day or a range adds up to, with the same options as
  `gyazo summary`: `date`, `today`, `limit`, `max_pages`, `use_cache`. No
  arguments means the week up to yesterday.
- `gyazo_recent`: what arrived since a moment or since a capture you have
  already seen. Arguments: `minutes`, `since`, `after_image_id`, `limit`,
  `max_pages`. No arguments means the last 30 minutes.
- `gyazo_collection`: a collection and the captures in it. Arguments:
  `id_or_url` (required), `sort` (`added`, `created` or `captured`), `page` and
  `per`. Reports `total_image_count`, `returned_image_count` and `truncated`.
- `gyazo_collections`: the collections, with their IDs, filtered by `query`
  against their names.
- `gyazo_image_content`: the pixels of one capture, as image content.
  Arguments: `id_or_url` (required), `width` (default 1024), `format`
  (`webp` or `jpeg`) and `max_bytes`.

All of them are read-only. Everything except `gyazo_image_content` returns
metadata rather than image bytes: URLs, timestamps, OCR text, title, source
application and page, and location when the capture carries one. URLs, timestamp, OCR text, title, source application and page, and
location when the capture carries one. A capture with a location gets a `location` holding
`latitude`, `longitude`, `country_code` and an address in Japanese and
English, each with its `locality` and `admin1`, plus `altitude_m` and
`heading_deg` where the response carries the raw EXIF, which is the case for
captures read through a collection. `captured_at` is when the shutter was
pressed, as distinct from the upload time in `created_at`.

For the pixels, `gyazo_image_content` returns a width-limited rendition, one
capture at a time. Returning image bytes from the list and search tools is
what made this awkward in practice, so those stay metadata-only.

Tool names and arguments follow
[nota/gyazo-mcp-server](https://github.com/nota/gyazo-mcp-server), so a client
already configured against that server can point at this one instead. Its
`gyazo_upload` is deliberately absent: nothing here can write to your Gyazo
account until there is a reason for it to.

## Triage

Going through captures one at a time, deciding something about each:

```bash
gyazo triage -q "password"
gyazo triage --id <image_id>          # revisit one
```

It prints everything a capture carries as markdown, one heading per field, and
at a terminal asks `Is it safe? [Y/n]` after each. Answers are appended to
`${XDG_STATE_HOME:-~/.local/state}/gyazocli/triage.jsonl`, outside the cache,
and a capture already answered is skipped next time.

Answering `n` sets that capture to `only_me`. The public API takes
`access_policy` at upload and has no endpoint that changes it afterwards, so
this needs gyazo.com cookies, from `GYAZO_COOKIE_FILE` or
`~/.config/gyazo/cookie.json` (a browser export works as-is). Without them it
prints the capture's page URL instead and says nothing was changed, and
`--no-apply` turns the change off entirely.

## Agent skill

`skills/gyazo/` is a skill for coding agents that drive the CLI: what the
commands are, what the search syntax actually accepts, and the judgement calls
that keep a capture from becoming a claim it does not support. It ships in the
npm package.

Install it with [skills](https://github.com/vercel-labs/skills), which reads
`skills/` straight from this repository:

```bash
npx skills add yuiseki/gyazocli
```

That writes the skill to `.agents/skills/gyazo/` in the current project, links
it for whichever agents are present, and records it in `skills-lock.json`.
`--list` shows what a repository offers without installing, `-g` installs for
every project, and `-a claude-code` picks an agent explicitly.

From an installed npm package instead:

```bash
mkdir -p ~/.claude/skills
cp -r "$(npm root -g)/@yuiseki/gyazocli/skills/gyazo" ~/.claude/skills/
```

From a checkout, `npm run skill:install` copies it into `.claude/skills/` here,
and takes a destination for anywhere else:

```bash
npm run skill:install                      # this repository
npm run skill:install ~/.claude/skills     # every project
npm run skill:install ../other/.claude/skills
```

It copies rather than symlinks, so an installed skill survives this repository
moving or going away. The copy under `.claude/skills/` is committed, and a test
fails when it drifts from `skills/`.

## Development

### Build

```bash
npm install
npm run build
```

### Test

```bash
npm test
```

### Release

Push a `v*` tag and Actions stages the package on npm, where a maintainer
approves it with 2FA. See [RELEASE.md](RELEASE.md).

### Link local CLI with npm link

```bash
# from this repository root
npm link

# verify linked command
gyazo --version
```

Unlink when finished:

```bash
npm unlink -g @yuiseki/gyazocli
```

## License

Copyright 2026 yuiseki

Licensed under the [Apache License, Version 2.0](LICENSE).
