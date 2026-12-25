# Developing & integrating

This document covers `tagesschau-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`tagesschau`) and a typed API client
(`TagesschauClient`) for the open
[Tagesschau API](https://tagesschau.api.bund.dev/)
(`https://www.tagesschau.de/api2u`).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed client surface, response envelopes and the Ressort/region enums.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.
- **Read-only, no auth** — the Tagesschau API needs no key; this client only reads.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
tagesschau --help
```

## Library usage

```ts
import {
  TagesschauClient,
  TagesschauApiError,
  TagesschauValidationError,
  getBriefing,
  getRegionalNews,
} from "@maschinenlesbar.org/tagesschau-cli";

const client = new TagesschauClient(); // defaults to https://www.tagesschau.de

const home = await client.homepage();
const econ = await client.news({ ressort: "wirtschaft" });
const hits = await client.search({ searchText: "Wahl", resultPage: 1 }); // 0-based: the second page

try {
  // A blank searchText is rejected before any request (searchTextProblem).
  await client.search({ searchText: "  " });
} catch (err) {
  if (err instanceof TagesschauValidationError) console.error(err.message); // search text must not be empty.
  else if (err instanceof TagesschauApiError) console.error(err.status, err.detail);
}

// The skills' use cases, with their traps built in (see "MCP server" below): breaking news first,
// the top stories as ranked, the sport feed sorted and listed once; a state by name, one request
// per state, a topic filtered here (as a word, never inside one) because the API drops the region
// when a Ressort is sent.
const briefing = await getBriefing(client, { ressorts: ["sport"], topStories: true });
const bavaria = await getRegionalNews(client, { states: ["Bayern"], topic: "Wirtschaft" });
const article = await client.article(briefing.topStories[0]?.articleId ?? ""); // an item's content[]
```

### Client options

```ts
new TagesschauClient({
  baseUrl: "https://www.tagesschau.de",
  timeoutMs: 15_000,          // time limit per request, whole response included; 0 disables it
  maxRetries: 3,              // 429 / 503: linear backoff, or Retry-After when longer (<= 30 s)
  maxRedirects: 5,            // follow up to N redirects; credential headers are
                              // dropped on cross-origin hops
  onWarning: (message) => console.warn(message), // invalid text replaced with U+FFFD (else silent)
  maxResponseBytes: 50 << 20, // abort responses larger than this (0 = unlimited;
                              // default is 100 MiB when the option is omitted)
  userAgent: "my-app/1.0",    // default "tagesschau-cli" when omitted; a blank one is an error
  transport: customTransport, // inject your own HTTP transport
  bigIntegerKeys: new Set(["id"]), // members past 2^53, delivered as exact strings (none by default)
});
```

An option given as `undefined` means its default, as an omitted one does; the types say so
(`?: T | undefined`, here and in the `news()`/`search()` parameters), so a consumer compiled
with `exactOptionalPropertyTypes` can pass `{ baseUrl: process.env.TAGESSCHAU_BASE_URL }`.
The numeric options must be integers in range — `timeoutMs` 0..`MAX_TIMEOUT_MS`,
`maxRetries` 0..`MAX_RETRIES` (10), `retryDelayMs` 0..`MAX_RETRY_AFTER_MS`,
`maxRedirects` 0..`MAX_REDIRECTS` (20), `maxResponseBytes` 0..2^53−1. Anything else
(negative, fractional, `NaN`, `Infinity`, a string) makes the constructor throw a `TagesschauValidationError`
(`Invalid option maxRedirects: expected an integer from 0 to 20, got NaN.`).
`userAgent` must be a non-blank Latin-1 string without control characters (tab is
allowed); only an omitted one selects the default `tagesschau-cli`. A blank one, a
CR/LF or other control character, or a character above U+00FF makes the constructor
throw a `TagesschauValidationError` (`Invalid userAgent: Expected a non-empty value.`).
The rule is the exported `headerValueProblem` / `assertHeaderValue`, which the CLI's
`--user-agent` parser calls too.

### Methods

`client.homepage()`, `client.news({ regions?, ressort?, date? })` (regions or ressort,
not both: together they are rejected with a `TagesschauValidationError` before any request, since
the API would apply the Ressort and silently drop the regions; each region must be one
of `RegionValues` and the ressort one of `RessortValues` once trimmed — each is a token
(`tokenProblem`, sent as `normalizeToken`: trimmed, NFC, case kept), so anything else, blank,
wrong-case, with an invisible or control character included, is a `TagesschauValidationError`
before any request, checked by the exported `regionProblem` / `ressortProblem`; `date`
is the `YYMMDD` cursor from `nextPage`, a token too, checked by the exported `newsDateProblem`),
`client.channels()`,
`client.article(id)` (one item in full: the answer of its `details` URL; `id` is that URL, its
path or the path under /api2u/ without `.json`, as `articleIdOf` reads it; another host, a query,
a dot segment or an escape is a `TagesschauValidationError` before any request, checked by the
exported `articleIdProblem`; the request goes to the client's base URL; a gone item is the API's
404),
`client.search({ searchText, pageSize?, resultPage? })` (`searchText` is required; a
blank one is rejected with a `TagesschauValidationError` before any request, checked by
the exported `searchTextProblem` on the canonical form `search()` sends: the exported
`normalizeText`, NFKC and trimmed, inner whitespace kept — a text of nothing but invisible
characters or combining marks is blank too; then the exported `textProblem` on the text as
typed refuses a lone surrogate, a control character but TAB/LF/CR and a format character but
ZWNJ/ZWJ, quoted visibly (`search text "a\u200bb" contains an invisible character
(U+200B).`); so is a `pageSize` that is not
an integer in 1..`MAX_SEARCH_INT` (2147483647, a 32-bit int upstream) or a `resultPage`
that is not one in 0..`MAX_SEARCH_INT` — `Invalid pageSize: expected an integer from 1 to
2147483647, got 0.` — checked by the exported `pageSizeProblem` / `resultPageProblem`). `RessortValues` and
`RegionValues` are exported; they are the allow-lists `news()` checks.

`searchSpellingHint(text)` (exported) returns a note for a search text that may be an
ASCII transliteration (`ae`, `oe`, `ue` not after `a`/`e`/`q`, `ss`, and no letter outside
ASCII), or `undefined`; the CLI logs it after the result, an `INFO` record of
`tagesschau.api` on stderr. The API folds case but matches spellings literally (`Strasse`
88 hits against 582 for `Straße` on 2026-10-05), and searching the variants would cost requests from a budget of 60 an hour,
so it stays a hint.

Both methods take only the keys listed: an unknown or misspelled key (`news({ region:
["9"] })`, `search({ searchText, page: 2 })`) or a `__proto__` key from `JSON.parse` is a
`TagesschauValidationError` (`Invalid news parameters: Unknown key "region"; expected
one of regions, ressort, date.`), checked by the exported `knownKeysProblem` — the API
ignores what it doesn't know, so such a filter would have returned the national feed.
`regions` must be an array (`regionsProblem`): a `Set` used to pass the per-id check and
then be dropped, and a string was read character by character.

## Authentication internals

The Tagesschau API is fully open — no API key, no token, no cookie. The client
sends only read-only `GET` requests with two headers, `Accept` and `User-Agent`;
there is no seam for extra headers and no credential header is ever injected.

**Redirect safety.** Userinfo in the base URL is not handed to the transport in
the URL: the engine sends it as an `Authorization: Basic …` header it manages per
hop. When the API issues a redirect that crosses an origin
boundary (different scheme, host, or port), the client **strips credential-bearing
headers** (`Authorization`, `X-API-Key`, `Cookie`) before following it, and a 401/403
from the target then names the drop (`the server redirected http→https, which dropped
the base URL's credentials; use an https base URL`). Same-origin redirects keep all
headers, whether the `Location` is relative or absolute; a `Location`'s own userinfo
is ignored. The engine follows redirects itself: `HttpRequest.redirect` is `"manual"`,
and a response whose `HttpResponse.url` (fetch's `response.url`) lies on another origin
is rejected as a `TagesschauNetworkError` ("the transport followed a redirect to
another origin"). `apps/cli/test/conformance-p3-redirect-credentials.test.ts` checks it. A same-host `https:` → `http:` **downgrade** counts as
a cross-origin hop (the origin differs by scheme), so credentials are stripped
there too — they never cross the wire in cleartext. The engine also enforces that
a redirect `Location` resolves to an `http:`/`https:` URL, rejecting any other
scheme (e.g. `file:`, `ftp:`, `data:`) as a typed `TagesschauNetworkError` — this
guard lives in the engine, so it holds even when a custom `transport` is injected
that does no scheme checking of its own. A redirect target, a scheme or the URL a
transport ended up on is quoted in these messages at most `MAX_MESSAGE_VALUE_LENGTH`
(500) characters long (`cutForMessage`). A server can echo the base URL's credential in a
`Location` (in its path, query or host, raw or percent-encoded): every message about the request
after a redirect (an error answer and `TagesschauApiError.url`, the redirect limit, a refused
scheme, a transport failure, the size cap, `onRetry`'s `url`) names the URL as shown, the
`Location` scrubbed as sent before it is resolved (`redirectTarget`; resolving first would write
`'` as `%27`, a spelling no scrub matches), userinfo redacted; a refused scheme and the origin a
dropped-credentials hint names are scrubbed too. The request itself goes to the `Location` as
sent. The same holds for the configured base
URL: the `RequestEngine` constructor runs the exported `validateBaseUrl` on the raw
value, before the trailing-slash strip, and rejects a blank, non-`http(s)` or malformed
base URL, one whose scheme is not followed by exactly `//` and the host, one with surrounding
or inner whitespace or a control character, or one with a
query or fragment (request paths are appended to it as a string), one with a backslash
(`A base URL cannot contain a backslash (\); write "/" instead.`), or a `%` in the user
name or password that doesn't start an escape (write a literal `%` as `%25`; it is
decoded for the Authorization header and would otherwise fail at request time), with a
`TagesschauValidationError` before any request (`Invalid baseUrl: Unsupported scheme
"ftp:". Expected an http(s) URL.`; a scheme is named only when the value spells `<scheme>://`:
`T0kenS3cret:@host` or `user:pw@host` typed without its scheme parses as a URL whose scheme is
the token or user name, lower-cased, which no redaction matches, so it is refused as `Expected
an absolute http(s) URL.`). It is a configuration error, not a transport
failure, so it is not a `TagesschauNetworkError`; that class stays for the default
transport's per-hop scheme check and for redirect targets. Whitespace matters because
`new URL()` would trim it silently, so the URL requested would not be the one typed.
WHATWG ends an http(s) host at a backslash and skips any slashes after the scheme, where
text-based code read on: `http://u:pw@127.0.0.1\@remote.example` was loopback to the parser
and the cleartext warning, but the request went to remote.example with `u:pw`. So, besides
the refusal, the engine builds every request URL from the parsed base URL (`new
URL(...).href`, userinfo cleared, trailing slashes stripped): the host is lower-cased, a
default port dropped and the path percent-encoded as WHATWG does it, and that is the
spelling error messages, `buildUrl` and a custom transport see. A scheme not followed by
exactly `//` and the host (`http:host`, `http:/host`, `http:///host`, `HTTPS:host`, which WHATWG
repairs into `http://host` silently) is refused too: `Expected an absolute http(s) URL
("https://" and the host).`. `credentialsIn` ends a special scheme's authority at a backslash
too and skips the slashes and backslashes WHATWG skips after it (`http:///u:pw@host` carries
`u:pw`), so the refusal and any other text that echoes such a value never shows the password,
and the engine scrubs the userinfo as typed and as WHATWG spells it. The rules are the exported
`baseUrlProblem` (and its part `baseUrlWhitespaceProblem`); the CLI's `--base-url`
parser (`parseBaseUrl`) calls the same `baseUrlProblem` and turns its reason into a
usage error at parse time, with no rules of its own.
Userinfo in the base URL (`https://user:pw@mirror/`) is allowed — the engine sends it
as Basic auth (see above), and request URLs in errors carry none — and any text that
still shows it shows it as `***` (the exported `redactUrl`):
`TagesschauApiError` (message and `url`), the redirect and transport URL errors; the
base-URL errors never echo the URL at all. The CLI also redacts on output: `run.ts`
(`withRedactedOutput`) takes the exact userinfo of every URL in every argument, wherever it
starts inside it — padded, after a dash, mid-phrase in a search text (`urlsWithin`: each `://`
found with indexOf and its scheme by walking back, linear, at most 64 per argument; then
`credentialsIn`, exported: only a URL with a scheme counts, `[]` for a bare `alice:pw@host`,
since a bare `a:b@c` is a search text or a User-Agent as often as a credential; as the
`--base-url` value a `user:password@host` typed without its scheme is still one) and
replaces it with `***` in everything it prints, also in the forms a message shows it: escaped
(`quoteValue`, commander's echo) and percent-encoded as the request URL carries a search text
(`searchText=…bob%3Apw%40host` in a 404 or network error) — commander's usage errors,
which echo a rejected `--base-url` value, a mistyped option name in `=` form
(`--base-ur=…`) or a URL typed without the flag (`unknown command '…'`), and the
library's messages that name a rejected region or date — so a password with spaces,
quotes, `#`, `?` or `/` is caught as well as an ordinary one. The log replaces it in
each record's *message* (`redactionFor`), before the record is cut and escaped, and writes
the record to the raw stderr: the frame (time, level, topic) is never touched, and a
password with DEL, C1 or bidi characters is matched in its raw form. `redactUrl` (exported)
falls back to the same text-based cut (`redactCredentials`) for a value that doesn't
parse as a URL. Logging a client shows no base URL: the engine keeps it in a real
`#private` field, so `console.log(client)`, `util.inspect` and `JSON.stringify` don't
reach it. The engine also scrubs the base URL's userinfo (raw and percent-decoded) from
error bodies and details, from transport error text and from the `cause` chain — and with
it the forms a server echoes it back in (`echoedCredentialForms`, exported): the
`Authorization: Basic` value, the decoded `user:password`, and the password alone from 4
characters on (`redactSecrets`, exported), each also percent-encoded, as a server quoting a URL
writes it. An error's `detail` is scrubbed again once decoded: a JSON escape (`\u0073`, `\"`)
hid an echo from the scrub of the body as sent. `TagesschauApiError.body` keeps the body as sent
(scrubbed) unless it is JSON whose decoded text still holds an echoed form; then it is that JSON
written again (`JSON.stringify`) with the forms as `***`, and `""` if it is nested too deeply to
write again (`scrubBody`). The header text a parse error quotes (the Content-Type, the
Content-Encoding, an unknown charset) and the number literal it names are scrubbed too. A userinfo without a password (`https://TOKEN@host`,
`https://TOKEN:@host`) is a token: it is sent as `Basic base64("TOKEN:")`, and its forms are
that value, `TOKEN:` and the token alone, in place of the password. The CLI replaces the Basic value and the pair
on stdout and stderr, the bare password (or token) on stderr only (on stdout a short password may
well occur in the data). Behind the exact strings, the userinfo of any other URL in a
printed text is replaced by pattern (`redactUrlUserinfo`, client `errors.ts`): one linear
pass, each `://` found with indexOf, since it runs over the whole printed answer (a regex
tried at every word boundary took ~5 s for an 80 KB answer of `a.a.…`). It also wraps whatever a custom transport throws in a `TagesschauNetworkError` (the original,
scrubbed, as `cause`); `apps/cli/test/conformance-p2-library-redaction.test.ts` checks it. `apps/cli/test/conformance-p1-cli-redaction.test.ts` checks ten passwords, seven
URL shapes and every echo path.

A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
first slashes and the last `@`), so commander's echo of a refused one shows no password.

**Plain `http:` warning.** `cleartextProblem(baseUrl, secrets?)` (`engine.ts`, exported)
returns one sentence when requests to `baseUrl` would travel unencrypted — `requests to
<host> are sent unencrypted (http:, not https:)`, or `the base URL's credentials are sent
unencrypted to <host> (http:, not https:)` with userinfo — and `undefined` for `https:`, an
unparseable URL and loopback hosts. `<host>` is `url.host`, never the userinfo. The CLI's
`action()` wrapper logs it as a `WARN` record of `tagesschau.http` on stderr once per run,
before the client is built; help, version and usage errors never warn, stdout and the exit code are unchanged,
and the library never warns. `apps/cli/test/conformance-p20-cleartext-warning.test.ts` checks it.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/tagesschau-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/tagesschau-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/tagesschau-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (a mock of the API)
apps/mcp/            # @maschinenlesbar.org/tagesschau-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so the MCP app shares it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { TagesschauClient } from
  "@maschinenlesbar.org/tagesschau-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/tagesschau-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the CLI's
  tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    enums.ts     # Ressort + region (1..16) value sets (runtime + type)
    types.ts     # response envelopes (items exposed as raw JsonObject)
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, JSON/raw decoding, error mapping
    errors.ts    # TagesschauError / *ApiError / *NetworkError / *ParseError / *ValidationError
    validate.ts  # the Problem type + assertValid: input rules shared by library and CLI
    client.ts    # TagesschauClient — the news surface over the engine
    operations.ts # the skills' use cases: getBriefing / getRegionalNews / getTopicCoverage / getLiveStreams / getNewsFeed / getArticle
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr/file), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver, JSON renderer
    commands/    # homepage / news / article / channels / search
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https`; tests inject a mock. This keeps the client free of any HTTP framework.
- The CLI is built around injectable `CliDeps` (client factory + I/O), so the whole program can be
  driven in-process by tests with a mocked client and captured output — no subprocesses.
- News items are deeply nested and vary by type, so they are returned as faithful raw `JsonObject`s
  rather than partially-guessed types.

### Library / technical terms

**API client.** [`TagesschauClient`](packages/client/src/client.ts) — the typed wrapper
over the API (`homepage()`, `news()`, `channels()`, `search()`). Usable as a
library independently of the CLI.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`http.ts`](packages/client/src/http.ts)). The default uses Node's built-in
`http`/`https`; tests inject a mock. This is the only HTTP seam. The engine enforces
the transport contract itself, so the documented limits hold for a custom transport
(`fetch`, a `node:http` wrapper) too: it races every call against the `timeoutMs`
deadline and aborts the request's `signal` then, with the timeout error as its reason (the
built-in transport honours it, with that reason, and says "Request aborted by its caller before it
finished" for a signal some other caller aborted, such as the MCP server's tool call: never a
timeout it didn't have; pass it on as `fetch(url, { signal })`), checks the body against `maxResponseBytes`,
reads response headers in any case and from a `Headers` object or a `Map`, accepts any
ArrayBuffer view (a `Uint8Array` from `fetch`) or ArrayBuffer as the body, and turns a
thrown value or a malformed response (no status, no headers, a body of another type)
into a `TagesschauNetworkError`. `apps/cli/test/conformance-p5-transport-contract.test.ts` checks it.

**Request engine.** [`RequestEngine`](packages/client/src/engine.ts) — builds URLs,
serialises queries, applies retry/backoff, follows redirects, decodes JSON and
maps errors. Sits between the client's methods and the transport.

**Query-string builder.** [`query.ts`](packages/client/src/query.ts) — a dependency-free
serialiser: `undefined`/`null` values are omitted, arrays become repeated keys,
booleans become `"true"`/`"false"`, `Date`s become ISO-8601, spaces are encoded
as `%20`.

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`io.ts`](apps/cli/src/cli/io.ts)): a client factory plus an I/O object (`out`/`err`).
Lets the whole CLI run in tests with a mocked client and captured output — no
subprocess.

**Error types.** [`errors.ts`](packages/client/src/errors.ts): `TagesschauApiError`
(non-2xx, carries `status`/`detail`/`url`/`method`/`body` and an `isRetryable`
flag; `detail` — the body's `detail`, `message` or `error` string — is cleaned for
stderr by `sanitizeServerText`: whole terminal escape sequences, the remaining control
characters and every format character (bidi controls, zero-width characters) dropped,
whitespace folded onto one line, cut at `MAX_DETAIL_LENGTH` (500) characters, never inside a
surrogate pair (`cutText`), so the message stays well-formed; `body` keeps the full text. The
cleaning reads only the first 16 384 characters of the server text and is one linear regex
pass per step: one string append per character over a detail of a few MB exhausted a small
heap before the cut), `TagesschauNetworkError` (transport failure/timeout),
`TagesschauParseError` (bad JSON; a number `JSON.parse` cannot carry exactly — out of a
double's range like `1e400`, past 2^53 and printed differently like `12345678901234567890`,
non-zero and too small like `1e-400`, or a subnormal that would print changed like `3e-324`,
which became `5e-324` (`5e-324` and `1e-310` print as written and pass): `GET
https://www.tagesschau.de/api2u/news: the number 12345678901234567890 cannot be represented
exactly.`, never a changed value — a library caller
whose server sends a member past 2^53 (a 64-bit id) declares it with the engine option
`bigIntegerKeys` (a set of member names, none by default), and the value of a declared member is
then delivered as its exact literal, a string (`"1858054135406919680"`), whatever its size, while
every other number keeps the rule; `scanNumbers` does both in one linear pass that skips strings,
with no reviver, and builds its copy in batches (`TextBuilder`), never one append per member; tagesschau declares none —; an empty body; a compressed one, named by its
Content-Encoding, since the client does not decompress; or a 2xx body without the documented
envelope: `GET https://www.tagesschau.de/api2u/news: unexpected response shape: expected a JSON
object with a "news" array.` — each method checks its top-level array, `news`/`regional`,
`channels`, `searchResults` and a non-negative `totalItemCount`; items are not checked. Every
error about an answer names the request, method and URL (`describeUrl`: absolute, userinfo
redacted, cut at 500 characters): `GET <url>: the answer is not valid JSON (expected JSON, got
Content-Type "text/html").`, `GET <url>: empty response body.`) and
`TagesschauValidationError` (a rejected input, thrown before any request: every rule of
the library — a wrong type, a value out of range, an unknown key, an impossible `date`,
`ressort` with `regions`, a `transport` or `sleep` that is not a function — throws this
class, never a plain `TagesschauError` or a raw `TypeError`; echoed values are cut at
`MAX_MESSAGE_VALUE_LENGTH`, 500 characters, by the exported `cutForMessage`, cut the same
way; a value of the caller's that a refusal quotes — a region, a Ressort, a date, a key, a page
number given as a string — goes through the exported `quoteValue`: quoted as JSON, with DEL, C1,
U+2028/2029, lone surrogates and every format character (a zero-width space, a soft hyphen, a
bidi control) escaped (`"9\u200b"`), cut at 500 characters with the "…" after the closing
quote, so an invisible character in a refused value is visible), all
extending `TagesschauError`. The CLI maps
a `404` to exit code `4`, other errors to `1`.

**One value per option.** `forbidRepeatedOptions` (`apps/cli/src/cli/shared.ts`, applied to the
whole program in `buildProgram`) makes a single-value option given twice a usage error
(`--timeout may be given only once.`, exit 1, no request); commander would keep the last value
silently. A repeatable option is declared with an array default (`--region`, `collectRegion,
[]`) and is left alone, as are flags.

**Input validation.** The library owns every rule about what a request may contain;
the CLI calls the same functions instead of keeping its own copy. A rule is a pure,
exported `Problem` ([`validate.ts`](packages/client/src/validate.ts)): it returns the reason a
value is invalid, or `undefined`. The library enforces it with
`assertValid(name, value, problem)`, which throws `TagesschauValidationError` with the
message `Invalid <name>: <reason>` before any request (a constructor throws; a method
returning a promise rejects). The CLI's commander parsers turn the same reason into a
usage error (exit 1), and `run.ts` maps a `TagesschauValidationError` raised during an
action to exit 1 too, logged as an `ERROR` record of `tagesschau.cli`.

**Charset.** JSON bodies are decoded by the charset their `Content-Type` names (UTF-8
when it names none, as the live API sends `application/json`), with `TextDecoder`: a
Latin-1 body from a proxy or mirror reads correctly instead of turning umlauts into
U+FFFD, and a leading byte order mark is dropped. An unknown charset label is a
`TagesschauParseError` (`GET <url>: unsupported response charset "…".`). Text is never changed
silently: bytes that are not valid in the charset (a `fatal` decoder first, then a replacing one
that counts) and lone surrogates written as JSON escapes (`\ud800`, `wellFormedEscapes`, which builds its copy
in batches, `TextBuilder`, so millions of them stay within a small heap) become
U+FFFD, and the engine option `onWarning(message)` is told how many (`GET <url>: 2 characters of
the answer were not valid text (invalid bytes or a lone surrogate) and replaced with U+FFFD.`); the
CLI's `action()` logs it as a `WARN` record of `tagesschau.api`. One bad character never sinks a
whole answer, and the printed JSON stays readable for `jq`. A body too large to be one string
(512 MB and more, possible with `maxResponseBytes: 0`) is a `TagesschauParseError` too: `GET
<url>: the answer is too large to read as text (N bytes; the longest string is 536870888
characters).` (V8's `ERR_STRING_TOO_LONG` used to escape as a plain Error, "Unexpected error");
an error status with such a body keeps its `TagesschauApiError`, without the body.

**Retry / backoff.** Transient `429` (rate limit) and `503` responses are
retried automatically (transport failures — a refused or reset connection, a DNS
failure, a timeout — are not: with 60 requests an hour, a broken connection is
reported, not asked again at once), up to `maxRetries` (default `2`; CLI `--max-retries`,
`0`–`10`). Each retry waits `retryDelayMs * attempt` (200 ms, 400 ms, …), or the
response's `Retry-After` (`parseRetryAfter`: delay-seconds or an IMF-fixdate, anything
else is ignored) when that is longer: the header can lengthen a wait, never shorten it,
so `Retry-After: 0` or a past date doesn't make a burst. A `Retry-After` above
`MAX_RETRY_AFTER_MS` (30 s) is not retried: the error surfaces at once and says so
(`HTTP 429 for GET …: the server asked to retry after 100 s, longer than the 30 s the
client waits; not retried — try again after that`; `retryAfterMs` holds the wait).
After spent retries the message ends `(after 2 retries)` and `retries` holds the count.
`TagesschauApiError` exposes `isRetryable` (true for `429`/`503`).

Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status`, `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`tagesschau.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `apps/cli/test/retry-log.test.ts`.

**maxResponseBytes.** A cap on the response body size in bytes (`0` = unlimited;
default 100 MiB), guarding against unbounded responses. The built-in transport aborts
as soon as the cap is passed; the engine checks the body of any transport. Below the cap the
built-in transport's memory follows the bytes, not the chunks: it joins small chunks as they
arrive (at most 1024 of them or 64 KiB unjoined), where one Buffer per one-byte chunk held about
210 bytes of heap each. The error
names the request and both spellings: `GET <url> failed: Response exceeded the size limit
of 1000 bytes (maxResponseBytes; --max-response-bytes on the CLI)`.

**Network errors name the request.** Every `TagesschauNetworkError` from a request — a
timeout (the transport's or the engine's deadline), the size cap, a refused connection, a
DNS failure, a reset, whatever a custom transport throws — reads `<METHOD> <url> failed:
<reason>` (userinfo redacted), with the original as `cause`: `GET
https://www.tagesschau.de/api2u/news failed: connect ECONNREFUSED 127.0.0.1:443`. The
built-in transport's own reason is Node's text, with the error code added when the text
doesn't name it (`socket hang up (ECONNRESET)`).

**Rendering (`--compact`).** Every command prints JSON to stdout — pretty-printed
by default, on a single line with `--compact`. An answer that can't be printed is an
`OutputError`, an ERROR record of `tagesschau.output` (exit 1) that names the cause: `The answer
is nested too deeply to pretty-print[; try --compact].` (a stack overflow) or `The answer is too
large (more than 536870888 characters of JSON) to pretty-print[; try --compact].` (V8's longest
string). "try --compact" is added only when the compact form of that very answer prints:
probed, never assumed from the Node version. `--compact` takes V8's fast path
(`JSON.stringify(value)`) unless the answer holds a string or key of 64 Mi characters or more
(`holdsHugeString`, iterative, linear and without an allocation per value): on Node 26 the fast path aborts the process on a ~250 MB string from
`JSON.parse`, but it is also the only path that prints very deep nesting there. Both forms
escape what `JSON.stringify` leaves raw although a terminal acts on it (`escapeControlChars`):
DEL, C1 (U+0080–U+009F) and the bidi controls, as `\uXXXX`. Each becomes six characters, so the
escaped length is counted first: past V8's longest string it is an `OutputError` ("The answer is
too large to print (N characters once its control characters are escaped)."), and otherwise the
text is built in 64 Ki chunks joined once, never one `+=` per character (that crashed the process
with a heap out-of-memory error on 90 MB of DEL).

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `tagesschau.<area>`. `--log-format text` (the
default) writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors, the
library's validation errors), `api` (the API's
answers: an HTTP error status; a malformed answer — a `TagesschauParseError`: bad JSON,
an unknown charset, a 2xx body without the documented shape, a number a double can't carry
exactly; text replaced with U+FFFD, a `WARN`; and
the search-spelling note, an `INFO` record whose message is `searchSpellingHint()` without
its `Note: ` prefix), `http` (the connection, the cleartext warning) and `output` (an answer
nested too deeply or too large to print, a failed write to stdout; the CLI writes no files). Code logs through `logOf(deps)` and never writes
diagnostics with `io.err` directly. `run()` builds the logger from argv before commander
parses it (`logFormatFromArgv`, which skips the value of the program's value options such
as `--user-agent`, used only for the records of a parse error; a `preAction` hook then
sets the format commander parsed, so an option's value that looks like `--log-format`
never switches it), so commander's own usage errors are records too: its `error: …` an ERROR of
`cli` (the value it echoes with its control and format characters escaped, `\u200b`, by
`escapeTerminalText`, since the record escapes C0, C1 and the bidi controls but not a zero-width
space) (a `(Did you mean …?)` line joined to it), the help it shows after one an INFO
record per line, and help shown as an error with no `error:` line (`help` for an unknown
command, or global options with no command) an ERROR "missing command: `tagesschau
<subcommand>`" before that help, so every failed run has an ERROR record
(`writeCommanderErr`). The log is built with the run's redaction (`withRedactedOutput`), which replaces a secret in the message only, before it is
escaped: the frame is never touched, and a secret is kept out of the log in either format. `CliDeps.now` makes the
timestamps testable. stdout carries data only, and a record waits for it: the
default `io.err` (`stderrAfterStdout`) holds a record while stdout still has data queued
and writes it, in order, once that is out, so with `2>&1 |` and a slow reader a record
never lands inside the JSON (the search note follows the JSON on every transliterated
search). A failed write to stdout other
than a closed pipe (`handleOutputErrors`, in the bin shim, outside `run()`) is an ERROR
record of `tagesschau.output` (`Could not write to stdout: …`) — also a write cut short when
stdout is a regular file (`> out.json` under a file-size limit or on a full disk: EFBIG,
ENOSPC), which `stdoutWriter` (`io.ts`) writes with `writeAll` and reports as stdout's `error`,
where Node's stream ignored the short count and exited 0 —, in the format argv asks
for and redacted like the run's log (`processLogger`). So are Node's own process warnings
(`installWarningLog`, also installed by the shim): a WARN record of `tagesschau.cli`,
`(node) <name>: <message>`, instead of Node's plain `(node:PID) Warning: …` line (e.g. with
`NODE_TLS_REJECT_UNAUTHORIZED=0`).
Conformance test P23 checks all of this, and its body is shared across the *-cli repos.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`, `types`),
everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, JSON decoding, error mapping, 429/503 retry — mocked transport.
- **`client.test.ts`** — every endpoint's method/URL/query mapping — mocked transport.
- **`types.test.ts`** — a consumer compiled by `tsc` with `exactOptionalPropertyTypes` passes
  `undefined` for every option (starts a process, 30 s), and `undefined` means the default.
