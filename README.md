# deep_crawler

Standalone native security reconnaissance crawler written in Go. It crawls an
authorized target, extracts endpoints from HTML, JavaScript, source maps and
passive archives, and prints findings as JSON lines.

Warden installs this repository as the `deep-crawler` tool:

```bash
warden tool-install deep-crawler     # builds the pinned release below
warden run deep-crawler https://target.example --max-urls 500
```

## Install without Warden

```bash
go install github.com/EteRnityAtom/deep_crawler@v0.1.0
```

The binary is named `deep_crawler`. Set `WARDEN_DEEP_CRAWLER` to a different
binary path if you build it yourself.

## Usage

```
deep_crawler [flags] <target-url>
```

Crawling is bounded by design: `--max-urls` and `--max-runtime` cap the work,
`--no-params` skips hidden-parameter discovery, and every URL is checked against
the scope the caller supplies. `--render-js` uses a local Chrome/Chromium when
one is on PATH; static JavaScript extraction works without it.

## Notes for Warden users

`WARDEN_FIXES` lists the review changes carried by this tree (crawl results
saved before post-crawl probes, hostname-only scope matching, opt-in method
probing, per-document `base href`, bounded parameter discovery, target accepted
before flags). Warden builds the pinned tag above, so a change here reaches
Warden installs only through a new tag.

## Use responsibly

Run this only against systems you are authorized to test. The crawler is a
reconnaissance tool: it does not verify findings, and its output is untrusted
data to review by hand.
