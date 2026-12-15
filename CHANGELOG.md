# Changelog

## [0.14.4](https://github.com/horopter-dev/horopter/compare/v0.14.3...v0.14.4) (2026-12-15)


### Bug Fixes

* **deps:** move to Go 1.27.5 and golang.org/x/net v0.64.0 ([#193](https://github.com/horopter-dev/horopter/issues/193)) ([3bc7442](https://github.com/horopter-dev/horopter/commit/3bc744244e0ecfacc44a15543cf347c746e3108f))

## [0.14.3](https://github.com/horopter-dev/horopter/compare/v0.14.2...v0.14.3) (2026-11-12)


### Bug Fixes

* **deps:** update go to 1.27.4 ([#165](https://github.com/horopter-dev/horopter/issues/165)) ([f0d3ce0](https://github.com/horopter-dev/horopter/commit/f0d3ce063256364cac4d78109d2b75d40f0800c1))

## [0.14.2](https://github.com/horopter-dev/horopter/compare/v0.14.1...v0.14.2) (2026-10-28)


### Bug Fixes

* **ci:** give each snapshot ko image its own local repository ([#147](https://github.com/horopter-dev/horopter/issues/147)) ([8e19f1d](https://github.com/horopter-dev/horopter/commit/8e19f1d6e96669c46df5760cb1f2bcf7bdfee73c))
* **deps:** move to Go 1.27.3 ([#145](https://github.com/horopter-dev/horopter/issues/145)) ([9324b4b](https://github.com/horopter-dev/horopter/commit/9324b4bde75ecd0e1363da64269fc64d8c9d8f47))
* **deps:** update module golang.org/x/net to v0.62.0 [security] ([#149](https://github.com/horopter-dev/horopter/issues/149)) ([61b1638](https://github.com/horopter-dev/horopter/commit/61b1638618ad99551d384e0feb22412d951a7f45))


### Code Refactoring

* cut comment blocks in cmd/horo ([#134](https://github.com/horopter-dev/horopter/issues/134)) ([fb6c84e](https://github.com/horopter-dev/horopter/commit/fb6c84e6b6db5e3578c4e8930f0bd66b0c864bd8))
* cut comment blocks in cmd/horoctl ([#139](https://github.com/horopter-dev/horopter/issues/139)) ([d1a738b](https://github.com/horopter-dev/horopter/commit/d1a738b03977c579f977c35a0e6923f02e5f7e57))
* cut comment blocks in egress and ingress ([#131](https://github.com/horopter-dev/horopter/issues/131)) ([0252730](https://github.com/horopter-dev/horopter/commit/0252730810c974e740c9e915bc62522040bee2be))
* cut comment blocks in hack/ scripts ([#137](https://github.com/horopter-dev/horopter/issues/137)) ([a7a73c0](https://github.com/horopter-dev/horopter/commit/a7a73c0e1b1dd6dbbdb52a8ae7ec7dccb7c30d86))
* cut comment blocks in internal/auth ([#135](https://github.com/horopter-dev/horopter/issues/135)) ([71ee4ac](https://github.com/horopter-dev/horopter/commit/71ee4acd512a70dd90d55c042760ed23c63b6461))
* cut comment blocks in internal/core ([#136](https://github.com/horopter-dev/horopter/issues/136)) ([292513c](https://github.com/horopter-dev/horopter/commit/292513cac3d601eee45c945793e7b9036967e746))
* cut comment blocks in internal/telemetry ([#142](https://github.com/horopter-dev/horopter/issues/142)) ([70b3856](https://github.com/horopter-dev/horopter/commit/70b3856108eacce582ce67e56e78045f4cc455a7))
* cut comment blocks in the Flux client and the adapters ([#140](https://github.com/horopter-dev/horopter/issues/140)) ([4167dc2](https://github.com/horopter-dev/horopter/commit/4167dc28957e78ea3898d285de742164e621a722))
* cut comment blocks in the remaining Go packages ([#141](https://github.com/horopter-dev/horopter/issues/141)) ([0e3c111](https://github.com/horopter-dev/horopter/commit/0e3c111aa982634ab8b00022b421dd6f27e9e66a))
* cut comment blocks in the store ([#132](https://github.com/horopter-dev/horopter/issues/132)) ([1cf328e](https://github.com/horopter-dev/horopter/commit/1cf328e44b7fc9c3a1789e82e31b9a97c1f552ea))

## [0.14.1](https://github.com/horopter-dev/horopter/compare/v0.14.0...v0.14.1) (2026-10-13)


### Bug Fixes

* **release:** write casks with postflight_steps (HOR-121) ([#118](https://github.com/horopter-dev/horopter/issues/118)) ([61143be](https://github.com/horopter-dev/horopter/commit/61143be2b7f91ed212ae5061bcaf4f0b1acd54f9))

## [0.14.0](https://github.com/horopter-dev/horopter/compare/v0.13.0...v0.14.0) (2026-10-13)


### Features

* publish horo and horoctl as casks to the Homebrew tap (HOR-51) ([#112](https://github.com/horopter-dev/horopter/issues/112)) ([258d0f2](https://github.com/horopter-dev/horopter/commit/258d0f2fdd7872d5332dbbe0f0d2d604ac0f3f6f))


### Bug Fixes

* **flux:** drop a title's trailing \r and keep acronyms whole ([#108](https://github.com/horopter-dev/horopter/issues/108)) ([5a06498](https://github.com/horopter-dev/horopter/commit/5a06498ab4cb418fdb909a4bfed0ad5562a2e37c))

## [0.13.0](https://github.com/horopter-dev/horopter/compare/v0.12.0...v0.13.0) (2026-10-12)


### ⚠ BREAKING CHANGES

* **ingress:** POST /v1/events/flux answers 404. Run horopter-flux in the cluster instead, and delete the notification-controller Provider and Alert that pointed at the route.

### Features

* **ingress:** retire POST /v1/events/flux ([#106](https://github.com/horopter-dev/horopter/issues/106)) ([d7b5d10](https://github.com/horopter-dev/horopter/commit/d7b5d10818112d4a88b5d5671f94732deb40bf83))

## [0.12.0](https://github.com/horopter-dev/horopter/compare/v0.11.2...v0.12.0) (2026-10-12)


### ⚠ BREAKING CHANGES

* **horo:** horo run --strict with no ingress URL or key exits 1, not 2.

### Bug Fixes

* **horo:** --strict closes a start that may have been stored ([#105](https://github.com/horopter-dev/horopter/issues/105)) ([f46dc69](https://github.com/horopter-dev/horopter/commit/f46dc696457e999fa2118d0bce342cc13332e509))
* **horo:** both --strict refusals exit 1 ([#102](https://github.com/horopter-dev/horopter/issues/102)) ([18d3878](https://github.com/horopter-dev/horopter/commit/18d3878bb2ac3ef1b67724ffbe5944b27356db83))

## [0.11.2](https://github.com/horopter-dev/horopter/compare/v0.11.1...v0.11.2) (2026-10-12)


### Bug Fixes

* **deploy:** publish the trial stack's APIs on loopback only ([#99](https://github.com/horopter-dev/horopter/issues/99)) ([adbfded](https://github.com/horopter-dev/horopter/commit/adbfdedb253cc01b7d381423f1b6d46f90990c99))

## [0.11.1](https://github.com/horopter-dev/horopter/compare/v0.11.0...v0.11.1) (2026-10-12)


### Bug Fixes

* **flux:** end a release change when helm-controller sets Released ([#96](https://github.com/horopter-dev/horopter/issues/96)) ([65ad986](https://github.com/horopter-dev/horopter/commit/65ad986a9b43505405e06b8d79ed9c74ba2a0d85))
* **flux:** post a ref's events in the order they were derived ([#98](https://github.com/horopter-dev/horopter/issues/98)) ([5242c62](https://github.com/horopter-dev/horopter/commit/5242c6217d0aac8502596c17950083dc17d80f30))
* **flux:** post a release attempt once helm-controller writes it ([#97](https://github.com/horopter-dev/horopter/issues/97)) ([d26d9a4](https://github.com/horopter-dev/horopter/commit/d26d9a4759051bd6bf92c52affe55108e87cfd57))


### Code Refactoring

* **horo:** horo run carries its lifecycle as core.Lifecycle ([#94](https://github.com/horopter-dev/horopter/issues/94)) ([2a037d2](https://github.com/horopter-dev/horopter/commit/2a037d2e5e0ccf6313659fdf54ad95036d9a21bb))

## [0.11.0](https://github.com/horopter-dev/horopter/compare/v0.10.0...v0.11.0) (2026-10-11)


### Features

* **horo:** horo run --report writes what it recorded ([#92](https://github.com/horopter-dev/horopter/issues/92)) ([d073326](https://github.com/horopter-dev/horopter/commit/d073326e532542c43b294019e3d01737436ccd63))

## [0.10.0](https://github.com/horopter-dev/horopter/compare/v0.9.0...v0.10.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **horo:** --output is gone, not aliased; replace it with --format in scripts.

### Features

* every binary reports --version and --build-info ([#90](https://github.com/horopter-dev/horopter/issues/90)) ([7ddba64](https://github.com/horopter-dev/horopter/commit/7ddba6452e09b22da4af5bb529606d1d4ba2a723))
* **horo:** --format replaces --output ([#91](https://github.com/horopter-dev/horopter/issues/91)) ([5ce42ac](https://github.com/horopter-dev/horopter/commit/5ce42acae4a0a4dc3027976b8d171d48dd9d3a4a))
* **horo:** add --version ([#88](https://github.com/horopter-dev/horopter/issues/88)) ([d3c2674](https://github.com/horopter-dev/horopter/commit/d3c267462ed82a96452c5b820fc8a8d3c91c2391))

## [0.9.0](https://github.com/horopter-dev/horopter/compare/v0.8.0...v0.9.0) (2026-10-10)


### Features

* add a grafana profile to the release compose asset ([#86](https://github.com/horopter-dev/horopter/issues/86)) ([4d254ae](https://github.com/horopter-dev/horopter/commit/4d254ae176689059fd632ed892ba21b4d2aed256))

## [0.8.0](https://github.com/horopter-dev/horopter/compare/v0.7.2...v0.8.0) (2026-10-09)


### Features

* add horopter-flux, a client that records Flux from object state ([#83](https://github.com/horopter-dev/horopter/issues/83)) ([9df7f91](https://github.com/horopter-dev/horopter/commit/9df7f9169a943af996d954f14ae12c71e55e50cf))

## [0.7.2](https://github.com/horopter-dev/horopter/compare/v0.7.1...v0.7.2) (2026-10-09)


### Bug Fixes

* **deps:** move to Go 1.27.2 and golang.org/x/net v0.60.0 ([#74](https://github.com/horopter-dev/horopter/issues/74)) ([3858d43](https://github.com/horopter-dev/horopter/commit/3858d4348feadd0bd1e0f35e5f1ab36a8935c058))

## [0.7.1](https://github.com/horopter-dev/horopter/compare/v0.7.0...v0.7.1) (2026-10-08)


### Bug Fixes

* **egress:** give the read-too-large 422 a remedy that works ([#71](https://github.com/horopter-dev/horopter/issues/71)) ([bd8fa83](https://github.com/horopter-dev/horopter/commit/bd8fa838f6f6920578704af9e094c82e36a97736))

## [0.7.0](https://github.com/horopter-dev/horopter/compare/v0.6.0...v0.7.0) (2026-10-06)


### Features

* **ingress:** keep Flux event metadata as attributes ([#68](https://github.com/horopter-dev/horopter/issues/68)) ([cc001d9](https://github.com/horopter-dev/horopter/commit/cc001d92fed6fc1a02c2d2088830785422e57319))

## [0.6.0](https://github.com/horopter-dev/horopter/compare/v0.5.2...v0.6.0) (2026-10-06)

### Features

* **core:** a change is titled by its **start**: the title of its earliest start event that has
  one, instead of its last event's. The start says what changed; later events say how it went,
  and keep their titles on themselves. Without a titled start the old rule stands (last
  non-empty title, else the first event's type). **Behaviour change:** a change whose start
  and outcome both carry titles now shows the start's — e.g. "Deploy v2.5.0" rather than
  "Done". ([#64](https://github.com/horopter-dev/horopter/pull/64))
* **ingress:** a Flux rollout is titled by its commit: the subject source-controller's
  `NewArtifact` quotes (truncated by Flux to about 50 characters), so a Grafana annotation of
  the rollout reads as the commit rather than `Reconciliation finished in …`.
  ([#65](https://github.com/horopter-dev/horopter/pull/65))

### Upgrading

* Schema version 11: `horopter-migrate` adds `change.title_started_at` and **retitles existing
  changes** that have a titled start event by the same rule, so a rebuild afterwards changes
  nothing. Existing Flux rollouts take their `NewArtifact` title as it was stored, in the
  `stored artifact for commit '…'` form; rollouts after the upgrade show the bare subject.

## [0.5.2](https://github.com/horopter-dev/horopter/compare/v0.5.1...v0.5.2) (2026-10-06)


### Bug Fixes

* **egress:** size reads by the columns they return ([#61](https://github.com/horopter-dev/horopter/issues/61)) ([acf7781](https://github.com/horopter-dev/horopter/commit/acf778107255c96812aee63adcde76c9b6d7f43c))

## [0.5.1](https://github.com/horopter-dev/horopter/compare/v0.5.0...v0.5.1) (2026-10-06)


### Bug Fixes

* **egress:** refuse subject patterns too costly for Postgres to compile ([#58](https://github.com/horopter-dev/horopter/issues/58)) ([b83d34c](https://github.com/horopter-dev/horopter/commit/b83d34cd5bf4c77f0fb539613da30ec87d2dc21f))

## [0.5.0](https://github.com/horopter-dev/horopter/compare/v0.4.1...v0.5.0) (2026-10-06)

### Features

* **egress:** `subject` is now a pattern, matched against **every** subject a change touched up
  to its end rather than only its last event's. It uses a credential's `--subject-pattern`
  syntax (`path.Match`: `*` within one `/` segment, `?`, `[...]`) plus `{a,b}` alternation;
  repeat `subject` to OR several. `subject=*/lastlight/*` finds every change that touched the
  `lastlight` namespace. A malformed pattern, invalid UTF-8 or a reversed range such as `[9-0]`
  is answered `400`. **Behaviour change:** a plain `subject=X` now also matches a change in which
  any earlier event had subject `X`. ([#57](https://github.com/horopter-dev/horopter/pull/57))
* **ingress:** the Flux route records kustomize-controller's `Progressing` changeset, one event
  per changed object (`Deployment/lastlight/cloudflared configured`) on the rollout's change, so a
  change records what a commit changed. **Behaviour change:** these events' subjects are the
  applied objects, so a Flux credential issued with `--subject-pattern` is now answered `403` on
  every changeset; issue the Flux credential unscoped.
  ([#54](https://github.com/horopter-dev/horopter/pull/54))

### Upgrading

* Schema version 10: `horopter-migrate` adds `change.subject_first_seen` and backfills it from
  the event log. ([#55](https://github.com/horopter-dev/horopter/pull/55))

## [0.4.1](https://github.com/horopter-dev/horopter/compare/v0.4.0...v0.4.1) (2026-10-06)

### Bug Fixes

* **telemetry:** HTTP metric exemplars no longer carry the request's `Host`. A caller using a
  long host name, such as Flux calling ingress by its full service name, pushed an exemplar
  past Prometheus's 128-rune label limit, so the exemplar was dropped and every scrape logged
  `exemplar labels have … runes, exceeding the limit of 128`. Exemplars now carry only their
  trace and span IDs. ([#51](https://github.com/horopter-dev/horopter/pull/51), closes
  [#50](https://github.com/horopter-dev/horopter/issues/50))

## [0.4.0](https://github.com/horopter-dev/horopter/compare/v0.3.0...v0.4.0) (2026-10-05)

### Features

* **ingress:** `POST /v1/events/flux` takes Flux notification-controller's `generic` provider
  payload and records one change per Git revision: `NewArtifact` starts it, and each
  Kustomization's first success or failure at that revision ends it. A Kustomization failure is
  also recorded as a point of its own, and HelmRelease actions are recorded as points. Anything
  else is answered `200` with the reason it was ignored, which Flux counts as delivered. See the
  README's "Flux" section. ([#47](https://github.com/horopter-dev/horopter/pull/47))

## [0.3.0](https://github.com/horopter-dev/horopter/compare/v0.2.0...v0.3.0) (2026-10-05)


### ⚠ BREAKING CHANGES

* **ingress:** an event's `source` now comes from the credential that posted it, and a request body carrying `source` is refused with `400`. Producers must stop sending it. ([#37](https://github.com/horopter-dev/horopter/pull/37))
* **egress:** `GET /v1/changes` and `GET /v1/events` answer an envelope, `{"changes": [...], "next": "..."}` and `{"events": [...], "next": "..."}`, instead of a bare array. Readers must take the rows from the named field. ([#39](https://github.com/horopter-dev/horopter/pull/39))

### Features

* **horo:** a command-line tool. `horo changes` and `horo show` explore recorded changes and events ([#39](https://github.com/horopter-dev/horopter/pull/39)). `horo run` wraps a command and records its start and outcome, and never blocks the command unless `--strict`. `horo event` records one event ([#40](https://github.com/horopter-dev/horopter/pull/40)). `horo refold` repairs one change ([#41](https://github.com/horopter-dev/horopter/pull/41)).
* **egress:** reads page. A cut result carries `next`, also sent as a `Link` header, and following it returns every row ([#39](https://github.com/horopter-dev/horopter/pull/39)).
* **ingress:** `POST /v1/admin/refold` re-folds one change from its event log while ingest keeps running. It needs a key with the `admin` capability ([#41](https://github.com/horopter-dev/horopter/pull/41)).
* **store:** a change no longer depends on the order its events arrive in. An out-of-order append re-folds its ref, so the live projection equals a rebuild's. `horopter_refold_total` counts re-folds, and a warning names a re-fold that moved a recorded outcome ([#34](https://github.com/horopter-dev/horopter/pull/34)).
* **logging:** both daemons write one log line per request, carrying its route, status, duration, credential, tenant and the event's or query's identifiers ([#38](https://github.com/horopter-dev/horopter/pull/38)).

### Upgrading

* **Migration `0009`** rebuilds an index on `event` under an exclusive lock, so appends wait while it runs ([#34](https://github.com/horopter-dev/horopter/pull/34)).
* **Re-folding is not retroactive.** A change that drifted before this version keeps its drift until `horopter-migrate --rebuild-tenant` or `horo refold` repairs it ([#34](https://github.com/horopter-dev/horopter/pull/34)).
