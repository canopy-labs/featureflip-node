# Changelog

## 2.22.0 — 2026-12-30

### Changed

- Republished in lockstep with `@featureflip/edge` 2.22.0. This package has no source changes of its own. Recorded here because the npm release tag publishes all five JavaScript packages at a single version.

## 2.21.0 — 2026-12-29

### Changed

- Republished in lockstep with `@featureflip/browser` 2.21.0. This package has no source changes of its own. Recorded here because the npm release tag publishes all five JavaScript packages at a single version.

## 2.20.2 — 2026-12-22

### Changed

- Republished in lockstep with `@featureflip/js` 2.20.2. This package has no source changes of its own. Recorded here because the npm release tag publishes all five JavaScript packages at a single version.

## 2.20.1 — 2026-12-02

### Fixed

- In Next.js, a client first created inside a request (a Server Component, Route Handler or `getServerSideProps`) now applies every flag change instead of only the first one after connecting (via `@featureflip/js`). (#6341)

## 2.20.0 — 2026-11-18

### Added

- NestJS module at `@featureflip/node/nestjs`: `FeatureflipModule.forRoot()` and `forRootAsync()` register a global, injectable `FeatureflipClient`, wait for initial flag load before the app starts, and close the client on shutdown. `@nestjs/common` is an optional peer dependency; the main entry never loads it.

## 2.19.2 — 2026-11-16

### Security

- The SDK key is now redacted from every log line the SDK emits, including error messages from the HTTP stack (via `@featureflip/js`). (#5167, #5166)

## 2.19.1 — 2026-11-09

### Changed

- Republished in lockstep with `@featureflip/browser` 2.19.1. This package has no source changes of its own. Recorded here because the npm release tag publishes all five JavaScript packages at a single version.

## 2.19.0 — 2026-11-07

### Added

- Opt-in snapshot store: with `snapshotStore` set, the SDK saves the flag configuration as it receives it, and a later start that can't reach the Evaluation API loads the saved copy instead of serving defaults. A built-in `FileSnapshotStore` writes it to a local file, and you can implement the store interface to share one snapshot through something like Redis. A snapshot older than `maxSnapshotAgeSeconds` (24 hours by default) is ignored. `client.startupInfo` reports whether the client started from the live API, a snapshot, or neither. Off unless you set it. (#4652)

### Fixed

- With a snapshot store configured and nothing stored yet, a failed or timed-out initial fetch now logs a warning naming the cause (HTTP status, timeout or error), never the SDK key. It used to log nothing. (#5153)
- The 'option ignored' warning about `maxSnapshotAgeSeconds` on a reused client now appears only when the option was actually passed. (#5151)

## 2.18.0 — 2026-10-30

### Fixed

- A rollout whose Bucket by value is an array, a plain object, a `Map` or a `Set` (empty or not) can't be bucketed, so the rule is skipped like one with no value, as in the evaluation engine and every other SDK. (#4572)

### Changed

- The local evaluator now resolves the built-in user identifier like the evaluation engine: `user_id` when present and non-null, otherwise `userId`. A context carrying both spellings no longer reads `userId` ahead of `user_id`, and a `null` `user_id` falls through to `userId`. An empty string is a value. The default Bucket by is now `user_id`. (#4518)

## 2.17.2 — 2026-10-27

### Changed

- Republished in lockstep with `@featureflip/browser` 2.17.2. This package has no source changes of its own. Recorded here because the npm release tag publishes all five JavaScript packages at a single version. (#4358)

## 2.17.1 — 2026-10-27

### Changed

- The type declarations now ship as one rolled-up `.d.ts` per entry point instead of a file per source module. The exported types are unchanged. (#4346)

## 2.17.0 — 2026-10-27

### Changed

- Republished in lockstep with `@featureflip/edge` 2.17.0. This package has no source changes of its own. Recorded here because the npm release tag publishes all five JavaScript packages at a single version. (#4210)

## 2.16.0 — 2026-10-26

### Added

- Evaluation events now carry the reason for the read (`rule-match`, `fallthrough`, `flag-disabled`, `prerequisite-failed`, `error` or `flag-not-found`) and, on a rule match, the matched rule's id as `ruleId`. The flag Analytics tab uses them to show which part of the targeting served the traffic; events from older SDK versions count as an unknown source. `EvaluationDetail` is unchanged. (#4268)

## 2.15.0 — 2026-10-22

### Changed

- A percentage rollout that can't bucket the context (no `user_id`, or no value for its bucket-by attribute) now skips the rule and evaluation continues with the next rule or the fallthrough. Previously the SDK served the rollout's first variation, which is the variation being rolled out. A warning is logged once per flag and rule. (#4236)
- Malformed variation references now evaluate to reason `Error` the way the Evaluation API does. A rule or fallthrough that serves a key the flag doesn't define (the detail already reported `Error` and the default) no longer reports the rule id, and a served empty-string key with no empty-string variation is now an `Error` too. A flag whose prerequisite serves an undefined variation, or whose own off variation is undefined, now reports `Error` (still serving its off variation) instead of `PrerequisiteFailed` or `FlagDisabled`. (#4236)
- Decimal numbers used as a rollout bucket value now hash in one canonical spelling shared with the Evaluation API (for example `1.0` hashes as `1`), so the same context gets the same variant in every SDK. Integer values are unchanged. A context whose user id is a non-integer number may get a different variant. (#4236)

## 2.14.1 — 2026-10-21

### Changed

- Republished in lockstep with `@featureflip/js` 2.14.1. This package has no source changes of its own. Recorded here because the npm release tag publishes all five JavaScript packages at a single version. (#1372)

## 2.14.0 — 2026-10-20

### Added

- Requests now identify this SDK as well as the js SDK it runs on: `User-Agent: featureflip-js/<version> featureflip-node/<version>`. Before this they carried only `featureflip-js/<version>`, and with the js SDK's version rather than this package's, so Node usage was counted as js usage. Requires `@featureflip/js` 2.13.0 or later, which this release now depends on. (#4145)
- A `wrappers` option for libraries that wrap this SDK, such as `@featureflip/openfeature-node`. Each `name/version` token is sent after `featureflip-node/<version>`. (#4145)

## 2.13.0 — 2026-10-20

### Changed

- Republished in lockstep with `@featureflip/js` 2.13.0. This package has no source changes of its own. Because it runs on `@featureflip/js`, its requests now carry the js SDK's `User-Agent: featureflip-js/<version>`; identifying as `featureflip-node` itself is tracked in #4145. Recorded here because the npm release tag publishes all four JavaScript packages at a single version. (#4144)

## 2.12.0 — 2026-10-20

### Changed

- Republished in lockstep with `@featureflip/browser` 2.12.0. This package has no source changes of its own; the new `bootstrap` option is browser-only. Recorded here because the npm release tag publishes all four JavaScript packages at a single version. (#4095)

## 2.11.1 — 2026-10-09

### Changed

- `package.json` now declares `"sideEffects": false`. Loading the package does nothing on its own: no globals, no timers, no listeners, no patched built-ins. Bundlers (webpack, Rollup, esbuild, Vite) can now drop an unused import of it and tree-shake its unused exports, where before they had to keep the whole module in case loading it mattered. A test now loads both of its builds (ESM and CommonJS) in a clean Node process on every change and fails if that stops being true. No runtime behaviour changes. (#3562)

## 2.11.0 — 2026-10-07

### Changed

- Republished in lockstep with `@featureflip/browser` 2.11.0. This package had no source changes of its own, and it is not affected by the browser SDK's new flag read reporting: read reporting is a client-side SDK change that this server-side SDK does not make. Recorded here because the npm release tag publishes all four JavaScript packages at a single version, so this version exists on npm with no change of its own to describe. (#3545)

## 2.10.0 — 2026-09-18

### Fixed

- Picks up the js-sdk 2.10.0 SSE fallback fix through its `@featureflip/js` dependency. After five consecutive stream failures — about 31 seconds of unreachability — this SDK used to start polling and never retry the stream again, so a long-running Node process lost real-time updates until it restarted and polled `/v1/sdk/flags` forever. Polling is now additive: it covers the outage, the stream keeps retrying underneath, and the next delivered `sync` retires the poller. The same release jitters the reconnect delay and resets the failure counter on a delivered `sync` rather than on `open`. See the `@featureflip/js` changelog for the full account. (#3071)

## 2.9.0 — 2026-09-01

### Fixed

- Picks up the js-sdk 2.9.0 operator-spelling fix through its `@featureflip/js` dependency: a condition operator is now recognised however it is spelled, so `NotEquals`, `notequals`, `NOTEQUALS` and `not_equals` all resolve to the same operator where only the canonical PascalCase label did before. This converges the js, go, ruby and php SDKs on one definition of "recognised operator" — until now a single saved rule could serve different variations to two users purely by which SDK their service ran. No SDK gets stricter, so no configuration that evaluated before stops doing so. See the `@featureflip/js` changelog for the full account. (#2374)

## 2.8.0 — 2026-08-26

### Changed

- Picks up the js-sdk 2.8.0 date-operand change: a `Before`/`After` operand must be ISO-8601 or Unix seconds, so non-ISO formats like `05/15/2023` and `Jan 1 2024` match nothing rather than resolving in the host's local timezone, and the ISO `T`/`Z` designators are case-sensitive. (#2480)

- A `Before`/`After` date operand that matches the ISO grammar but names no real calendar day now matches nothing, where it previously **rolled over into the following month**. `2024-02-30` resolved to 2024-03-01, `2023-02-29` (2023 is not a leap year) to 2023-03-01 and `2024-04-31` to 2024-05-01 — so a rule evaluated against a date its author never wrote. The evaluation engine and the C#, Go, Python and Java SDKs have always rejected these, so this converges the SDKs rather than making this one an outlier; until now a single saved rule could serve different variations to two users purely by which SDK their service ran. Follows #2480, which pinned the date *grammar* — an unreal day is **inside** that grammar, because a character class cannot express "is a real day", so the grammar guard was silent on it. (#2491)

- The leap-year rule is applied in full, including the century exception: `1900-02-29` and `2100-02-29` match nothing (divisible by 100 but not 400), while `2000-02-29` and `2024-02-29` continue to match. The check runs on the operand's **written** date, before any offset is applied, so `2024-02-30T00:00:00+05:00` is rejected even though it would resolve to 2024-02-29T19:00Z — a date that does exist. (#2491)

**If you have a targeting rule using one of these operands**, rewrite it as the date you meant. The Management API has rejected an unreal day on write since #2480 (`PortableDateOperand` round-trips every grammar-matched operand through the engine's parser), so a rule saved from that release onward cannot carry one — only rules saved earlier are affected.

### Fixed

- A `Before`/`After` date operand that resolves outside the representable date range now matches nothing, where it previously resolved to a real instant. The evaluation engine parses with `DateTimeOffset.TryParse`, so its accepted range is 0001-01-01T00:00:00Z to 9999-12-31T23:59:59.999Z and it matches nothing outside that; this SDK resolved past **both** ends, so a single saved rule served different variations to two users purely by which SDK their service ran. (#2500)

- The two reachable shapes are a **year-zero** operand and an operand carried out of range **by its offset**. `0000-01-01` is inside the ISO grammar and is a real proleptic date (`0000-02-29` exists — year 0 is divisible by 400), so neither #2480's grammar guard nor #2491's calendar-day check excluded it. Separately, `[0-9]{4}` constrains only the **written** year while a timezone offset moves the resolved instant, so `0001-01-01T00:00:00+05:00` fell below the floor and `9999-12-31T23:59:59-05:00` rose above the ceiling from years the grammar allows. The check therefore runs on the **resolved** instant — deliberately unlike #2491's, which runs on the written date. (#2500)

- The exact boundaries remain accepted: `0001-01-01`, `0001-01-01T05:00:00+05:00`, `9999-12-31T23:59:59Z` and `9999-12-31T18:59:59-05:00` all still resolve. (#2500)

**If you have a targeting rule using one of these operands**, rewrite it as the date you meant. The Management API has rejected them on write since #2480 (`PortableDateOperand` round-trips every grammar-matched operand through the engine's own parser, so it inherits the range bound), meaning only rules saved before that release can carry one.

## 2.7.1 — 2026-08-24

### Fixed

- Picks up the js-sdk 2.7.1 date-operand fixes: a NUL- or separator-bearing operand no longer resolves in the host's local timezone, the trimmed whitespace class matches the engine's, and hour 24 matches nothing. (#2468)

## 2.7.0 — 2026-08-24

### Fixed

- Analytics events survive a transient failure of the events endpoint, and a non-2xx from it is no longer mistaken for a successful send. Both come from `@featureflip/js`. (#2456)

## 2.6.1 — 2026-08-23

### Changed

- Picks up `@featureflip/js` 2.6.1, which carries the fail-closed operator handling, the uniform `identify()`/`track()` payload, and config-payload validation. No change in this package's own code.

## 2.6.0 — 2026-08-20

### Changed

- Inherits this release's js-sdk changes: a type-mismatched read returns the caller's default and reports `'Error'` (#2281), and a closed handle serves the caller's default and reports not-initialized (#2310).

## 2.5.4 — 2026-08-18

### Fixed

- `require('@featureflip/node')` threw at module load. The CommonJS build loads `@featureflip/js` when the module is first required, and that package's CommonJS entrypoint was broken in every release since the first. Fixed in `@featureflip/js` 2.5.4; ESM consumers were unaffected (#2245).

## 2.5.3 — 2026-08-05

### Fixed

- `LICENSE` is now the verbatim Apache-2.0 text. Three phrases in the operative sections had been reworded and the appendix dropped, which left automated license scanners unable to identify it. The license itself is unchanged; the file now says what it always claimed to.
- The README's License section said MIT. `LICENSE`, `package.json` and the npm listing have always said Apache-2.0, which is the actual license.

## 2.5.2 — 2026-08-02

### Fixed

- Inherits the `@featureflip/js` 2.5.2 fix: the `User-Agent` reports the SDK's real version instead of the `0.1.0` it had been pinned to since the first release (#2141).

## 2.5.1 — 2026-07-30

### Fixed

- Inherits the `@featureflip/js` 2.5.1 fix: `on('update')` resolves prerequisites back to their dependents, so a dependent of a toggled prerequisite is no longer omitted from the reported keys (#2087).
- Inherits the `@featureflip/js` 2.5.1 fix: a same-version flag delta is applied rather than discarded, so two edits inside the same wall-clock second no longer leave the client evaluating the pre-edit configuration (#2090).
- Inherits the `@featureflip/js` 2.5.1 fix: full-snapshot change detection compares configuration rather than the second-granular `version`, so a same-second edit straddling a poll or SSE `sync` is reported to `on('update')` instead of silently applied (#2088).

## 2.5.0 — 2026-07-29

### Added

- **Flag-update hook.** `client.on('update', keys => …)` and `client.off(...)`, surfaced from `@featureflip/js`. Fires when flag configuration changes after startup, with the affected flag keys batched into one call; returns an unsubscribe function. Used by `@featureflip/openfeature-node` to emit OpenFeature's `PROVIDER_CONFIGURATION_CHANGED` (#1866).
- **`onEvaluation` inspector callback** via the `inspectors` config option (#1800).

### Fixed

- Inherits the `@featureflip/js` 2.5.0 fixes: `Error` reason for an undefined served variation (#1989), `prerequisiteKey` on analytics events (#1919), poison-metadata isolation (#1918), `userId` alias resolution (#1922), and numeric-config validation (#1917).

## 2.4.0 — 2026-07-13

### Added

- OpenFeature provider, published separately as `@featureflip/openfeature-node` (#1227).

### Fixed

- Outage-recovery hardening inherited from `@featureflip/js`: non-terminal initialization and SSE `sync` full-replace (#1863, #1896).

### Changed

- Enforced `tsc --noEmit` typecheck gate added to CI (#1465).

## 2.3.0 — 2026-06-19

### Fixed

- Cross-SDK evaluation parity fixes inherited from `@featureflip/js`: any-of relational operators (#1443), case-sensitive `MatchesRegex` (#1453) and semver prerelease (#1454), engine-aligned date operators (#1455), type-aware numeric equality (#1458), keyless-rollout control variation (#1457), fail-closed segment rules (#1459), and rollout-with-no-variations guard (#1469).

## 2.2.0 — 2026-06-16

### Added

- Semantic-version condition operators for local rule evaluation (#1409).

## 2.1.0 — 2026-05-27

### Added

- **Prerequisite flag support** (#1028).

### Changed

- Monorepo converted to npm workspaces (#1207).

## 2.0.0 — 2026-04-08

### BREAKING

- **Public `FeatureflipClient` constructor removed.** The only way to obtain a client is now the static factory `FeatureflipClient.get(config)`. The factory dedupes by SDK key: repeated calls with the same key return handles pointing at a single shared underlying client. This aligns the Node SDK with the same singleton-by-construction pattern used by `@featureflip/js` 2.0, making per-request instantiation in Express/Fastify/NestJS handlers harmless instead of leaking SSE connections and background tasks.

  **Migration:**

  Before:
  ```ts
  import { FeatureflipClient } from '@featureflip/node';

  const client = new FeatureflipClient({ sdkKey: 'your-sdk-key' });
  await client.waitForInitialization();
  ```

  After:
  ```ts
  import { FeatureflipClient } from '@featureflip/node';

  const client = FeatureflipClient.get({ sdkKey: 'your-sdk-key' });
  await client.waitForInitialization();
  ```

  Or, as a one-liner that waits for init:
  ```ts
  const client = await FeatureflipClient.create({ sdkKey: 'your-sdk-key' });
  ```

- **`close()` is now refcounted** via `@featureflip/js` 2.0. When multiple handles share one cached core, closing one handle does not shut down the core — background tasks and the SSE connection stay alive until the last handle is closed.

### Added

- `FeatureflipClient.get(config)` — static factory, the new primary entry point.
- `FeatureflipClient.create(config)` continues to work and is now implemented in terms of `get()`.

### Changed

- Bumped `@featureflip/js` peer to 2.0 to pick up the singleton factory.

## 1.0.0

Initial release.
