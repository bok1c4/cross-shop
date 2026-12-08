# cross-shop

Cross-store product search over Amazon, eBay and Shein through SearchApi, with my own eBay parser compared field by field. Ruby, Sinatra.

`web` · `Ruby` `Sinatra` `Nokogiri` · [![tests](https://github.com/bok1c4/cross-shop/actions/workflows/test.yml/badge.svg)](https://github.com/bok1c4/cross-shop/actions/workflows/test.yml) · [bok1c4.com](https://bok1c4.com/#work)

## What it is

cross-shop is a small cross-store product search over Amazon, eBay and Shein through [SearchApi](https://www.searchapi.io), a paid API that scrapes store search pages and returns them as JSON. It turns every listing into one validated record and groups listings of the same product across stores. Its second half looks at SearchApi from the engineer's side: it parses eBay's search pages itself and compares the result with SearchApi's, field by field. It also checks how healthy each field is, simulates eBay layout changes and lets an agent repair the parser, with the tests as the judge. It was built in October and November 2026 to understand SearchApi's e-commerce engines from both sides, and it runs on one machine: a Ruby library, command-line scripts and a small Sinatra site, with files on disk instead of a database. What it found is in [docs/findings.md](docs/findings.md).

## How it works

### Components

The library is `lib/cross_shop/`. There are two ways in: the scripts in `bin/` and the site in `lib/cross_shop/web.rb`. Inside, the code splits into a path that can spend credits and a path that only reads files.

```mermaid
flowchart LR
  WEB["web.rb (Sinatra)"]
  CLI["bin/ scripts"]
  subgraph Spend["Spending path"]
    RUNS["Runs"]
    LS["LiveSearch"]
    CL["SearchApi::Client"]
    LG["Ledger"]
    TR["NetHttpTransport"]
    SO["SecondOpinion"]
    SP["SavedPages"]
  end
  subgraph Read["Reading path"]
    CA["Catalog"]
    ST["Stores converters"]
    MA["Matcher"]
  end
  RC[("responses/*.json")]
  LJ[("ledger.jsonl")]
  PG[("pages/*.html")]
  API(["SearchApi"])

  WEB --> RUNS --> LS --> CL
  CLI --> CL
  CL --> LG --> LJ
  CL --> TR --> API
  CL --> RC
  LS --> SO --> SP --> API
  SP --> PG
  WEB --> CA
  CLI --> CA
  CA --> RC
  CA --> PG
  CA --> ST
  WEB --> MA
```

**Spending path** (`lib/cross_shop/search_api/`, `live_search.rb`, `runs.rb`):

- `SearchApi::Client` is the only object that sends a search request. `search` returns the cached response if there is one; it raises `CacheMiss` when live mode is off; otherwise it fetches and stores. `refresh` always fetches and keeps the earlier answer as history.
- `SearchApi::Ledger` appends one JSON line per live call to `fixtures/searchapi/ledger.jsonl`. Its line count is the credit counter. `reserve` checks and reserves a credit in one locked step, against `CREDIT_LIMIT = 90` in `search_api.rb`.
- `SearchApi::ResponseCache` stores one file per distinct request, at `responses/<engine>/<slug>-<digest>.json`. The digest is a SHA-256 of the engine and every parameter. Writing again moves the old file to `history/`.
- `SearchApi::NetHttpTransport` sends one GET over `Net::HTTP`, with no retries and a 120 s read timeout. Any object with the same `get` method can replace it; the tests use `test/support/fake_transport.rb`.
- `SearchApi::SavedPages` downloads the store page SearchApi fetched (`search_metadata.html_url`), only from `www.searchapi.io`. Shein pages are trimmed before they are written.
- `SecondOpinion` runs when SearchApi answers with an `error` such as "no results": it reads the saved page with our own parser and reports how many listings it found.
- `LiveSearch` runs one query against several stores, one thread per store. `Runs` keeps the last 20 searches in memory, each with its stream of `Event`s.

**Reading path** (`catalog.rb`, `stores/`, `product.rb`, `matcher.rb`):

- `Catalog#search(query)` reads the cached response for each engine in `config/queries.yml`. If SearchApi answered "no results" and a saved page exists, it reads the listings from the page instead (`SheinPage`). It never sends a request.
- `Stores::Amazon`, `Stores::Ebay` and `Stores::Shein` convert a response into `Product`s. `Product` is an immutable value object that checks every field when it is built. A listing that fails becomes a `Reject` with the reason.
- `Matcher` finds pairs of listings from different stores that are the same product. The `style_code` tier needs the same manufacturer code in both titles (`DD1391-100`). The `title` tier needs the same known brand, no colour that the Amazon listing does not name, prices within 1.5× and title-word overlap of at least 0.5. Each non-Amazon listing then joins its single best Amazon match, so Amazon listings anchor the groups.

**Engineer side**:

- `EbayParser` reads eBay's own search page (the `s-card` layout of October 2026) into SearchApi's eBay field names. `ParserComparison` compares the two, field by field.
- `FieldHealth` measures how often a field is filled and how often its value is plausible. `SearchApiHealth::RULES` holds the rules per engine.
- `Breakages` holds five simulated eBay layout changes and detects them by comparing a page's field health with its own baseline. `bin/agent-fix` asks `claude -p` to repair the parser in a separate git worktree, then judges the fix with the parser tests and a held-out page.
- `TrimPage` cuts saved store pages down to what the parsers read before they are committed. `Fingerprint` removes IP addresses from TLS fingerprint captures.

### A live search from the site

1. The search form posts to `POST /search`. The route checks that live mode is on, the CSRF token, the query (1–100 characters) and that every ticked store is configured.
2. `Runs#start` runs the search in a new thread, and the browser is redirected (303) to `/runs/:id`.
3. In that thread a `Client` is built with the run as its observer. `LiveSearch#run` starts one thread per store.
4. For each store, `Client` reserves a credit in the `Ledger`, sends the GET with the key in the `Authorization` header and records a ledger line. It then releases the reservation, refuses any body that contains the key, and writes the response through `ResponseCache`.
5. If SearchApi answered with an `error`, `SecondOpinion` downloads the saved page (free) and counts the listings on it.
6. Every step emits an `Event`. `GET /runs/:id/events` streams them as Server-Sent Events: one console line each (`Console.line`), then a final summary (`RunReport.summary`).
7. When the run ends, the page links to `GET /search?q=…`, which reads what was saved.

### Opening a saved search

`GET /search?q=…` calls `Catalog#search`, then `Matcher.candidates` and `Matcher.groups`. Groups that span more than one store are shown as "Matched across stores". Nothing leaves the machine. `GET /health` runs the field-health rules over every saved response, and `GET /notes` renders [LEARNINGS.md](LEARNINGS.md).

### Data on disk

| Path | What it holds |
|---|---|
| `config/queries.yml` | The engines and the 8 starter queries |
| `fixtures/searchapi/responses/` | Raw SearchApi responses, one per request, plus `history/` |
| `fixtures/searchapi/ledger.jsonl` | One line per live call: the credit counter |
| `fixtures/searchapi/pages/` | Store pages SearchApi saved, trimmed |
| `fixtures/ebay_html/` | eBay pages captured once for the parser, trimmed |
| `data/match_labels.csv` | Hand-labelled match pairs, read by `bin/precision` |
| `data/agent_fix_log.jsonl`, `data/agent_fixes/` | Every agent fix attempt, and each passing diff |

All of these are committed, so the tests, CI and the site run offline without a key. The full module-by-module guide, with every flow, error and lock, is [docs/architecture.md](docs/architecture.md).

## Design decisions

Each point says why, as the code or its comments show it. Points marked *(inferred)* are my reading and are not stated in the repository.

- **Spending is a raised error, not a rule to remember.** The client reads the cache first. It sends nothing unless `SEARCHAPI_LIVE` is exactly `1`, and nothing once the ledger reaches the cap. It caches only 200 responses and never one that contains the key. Each case has its own exception (`CacheMiss`, `LiveModeOff`, `BudgetExceeded`, `ApiError`, `SecretInResponse`).
- **A separate reading path.** Only `Client` and `SavedPages#fetch` can send a request. `Catalog`, which every page of the site uses, only reads files, so browsing cannot spend.
- **No retries.** `NetHttpTransport` sets `max_retries: 0`, because `Net::HTTP` otherwise resends a GET once after a read timeout, and each request may be billed (bug 1 in LEARNINGS.md).
- **Reserve, then call.** Checking the count and then calling let three parallel calls through on two credits in a test. `Ledger#reserve` does both under one lock. The reservations sit in a class-level hash, because the site builds a new client and ledger per request.
- **The ledger write is locked as well as appended.** On Windows, parallel threads lost whole lines in append mode (8 threads writing 200 records left 185). A lost line undercounts credits, and the cap reads that count.
- **A paid response is never lost.** `ResponseCache` moves an existing file to `history/` instead of overwriting it. `AtomicWrite` writes beside the file and renames it into place, so a crash cannot leave a short file that reads as a complete answer.
- **Files, not a database.** The response files and the ledger are committed, "so tests and later phases run offline and no request is ever paid for twice" (`response_cache.rb`). *(Inferred: a database would add setup without helping a single-user tool on one machine.)*
- **One record shape, checked when it is built.** `Product.new` raises `Product::Invalid`, a subclass of `ArgumentError`, so converters can rescue bad data without also swallowing programming errors. Nothing is dropped silently: a failed listing becomes a `Reject`.
- **Our parsers speak SearchApi's shape.** `EbayParser` and `SheinPage` output SearchApi's field names, so the same converters, health rules and comparison work on both.
- **"No results" is not the same as missing.** `Catalog` reports every engine without products with its reason ("not cached", or SearchApi's own message) and never shows it as an empty store.
- **eBay rows are recognised by what they say.** eBay's rows have no meaningful class names, and auction cards have extra rows, so reading by position shifts by one. `EbayParser` matches each row's text instead.
- **Groups are anchored on Amazon, not chained.** Following every chain (A~B and B~C puts A with C) merged 33 adidas listings into one group. Each listing now joins its single best Amazon match, because Amazon titles are the cleanest.
- **Breakage is measured against the page's own baseline.** One fixed threshold did not fit every query, so `Breakages.regressions` compares a page with itself before the change.
- **One thread per store; one store failing never fails the others.** The waiting is network I/O, which Ruby threads overlap despite the global VM lock. Expected failures become a `failed` outcome. A thread past the 180 s `DEADLINE` is reported, not killed, because killing it mid-write would leave a half-written ledger line.
- **The console shows only what happened.** Every line comes from an `Event` emitted by the code that did the step. `RunReport` decides each store's state on the server, so a page opened halfway through a search shows the same thing as one that watched it start.
- **Dependencies are passed in.** The transport, cache, ledger, observer and even `sleep` are constructor arguments, so the tests never touch the network.
- **Text is UTF-8 at every edge.** Files are read with an explicit encoding, and CI runs the tests again under `LANG=C` to catch the ones that are not.
- **Secrets and other people's data stay out.** The key goes only in a header, only to `www.searchapi.io`, and is never written to disk. Saved store pages are cut to an allowlist (`TrimPage`) before they are committed (Shein pages when they are saved, eBay pages by `bin/trim-fixtures`), and `public_fixtures_test.rb` fails if an IP address or a seller name appears in `fixtures/` or `data/`.
- **The site is local and escapes everything.** `bin/web` binds to 127.0.0.1. ERB output is escaped by default, because listing text comes from other people's websites.

## Running it

You need Ruby 3.4. The `Gemfile` refuses other versions, and `mise.toml` pins it. Nothing below needs an API key or the network unless it says so.

```bash
bundle install
```

Tests and lint, as CI runs them (`.github/workflows/test.yml`):

```bash
bundle exec rake
```

```bash
LANG=C LC_ALL=C bundle exec rake test
```

One test file:

```bash
bundle exec ruby -Ilib:test test/cross_shop/matcher_test.rb
```

The site on http://127.0.0.1:4567 (or `$PORT`), reading saved data only:

```bash
bin/web
```

Offline scripts over the committed data:

| Script | What it does |
|---|---|
| `bin/field-health` | Every health rule over every saved response; exits 1 if any check fails (some do on the committed data: that is the finding) |
| `bin/compare-ebay` | Our eBay parser against SearchApi, field by field |
| `bin/precision` | Match precision from `data/match_labels.csv` |
| `bin/label-matches` | Regenerates `data/match_labels.csv`, keeping labels already filled in |
| `bin/fetch-queries` | Lists which query × engine pairs are cached and which are missing |

Live mode spends SearchApi credits. Copy `.env.example` to `.env` and set `SEARCHAPI_API_KEY` (mise loads it), then:

```bash
SEARCHAPI_LIVE=1 bin/web
```

```bash
SEARCHAPI_LIVE=1 bin/fetch-queries
```

The site asks before each search. `bin/fetch-queries` fetches at most `MAX_LIVE_CALLS` (1–15, default 15) missing pairs, 3 s apart. `bin/searchapi ENGINE key=value …` fetches one response, from the cache unless live mode is on. Other settings: `SEARCHAPI_READ_TIMEOUT` (default 120 s, for the scripts), `SESSION_SECRET` (random at each start if unset), and `BROWSER_PATH` for the Chrome scripts (they look in the macOS applications folder by default). `bin/agent-fix` needs the `claude` CLI. `bin/capture-ebay`, `bin/fingerprints` and `bin/headless-signals` need Chrome and contact outside sites.

## Scaling and next steps

Everything in this section is a proposal: none of it is built. The project is a one-machine experiment, and the repository holds no load measurements, so the bottlenecks below are read from the code, not measured.

### Bottlenecks visible in the code

| Where | What limits it | Proposed step |
|---|---|---|
| Credit cap (`Ledger`) | Calls in flight are counted in a class-level hash, so only within one process. Two processes (the site and `bin/fetch-queries`, or several web workers) see each other's recorded calls but not their calls in flight, so together they can overshoot the cap. | Keep the counter in a shared store with an atomic check-and-reserve: a row updated in a database transaction, or a Redis counter checked in a script. |
| Ledger reads | `count` rereads the whole file whenever its size changes, and every live call appends a line, so each reservation reads the full ledger again. | A counter column in the same store, instead of counting lines. |
| Runs (`Runs`) | Runs and their events live in memory, at most 20, and are lost on restart. A second web process cannot serve `/runs/:id` for a run it did not start. | Persist events (a table or a Redis stream) and run searches in a job queue with a fixed pool of workers. The event stream reads from the store. |
| Threads | Each live search holds one thread plus one per store for as long as the slowest store takes (Shein: about 90 s, per the code's comments). Each watching browser holds a web server thread for up to `STREAM_LIMIT_SECONDS` (300 s). | The job queue above bounds the search threads. Stream through a pub/sub channel, or use a server built for many open connections. |
| Reading path | `GET /search` rereads and reparses each engine's JSON, converts it and matches it on every request. `GET /health` parses every saved response on every load. The home page reads whole response files just to see whether they exist, for every query × engine, and the query list grows with the ledger. | Use `File.exist?` for existence. Cache converted products and match groups in memory, keyed by file and modification time. Compute health once, when a response is written. |
| `Matcher.candidates` | Compares every cross-store pair of a query's listings, so the work grows with the square of the listing count. Style codes, colours and title words are recomputed for every pair. | Compute each listing's features once. Compare only within blocks (same brand, or a shared style code), so the work grows with block sizes, not the whole list. |
| Cache key | The digest covers the exact `q` string. "nike dunk", "Nike Dunk" and "nike  dunk" are three requests, three files and three credits. | Normalise case and spaces before the key. Whether SearchApi returns the same results for all three is not measured here, so check that first. |
| Storage | One JSON file per request, with unlimited history, committed to git. The repository grows with every paid call. | Responses in object storage with an index in a database. Keep a small fixed set in git for the tests. |
| Limits in code | `CREDIT_LIMIT = 90` is the trial's 100 credits minus a reserve. `bin/fetch-queries` caps a run at 15 calls, because the code says SearchApi allows 20% of a plan's credits per hour. | Make the budget and the hourly rate configuration per plan, enforced by the shared counter above. |
| More than one user | The site binds to 127.0.0.1 and has no accounts. Its session secret is random per start, so two instances would reject each other's form tokens. | Set `SESSION_SECRET` from configuration, add sign-in, and give each user a budget. |

### Known limits

- SearchApi returned no Shein listings in the committed data. The Shein listings shown were read by cross-shop from two pages SearchApi saved ([docs/shein.md](docs/shein.md)).
- Six brands (`Brands::PATTERNS`), the ones in the query set. A real aggregator needs a brand dictionary.
- USD only. eBay conditions outside "Brand New", "New (Other)" and "Pre-Owned" become rejects. Amazon listings are assumed new, because SearchApi's Amazon results have no condition field.
- Only pairs with an Amazon listing form groups: an eBay–Shein match without Amazon is not shown.
- The `title` tier is weak. On the 50 labelled pairs, `bin/precision` reports style code 31/31 and title 6/19. LEARNINGS.md traces 10 of the 13 wrong title pairs to Amazon titles that name no colourway.
- None of the three search APIs returns a GTIN, and eBay's sponsored status cannot be read from either side.
- A change to a template or to Ruby code needs a restart of the site (`reload_templates` is off on purpose: bug 23).

### Next steps for match quality

- Do not accept a `title` match when the Amazon title names no colourway, or score it lower. That is the cause LEARNINGS.md gives for most wrong pairs.
- Add a brand dictionary, so brands outside the query set are found.
- Look for a product-detail call that returns a GTIN or MPN, and match on that where it exists.
- Label more pairs, and rerun `bin/precision` after each matcher change.

## More

- [docs/findings.md](docs/findings.md): what the experiment found, with the demo images.
- [docs/architecture.md](docs/architecture.md): the code, module by module.
- [docs/shein.md](docs/shein.md): the Shein evidence.
- [LEARNINGS.md](LEARNINGS.md): every bug and surprise, with its evidence ("bug N" above).