- **`cli.test.ts`** — end-to-end command parsing, validation and exit codes — mocked client.
- **`io.test.ts`** — stdout/stderr write errors (a closed stdout pipe exits 0 quietly; an EPIPE on stderr keeps the run's exit code; any other stdout error is an ERROR record of `tagesschau.output`; `stderrAfterStdout` holds a record behind stdout's backlog; `stdoutWriter` writes every byte to a stdout that is a regular file or reports the error) — fake streams.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are P23's.
- **`validate.test.ts`** — `assertValid`, the `run.ts` mapping of
  `TagesschauValidationError`, and the `parity()` helper (`apps/cli/test/helpers.ts`), which sends
  one input through `run()` and through the library on one recording mock transport so
  a test can assert both give the same outcome.
- **`conformance-p*.test.ts`** — the workspace's shared conformance checks from the 2026-10-05
  review, copied across the `*-cli` repos (only the adapter block at the top differs): P1
  credential redaction in CLI output, P2 in library objects, P3 credentials across redirects,
  P4 base-URL validation (its P19 part is skipped: no environment variable here), P5 the
  transport contract (`timeoutMs`, `maxResponseBytes`, headers, bodies), P6 the retry policy,
  P7 pipes and exit codes (spawns the built bin), P8/P9/P13 charset, 2xx shapes and error
  classes, P10 strict parameters and repeated flags, P20 the stderr warning for a plain-`http:`
  base URL, P21 README links only to files the npm package ships (others by their GitHub URL),
  P23 the log on stderr (its body takes the usage-error exit code from the adapter's
  `USAGE_EXIT`, `1` here), P24 the input corpus (every text and token input refuses a blank, invisible, control or half
character, shown escaped; the --ressort, --region and --date tokens go out trimmed and NFC; the search text goes out trimmed and in NFKC,
  or is refused, on the CLI and in the library alike; no id goes into a path here), P25 the
  response corpus (a number a double can't carry exactly, or an empty answer, is an error,
  never a changed value), P26 output integrity (stdout redirected to a file and cut short is an
  `ERROR` record, exit 1; its `-o` tests are skipped, `HAS_OUTPUT_OPTION = false`: the CLI
  writes no files), and P27 (`conformance-p27-big-and-odd-answers`: the built bin under a
  small heap prints a large flat answer with `--compact`, an answer full of DEL characters
  escaped or, past V8's longest string, as one ERROR record of `tagesschau.output`, never a
  heap crash; an answer in two million one-byte chunks is read within a 256 MB heap; a lone
  surrogate or invalid bytes are replaced with U+FFFD and reported in a WARN record, on the
  CLI and in the library). P28–P31 come from the security audit of 2026-10-27 (reference
  `create-cli-template`): P28 hostile error answers (a number with a long run of zeros refused
  in linear time; unterminated control-string introducers and a 16 MB error message cleaned in
  linear time and memory; millions of lone surrogates repaired under a small heap; the base
  URL's credentials scrubbed from JSON-escaped error text and from a redirect's `Location`,
  where tagesschau ends at `Too many redirects`; its 2xx-quote case is skipped, `quotedBody`
  undefined: the client quotes no value of an answer), P29 base-URL credentials (a token
  userinfo scrubbed in every form, a backslash or a repaired scheme refused, requests to the
  parsed host, stdout redaction linear and covering glued URLs), P30 output links (all
  skipped, `HAS_OUTPUT_OPTION = false`), P31 the release pipeline (`release.yml` and
  `tools/sbom/` read as text). P24, P25 and P29 read the library's error by its
  class name through `kitParity` (`apps/cli/test/helpers.ts`). They use mock transports and local
  servers only; none reaches www.tagesschau.de.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; its `interop` job runs the MCP
  server against the official client.
