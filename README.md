# scrapaud

```
   ____   ____ ____      _    ____   _   _   _ ____
  / ___| / ___|  _ \    / \  |  _ \ / \ | | | |  _ \
  \___ \| |   | |_) |  / _ \ | |_) / _ \| | | | | | |
   ___) | |___|  _ <  / ___ \|  __/ ___ \ |_| | |_| |
  |____/ \____|_| \_\/_/   \_\_| /_/   \_\___/|____/
```

**Multi-engine search and scraping of pages, text lists, wordlists, pastes
and `.onion` services, in a single Python file.**

- Python **3.11+**, **no dependency** to install.
- A single script (`scrapaud.py`), its tests (`test_scrapaud.py`), a config
  template.
- Built for **public data**: see [Responsible use](#responsible-use).

![Demo: a search, then extracting a page's headings](docs/demo.gif)

---

## What it does

| Area | Detail |
|---|---|
| **Search** | 14 engines (SearXNG, Bing, DuckDuckGo, Wikipedia, GitHub, GitLab, Hacker News, Stack Exchange, Archive.org, Wayback Machine, crt.sh, arXiv, OpenAlex, Ahmia); results **merged and ranked** (RRF), deduped, cached |
| **Categories** | images, news, videos, science, files… and time range (`--since day/week/month/year`) via a SearXNG instance |
| **Scraping** | links, lists, tables, images, emails, headings, text; crawling (`--depth`), same-domain by default; sitemaps; RSS/Atom feeds |
| **Documents** | PDF (via `pdftotext`), Word, Excel, PowerPoint, OpenDocument |
| **Wordlists** | automatic `.txt` extraction (`--wordlist`), frequency sort, FR/EN/DE/ES/IT stopwords with language detection, live dashboard |
| **Text lists** | one entry per line from a URL, a file, or stdin (`--textlist`), filters `--as ips/domains/emails/urls/hashes…` |
| **Pastes** | 25 supported paste sites, pastebin archive, public GitHub gists, monitoring (`--watch`), one file per paste (`--paste-dir`) |
| **Tor / `.onion`** | built-in SOCKS5 client, Tor-side DNS resolution; onion search via Ahmia |
| **Dynamic sites** | headless Chromium JavaScript rendering (`--render`) |
| **Interface** | interactive keyboard selection (`-i`), diagnostics (`--doctor`), bash autocompletion, `.json .csv .md .html .txt` outputs |

## Installation

```sh
git clone https://forgejo.london.li/London088/scrapaud.git
cd scrapaud
chmod +x scrapaud.py
ln -s "$PWD/scrapaud.py" ~/.local/bin/scrapaud     # optional: a "scrapaud" command everywhere
scrapaud --doctor                                   # checks the install
```

Optional, auto-detected if present:

| Tool | Used for |
|---|---|
| `pdftotext` (`poppler-utils` package) | reading PDFs |
| Chromium or Chrome | `--render` (JavaScript-built pages) |
| Tor (SOCKS5 on `127.0.0.1:9050`) | `.onion`, `--tor` |
| A [SearXNG](https://github.com/searxng/searxng) instance | better search, categories; see below |

Bash autocompletion: `scrapaud --completion bash > ~/.local/share/bash-completion/completions/scrapaud`

## Quick start

```sh
scrapaud -q "raspberry pi" -e all -n 10                    # all engines, merged results
scrapaud -q "raspberry pi" -i                              # tick results with the keyboard
scrapaud -q "cat" --category images --since week           # recent images (SearXNG)
scrapaud -q "annual report" --filetype pdf --follow -x items    # read the content of found PDFs
scrapaud --textlist -q "wordlist subdomains" --filetype txt -n 5 --sort -o words.txt
scrapaud --wordlist -u https://example.com --depth 1 --wl-stopwords auto
scrapaud --sitemap -u https://example.com --urls-only      # every URL in the sitemap
scrapaud -u https://example.com/feed.xml                   # RSS / Atom
scrapaud --pastebin --grep "keyword" --paste-dir            # filtered pastes, saved as files
scrapaud -u http://xxxx.onion --textlist                   # .onion service via Tor
scrapaud -u https://example.com/app --render                # dynamic (JavaScript) page
```

The **result** goes to stdout (pipeable), **progress** to stderr:
`scrapaud --sitemap -u … --urls-only | scrapaud -f - --textlist`. Every
option: `scrapaud -h`.

### Main options

| Option | Role |
|---|---|
| `-q` / `-Q file` | search(es); `-e` picks engines (`auto`, `all`, or a list), `-p` pages, `-n` limit |
| `-u` / `-f file` | URL(s) to read; `-f -` reads URLs from stdin |
| `--follow`, `--depth N`, `--max-pages N` | read results, crawl |
| `-x links,items,tables,images,emails,headings,text` | what to extract; `--main` = main content only |
| `--grep`, `--exclude`, `--ext`, `--domain`, `--not-domain` | filters |
| `--textlist`, `--wordlist`, `--pastes`, `--pastebin`, `--gists` | specialized modes |
| `-i` / `--plain` | interactive selection (curses) or numbered list |
| `-o file`, `--json`, `--urls-only`, `--quiet` | outputs |
| `--render`, `--tor`, `--proxy`, `--cookie`, `-H` | network and sessions |
| `--doctor [--deep]` | install diagnostics (`--deep` mode tests every engine) |

## Security — on by default

- **Cookies and headers** (`--cookie`, `-H`) only ever go to the sites you
  target (`-u`/`-f` or `--cookie-domain`) — never to search engines — and
  are stripped on a redirect to another domain. Pages fetched with a
  session are **never cached**.
- **Secrets off the command line**: `--cookie @file`, `-H @file`, or the
  `SCRAPAUD_COOKIE` environment variable (avoids `ps` and shell history).
- **Private network blocked** (127.x, 10.x, 192.168.x, 169.254.x,
  CGNAT/Tailscale, IPv6 equivalents) for anything *discovered* (results,
  links, redirects), including via `--render` (local filtering proxy),
  `--proxy` and Tor. Targets you type yourself stay allowed;
  `--allow-private` / `--allow-host` to open it up.
- **Politeness**: `--delay` pause (0.5s) **per site**, even in parallel;
  `robots.txt` honored for discovered pages (`--robots` / `--no-robots` to
  force it).
- **Safe exports**: spreadsheet formulas neutralized in CSV, Markdown/HTML
  escaped, no `javascript:` links.
- **Hostile pages**: HTML analysis at bounded depth (a page with infinite
  nesting won't freeze the tool), downloads and decompression capped.
- **Files created privately**: `700` directories, `600` files for pastes;
  refuses to write if the disk is nearly full.

No automatic captcha solving, **by choice**: if a site blocks you, use a
session you opened by hand (`--cookie`), a proxy, an official API — or give
up.

## Wordlists and pastes

```sh
scrapaud --wordlist -q "cooking" -n 5 --wl-stopwords auto      # -> ~/wordlists/scrapaud/<topic>_<date>/wordlist.txt + manifest.json
scrapaud --pastebin --grep "regex" --paste-dir                  # -> ~/pastes/scrapaud/<site>/<date>/<id>_<title>.txt + index.md
```

- Wordlists: words actually present in the sources, sorted by frequency
  (`--wl-sort`), with `--wl-split` (one file per source), `--wl-lower`,
  `--wl-min`, etc. The tool **never invents or mutates** words.
- Pastes: full text saved, never duplicated, `index.md` with links; with
  no `--paste-dir`, nothing is written to disk.

## SearXNG (optional, recommended)

Mainstream engines often block automated requests. A **local SearXNG**
instance aggregates several engines and avoids these blocks. `scrapaud`
auto-detects it at `http://127.0.0.1:8888`, or with `--searx URL` /
`SCRAPAUD_SEARX`. In its `settings.yml`, enable the JSON format: `search: {
formats: [html, json] }`, and listen on `127.0.0.1` only.

## Configuration

Optional TOML file `~/.config/scrapaud/config.toml` (template:
[`config.example.toml`](config.example.toml)) — keys are option names
without `--`; the command line takes precedence.
Environment variables: `SCRAPAUD_SEARX`, `SCRAPAUD_TOR`, `SCRAPAUD_COOKIE`,
`SCRAPAUD_CONFIG`, `SCRAPAUD_CACHE`, `NO_COLOR`.

## Tests

```sh
python3 -m unittest test_scrapaud        # ≈ 1 minute, offline
```

170 tests, no internet access: local HTTP servers, a fake SOCKS5 server
for Tor, a curses interface driven inside a pseudo-terminal, a real
Chromium for rendering (skipped if absent). Tests that need a missing tool
(`pdftotext`, browser) are skipped.

## Known limitations

- Free engines change or block without notice: DuckDuckGo is intermittent,
  Ahmia, crt.sh and arXiv are sometimes down or rate-limited. `scrapaud
  --doctor --deep` tells you what responds.
- Several paste sites refuse robots (rentry.co, dpaste.org, justpaste.it…)
  or delete their pastes quickly; these are not worked around.
- The heuristics (a page's main content, list/column selection, language
  detection) are estimates and sometimes wrong.
- With `--proxy`, the private-network filter cannot apply to `--render`'s
  browser (a warning flags it).
- Tested on **Linux Mint 22** (Ubuntu 24.04 base). Not tested on macOS or
  Windows.

## Responsible use

`scrapaud` reads **public content**. Follow applicable law, sites' terms
of use, and their rate limits. Do not use it to access systems or data
without authorization, or to collect personal data without a legal basis.
Public pastes and `.onion` services can contain sensitive or illicit data:
the tool does not index illicit marketplaces, and it is the user's
responsibility to act lawfully. The authors disclaim any liability for
misuse.

## License

[MIT](LICENSE).