- **images.yml** — build, smoke-test and scan both container images on every push and weekly
  (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs: `pack` (read-only:
  verify the tag matches `apps/cli/package.json`, the release notes, test,
  `npm pack --workspace apps/cli`, the tarball's and the notes' sha256 as job outputs), `sbom`
  (read-only: the CycloneDX SBOMs, scoped to the `apps/cli` workspace, made with the tool locked
  in `tools/sbom/` and installed with `npm ci --ignore-scripts --prefix tools/sbom`) and
  `release`, the only job with `contents: write`: no checkout and no npm, it checks the
  downloaded tarball and notes against the pack job's digests and runs only `gh release create`
  (tarball, both SBOMs, notes). To update the SBOM tool, change its version in
  `tools/sbom/package.json` and run `npm install --package-lock-only --ignore-scripts` there;
  like `tools/docs/`, its install is never chained into an npm script. The release also carries
  both image archives, their SBOMs, `SHA256SUMS` and signed provenance (see
  [Container image](#container-image)).
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): publishes the release's own files, both tarballs to npm via OIDC **Trusted
  Publishing** (no stored `NPM_TOKEN`) with provenance and both images to ghcr.io, each checked
  first against the immutable release and the provenance `release.yml` signed.
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/tagesschau-mcp` (bin
`tagesschau-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getBriefing, getRegionalNews, getTopicCoverage, getLiveStreams, getNewsFeed, getArticle), with their traps built in. A briefing keeps the homepage's editorial order, leads with `breakingNews`, sorts each Ressort feed newest first (the feeds are not in date order) and lists every item once by `sophoraId` or `shareURL` (the sport feed repeats items; stories already among the top stories are dropped from the Ressort lists); a Ressort feed's items are grouped under that Ressort even without their own (every sport item). A Bundesland is resolved by `resolveState`: region id, name, code, English name or a city of the skill's table, umlauts and case folded by `fold`; "Frankfurt" alone is `ambiguous` (am Main: Hessen, Oder: Brandenburg). Each state is one request of its own (states asked together share one page, and a quiet state was crowded out); an item already listed under an earlier state of the call is counted (`alsoUnder`), not repeated; a topic is matched here on title, topline, teaser and tags, since the API drops the region when a Ressort is sent. The search's page is 1-based (the API's `resultPage` is 0-based), its hits are split into stories and videos, newest first, near-identical ones (one title the same day) listed once, with a timeline by Europe/Berlin days. Channels keep `streams` whole (an object by protocol). An article is `client.article(id)`: its text blocks with HTML dropped (`plainText`), boxes and related items with their `articleId`, media counted; a 404 is `empty` with the reason (Depublizierung). Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the six tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions (the API's budget of 60 requests an hour; summarise and link, never republish), the licence (ARD-aktuell's editorial content: copyrighted, private and non-commercial use only, no republication, the CC BY-NC-ND exception and the terms' link), the hints the server's messages give. A result's `source` is the request it came from, several in braces (`{homepage,news/?ressort=sport}`); a state's name becomes its region id there. An answer another host gave after a redirect carries `unconfirmed` (and its verdict starts "Unconfirmed"): its links are that host's. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`TagesschauClient` as `Client`, `TagesschauError` as `ClientError`, `TagesschauNetworkError` as `NetworkError`, `apiBase`). `apiBase` is the base URL plus `/api2u`, which every request goes to. The default transport is `serverTransport(nodeHttpTransport)`: the client's `hourlyBudget` (`packages/client/src/budget.ts`) keeps the whole server process to the API's 60 requests an hour, refusing the 61st in a sliding hour before it is sent, with the time the next one is possible. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop of this client, which follows redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait, so nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../tagesschau-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the six tools, the traps). The mock API is the client's `test/fixtures.ts`
(`tagesschauApi`, `tagesschauAnswer`): it answers like the API (the feeds by `ressort`, `regions`
and `date`, the search by text and page, an article by its path, 404 for an unknown one) over live
answers of 2026-11-19 cut to the fields the tools read: the homepage (10 top stories, 14 regional
items), 12 items of the sport feed (two repeated, one from 2024, no ressort), the first 10 of
Berlin's feed (rbb items tagged with Berlin and Brandenburg), a search for "Bundestag" (109 hits),
the 8 channels and one article's details. The stdio tests start the built bin (30 s each).
`tools/interop/` checks the built server against the official client 2.5.0 (stdio and HTTP; legacy,
auto and pinned 2026-07-28) in ci.yml's `interop` job; it has its own lockfile and is never
installed by the workspace, release or publish runs; the calls it makes and the mock's answers (one
per path: the homepage, a feed, the search, the channels, one article) are in
`tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`: `channels` against two recorded channels), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked;
on macOS port 5000 is often taken by the AirPlay receiver, hence 5055):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/tagesschau-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/tagesschau-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/tagesschau-cli` and `…/tagesschau-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill. In a container
the CLI reads the cgroup limits (`limits.ts`): under a memory limit the default
`--max-response-bytes` is an eighth of it, under a pids limit below 12 it refuses before any
request, and a leading program name (`docker run <image> tagesschau homepage`) is dropped.

## Website

The project website — <https://maschinenlesbar.org/tagesschau-cli/> in English and
<https://maschinenlesbar.org/tagesschau-cli/de/> in German — is built from `site/`
with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components
and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI, so change it in all of them together. When the
README intro changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/tagesschau-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.
