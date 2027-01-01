# Changelog

All notable changes. Research results are versioned like code: when a published number was wrong,
the correction is listed under **Errata** with the old and the new value, and the artifact that
backs the new one.

## Unreleased

### Live record

- **Health reports a failed anchor.** The anchor job's `continue-on-error` keeps a run green when
  it fails, so `scripts/record_health.py` now reads the job lists of the last week of successful
  Refresh runs on main (`--anchor-jobs`, fetched by `health.yml` with read-only API calls) and lists
  each day with a failed anchor job as a recorded incident, never as needing a person.
- **A hash chain across sealed entries.** When the seal stamps an entry it also stores
  `previous_sha256`, the SHA-256 of the sealed part of the entry before it (every field but its
  status and the ones resolution sets), which includes that entry's own link; every sealed entry
  from 2026-11-02 on must carry one. Changing, removing or inserting a sealed entry while keeping
  the later links, or removing a link, breaks the chain: `scripts/verify_record.py` fails, the
  Health workflow opens its issue, and LIVE shows a warning; while the chain holds, LIVE says how
  many calls carry a link. The chain has no key and does not cover the newest entry, so an edit
  that recomputes every later link, or touches only the newest entry, shows only against an earlier
  copy of the record. Additive: nothing else about sealing, recording or scoring changes, entries
  sealed before the chain carry no link (and are not covered, except the last of them), and loading the record never checks the chain, so a break
  cannot stop the pipeline. (ROADMAP 1.4.)
- **An independent timestamp for the record (best effort).** After each publish, the Refresh
  workflow's new `anchor` job attests `runtime-state/vol_track_record.json` as it then is on
  `live-data` with GitHub's `actions/attest`: Sigstore signs it keylessly with the workflow's
  identity and logs its SHA-256 in the public Rekor log, with a time neither this repository nor
  GitHub sets. `scripts/verify_anchors.py` (standard library) walks the branch's history of the file
  and gives, for each sealed entry, the first time Rekor logged a version holding it unchanged,
  whether that preceded the settlement that opens its window, and any anchored entry changed or
  removed since (exit status 1). The job runs after publish, never inside it, and cannot write the
  repository; it cannot delay or fail that run's deploy, seal or persist, and a failure leaves the
  run green and the version unanchored. Entries sealed before the job existed can be anchored only
  from its first run on. (ROADMAP 1.3, in progress: its acceptance waits on scheduled runs; the
  LIVE display and a second, OpenTimestamps anchor are not done.)

### Data

- **The contract quote reads a month of daily bars, not five days.** Since 2026-12-30 Yahoo's chart
  endpoint returns no bars for CME Group futures (CL=F and the `.NYM` contracts) when a request spans
  7 days or less, which yfinance reports as "possibly delisted", so every Refresh failed at the freeze
  from 2026-12-30 22:03 UTC and the site kept the snapshot frozen at 16:04 UTC that day. `backend/oil.py` now requests
  `QUOTE_HISTORY_PERIOD` ("1mo") for the quote and the contracts' own histories; only the latest bars
  are read, so nothing else changes. `tests/test_oil_contract.py` pins the window.
- **A second source for the CL=F prices, and a roll audit.** Copies of the committed EIA files
  (contracts 1 and 2, final through 2024-04-05, and Cushing spot) are now pinned in the snapshot's
  manifest (`python -m backend.market_data --add-eia`; the three existing files and their digests
  are unchanged). `data/vol_lab.json` gains `cl_source_agreement`
  (`market_data.cl_source_agreement`: the closes, rounded to the cent, against EIA's contract 1 to
  one tick and against spot loosely) and `roll_convention_audit` (`vol_lab.roll_convention_audit`:
  whether `CL=F` equals EIA's contract 1 on the session before and the session of each of the
  lab's roll days; it shows Yahoo rolling with EIA, not that the lab's calendar is right). Both are
  descriptive: no model reads EIA's prices, and every other number in the artifact is unchanged,
  bit for bit. The datasheet and RESULTS section 7 list the counts, and METH's sources show them.
  METHODOLOGY now states the rule for the 2020-04-20 negative settlement (the session is dropped, so
  the 04-21 return spans two sessions of the same contract, and it is kept), which the code
  already followed. (ROADMAP 1.7, first part: Stooq, which the item names, cannot be reached from
  the session, and the freeze-time check is the next step.)
- **A freeze-time check of the live CL=F closes, report only.** Each freeze compares the closes
  its forecast uses with the pinned snapshot (every session present, within one tick, so a Yahoo
  revision of history shows) and, after the pinned spot copy ends, with a fresh EIA Cushing spot
  download (a 0.40 absolute log gap, gross errors only), and puts the result in
  `vol_forecast.source_check`, outside `live`, so sealed entries are unchanged. It never stops the
  freeze (ROADMAP 1.7 asked to fail it; a revised past close would then fail every freeze until a
  person refreshed the snapshot, and each session lost meanwhile delays the 52-week promotion
  test): the validator notes a finding and Health lists it under "Source checks". A failure of the
  check itself is reported by the exception's class name only, so an EIA error cannot publish the
  API key. It can detect a grossly wrong close; it cannot keep one from being recorded and scored.
  `fetch_wti_daily` now remembers a failed EIA attempt for ten minutes, so a freeze waits on EIA
  once; Health clears the issue's body when it closes the issue itself, so only a person's close
  acknowledges incidents.
- **The shadow field log, first part (code only).** `backend/field_record.py` issues, for the
  published session, the live forecast of every model in the lab's field (never the timing
  control), but only when one fresh download reproduces the published har-iv/2 forecast and
  challenger; appends lines by the record's window rule (first issuance per session and model
  wins, one window per session, the file only grows); settles windows by the record's resolution
  rule (never marking expired a window whose closes have scrolled out of the payload); and
  validates from the file alone every rule it appends by (each line stores its append time, so the
  window can be rechecked). It is unsealed and descriptive: no other tracked file but the docs
  names it (a test checks), and no test of the pinned pair is run on it. On 2026-11-01 two runs
  against the live payload each logged all 13 models for 2026-10-30, in 16 and 8 seconds, and the
  merged log validated. (ROADMAP 1.8, first part, #94.)
- **The shadow field log, second part (the jobs).** The orphan `field-data` branch holds the log, a
  marker and a README. Three best-effort jobs in the Refresh workflow keep it: `field_build`
  (read-only, no secret) counts the open models with the standard library and, only if some are
  open, installs and issues their lines; `field` (the repository-wide contents-write token, its
  script pushing only `field-data`; nothing installed) appends after a successful publish,
  validates the merged file against the old one, commits on top of the tip and pushes without
  force, then fails if the log trails the payload by more than three sessions
  (`field_record.py --lag`); `field_anchor` tries to attest each pushed version in Rekor. Health
  reports a failed field job as a recorded incident, once per run. They never name the record, its
  branch, the seal or the site's branch, and within a run nothing the seal depends on waits on them;
  like the anchor job, while they run they hold the workflow's concurrency group, so the next
  queued refresh can wait up to their timeouts (`tests/test_workflow_guards.py`); `tests/test_field_workflow.py` runs the `field` job's own shell
  against a local copy of the branch with numpy unimportable. (ROADMAP 1.8, second part, #95.)

### Engineering

- **The refresh cadence no longer depends on GitHub's scheduler.** GitHub has delayed and dropped
  more scheduled runs every week: Refresh asks for six runs a day and got about four in September
  and October but one or two in December, with gaps of up to 28 hours, and each gap over 18 hours
  opened Health's issue until the next run landed. The new `cadence.yml` waits on the
  `refresh-cadence` environment's 240-minute wait timer after every Refresh run on main, then
  dispatches Refresh, the live price and its own next wait. It holds only `actions: write`, starts
  nothing while the last Refresh run is under 210 minutes old (so it cannot loop when the timer is
  missing), and leaves the schedules in place as a backup (`tests/test_workflow_guards.py`).
- **The jump palette loads on demand.** Its list of everything it can reach and its ranking moved
  from `src/app/commands.js` to `src/app/paletteCommands.js`, loaded with the palette (lazily,
  then preloaded when the page is idle), so the first screen's scripts are 12.8 kB smaller (3.0 kB
  gzipped; the entry script itself is 29.6 kB smaller, part of it moved into a preloaded chunk
  that still loads first). A palette whose chunk fails to load closes with a notice, and the next
  open retries; a browser check covers both. Room for ROADMAP 2.4's figures.

- **A pinned reproduce environment.** A `Dockerfile` (Python 3.12.14 and Node 24.21.0 images pinned
  by digest, each at least 14 days old; dependencies only from `requirements*.txt` and
  `package-lock.json`; the Reproduce workflow's numeric environment), a `Makefile` with one target
  per check (`lint`, `type`, `test`, `reproduce`, `check-frontend`, `figures`, `docs`) and
  `.devcontainer/` for Codespaces. `docker build -t wti-vol .` then `docker run --rm wti-vol make
  reproduce` rebuilds `data/vol_lab.json` and compares it with the committed file. The Reproduce
  workflow gains a job that does exactly that, Dependabot proposes digest updates with the same
  14-day cooldown, and `tests/test_container.py` keeps the three files and the workflow in step.
  The comparison's summary moved from inline workflow Python to `scripts/describe_rebuild.py`.
  (ROADMAP 1.6.)
- **Failures announce themselves.** `.github/workflows/health.yml` runs daily and after every
  Refresh and Reproduce run on main; `scripts/record_health.py` checks copies of the live record and
  of the deployed `data.json`, and the latest runs. While something needs a person (a due session
  that can still be recorded, an overdue result, a site more than 18 hours old, two failed
  refreshes in a row, a failed rebuild), one issue labelled `health` stays open and the workflow
  fails; recorded incidents (a lost session, a late seal, an expired entry) are listed for a week
  without failing it. The README has its badge. (ROADMAP 1.5.)
- **Dated audit exceptions.** A moderate advisory in dev tooling (GHSA-g3hv-75wg-m249, the
  `minimatch` under eslint) has its only fix in a release younger than the 14-day pinning rule
  allows. `.github/audit-exceptions.json` lists it until 2026-11-10, when the fix becomes eligible;
  `scripts/audit_exceptions.mjs` excuses only listed advisories in their named packages before their
  end date, in CI and in `npm run check`. The production audit stays strict. The Tests workflow's
  audit step no longer stops at the first failing `npm audit` under `bash -e`, so its scheduled-run
  warning and its error messages now run as written.

### Documentation and verification

- **Pre-registration.** `docs/PREREGISTRATION.md` states the pinned promotion test as a
  pre-registration, generated by cog from its constants and the lab's artifact, with the GitHub-side
  evidence that the rule predates the first entry, the earliest possible completion (2028-01-05:
  windows across a roll are never scored) and the statistic's independence assumption set against
  the backtest. RESULTS and METHODOLOGY now call that independence an assumption. (ROADMAP 1.2,
  except the DOI.)

### Research

- **Online false-discovery control and registered rows (ROADMAP 2.12).** `data/research_ledger.json` adds a second,
  online view of multiplicity: LORD++ and SAFFRON at a target false discovery rate of 5%, with the defaults of
  onlineFDR 2.21.3, over the rows in the order they entered the ledger. Each row gets the date it entered main, its
  place in that order, the p-value it is tested on (retracted rows, and rows whose test could not be computed, at
  p = 1), each procedure's level and decision, and SAFFRON's candidate flag. The summary holds the rejection lists,
  both wealth paths, the level the next row would face and, for the rows that entered before registration began, how
  the counts move when their order within each entry batch is drawn at random. Adding a row never changes an earlier
  online decision; a corrected p-value does, and is listed as an erratum. The batch view (Benjamini-Hochberg, Holm,
  t > 3) is unchanged, no existing row's status, p-value or batch field changed, and every other section still cites
  it. A new status, `registered`: a hypothesis declared with its test and the artifact field that will hold its
  p-value before that field exists, with no p-value or decision until it does. Its place in the online order is fixed
  at registration (its date, then its place in the registration table, so a later registration on the same day never
  moves it), a hash of its declared test is checked against the version that first reached main, and the status
  changes by itself on the first rebuild after the field holds the result; a test the artifact ran but could not
  compute is a result where the row reads the field as optional, and the row then takes the status of any row whose
  test could not be computed (inconclusive, or not supported when its stored estimate points the wrong way). A model
  of a generated family (one row per model) is registered with the label its rows show until the lab produces it;
  the rows one registry makes for it read one artifact entry and are withdrawn together, which retires the key in
  that registry; a model's distribution rows read only its distribution entry (the leaderboard only as context, for a
  model the lab compares), so they resolve whatever its lab rows do. From now on every new hypothesis is registered first. The online decisions assume independent null p-values, which these rows do not have, and for the rows that
  entered before registration began they are a retrospective reading of the ledger's code order within entry batches
  dated from the git history, an order fixed after their p-values were known. The old
  use of "registered" for "the form the ledger enters" becomes "entered" or "adopted" in the docs and row notes. The
  Python CI job now checks out the full history for the ledger's history tests.
- **The whole predictive distribution (ROADMAP 2.4, first part).** `data/vol_lab.json` adds a
  `distribution` block: seven models' predictive quantiles at τ = 0.05, …, 0.95, scored on the days
  the 80% band is scored on (2009-05-27 to 2026-10-12) by the CRPS over the 19 quantiles, the 10% and
  90% pinball losses (vol points) and the log-scale CRPS, with the PIT histogram's decile shares and
  their chance spread. The log models' quantiles are trailing quantiles of their own matured log
  errors (the band's window, without its adaptive step); GARCH-t and GJR-t simulate their fitted
  recursion (2^14 scrambled Sobol paths, seeded); EWMA assumes normal returns; and a quantile HAR-IV
  (Koenker-Bassett, solved exactly as a linear program, refit quarterly, rearranged) is a robustness
  competitor kept out of the benchmark field, every confidence set, the SPA test, the selection, the
  choice of challenger and the live pair. Each model is compared with the model of record by a
  batch-means test on 12 consecutive periods, because the daily score differences stay correlated
  far beyond what the 9-lag Diebold-Mariano variance covers; that test and the others are published
  as context. Calibration is Berkowitz's LR3 on each sampling grid's non-overlapping weeks,
  Bonferroni over the five grids, against χ²(3) for the parametric PITs, a seeded simulated null
  (10,000 draws) for the trailing-rank ones and a doubly censored form for the quantile HAR. The
  quantile HAR's QLIKE rerun of the field and a Model Confidence Set on CRPS are context. Results: no
  CRPS difference is significant at 5% (GARCH-t's is inconclusive); on the 90% pinball loss the model
  of record scores significantly lower than GARCH-t and EWMA, and neither survives Benjamini-Hochberg;
  Berkowitz rejects OVX-only, GARCH-t, GJR-t and EWMA (each surviving Benjamini-Hochberg) and the
  quantile HAR (not surviving); it is inconclusive for the model of record and does not reject the
  challenger. The ledger gains 25 rows in two families ("predictive distribution", "distribution
  calibration"), none pre-specified, and a `BonferroniOverRuns` p-source; the challenger's three
  score rows are selected after the search and outside the family (now six such rows). The family
  grows from 107 to 129 rows and the ledger from 110 to 135. No existing row's status, p-value, BH or
  Holm survival or t > 3 flag changes; 32 q-values rise (by at most 0.0028), 57 fall and 18 stay
  equal, and none crosses 0.10 (`vol_spa_beats_record` stays at q = 0.084). Every other value in the
  artifact is unchanged: rebuilt in the pinned container, it equals the previous artifact once the new
  block is removed. Choices made after the scores were seen, each disclosed in the row notes and
  the methodology: the vol-point scale, equal weights, the batch-means rule and its 12 periods,
  registering all three scores, the GARCH simulation and its PIT form, the quantile HAR's design and
  solver, its censored test, and the reference distributions. The rebuild now takes about seven
  minutes (about four before). New statistics in `backend/forecast_eval.py`, each with a known-answer
  test, and RESULTS section 2.9.

- **When the differences arise: conditional predictive ability and stability over time (ROADMAP 2.3,
  first part).** `data/vol_lab.json` adds, for every model against the model of record, a
  Giacomini-White (2006) test of whether the daily QLIKE difference moves with what is known at the
  decision (its value five sessions earlier, ln OVX of the session before and the OVX/RV5 gap;
  truncated kernel at 4 lags) and a Giacomini-Rossi (2010) fluctuation test: a rolling DM t, each
  window on its own long-run variance, for windows of 0.1 to 0.5 of the sample, against a null
  simulated with a fixed seed at this sample's length (5% band ±3.24 at μ = 0.2; Giacomini and
  Rossi's coarser table gives 3.179), with a p-value adjusted for the choice among the five window
  lengths. It also adds weekly cumulative QLIKE differences against the challenger, the OVX-only
  regression, raw OVX and persistence. The ledger gains 26 rows in two families ("conditional
  predictive ability", "stability over time"), not pre-specified; it registers the Giacomini-White
  test's conditional part, because the form with a constant mostly repeats the full-sample DM test
  and is published as context. The challenger's two rows are left out of the family (it was picked
  on this sample). Results: the conditional part is significant at 5% against persistence (it
  survives the ledger's adjustments), EWMA, HAR-RV, HAR-RV with downside semivolatility and LightGBM
  (none survives, and with 40 Bartlett lags each is no longer significant); not against raw OVX, the
  OVX-only regression, the combination, HAR-range, GARCH or GJR-GARCH. The fluctuation test rejects against every model the full-sample DM test already separates
  from the model of record except the challenger (inconclusive after the window-length adjustment,
  and outside the family), and against HAR-range (significant at 5%, not after the ledger's
  adjustment); against the OVX-only regression it is inconclusive after the window-length
  adjustment. The family grows from 83 to 107 rows. No existing row changes status or survival, and
  no q-value crosses 0.05 or 0.10: the twelve q-values below 0.001 rise slightly (all stay below
  0.001), the eighteen at 1 stay there, and the other 53 fall, because the new rows include strongly
  significant near-duplicates of existing DM rejections (the SPA row's from 0.0996 to 0.084; RESULTS
  section 6 says so). Both theories assume forecasts
  re-estimated on rolling windows of bounded size, which is also what lets them compare nested
  models; the lab's windows expand, so the p-values are approximate. The reproduce check
  (`compare_reports`) lets a fluctuation p-value, which counts simulated draws, differ by up to 10
  draws on another CPU; its flags stay exact. Rebuilt in the pinned container;
  every other value in the artifact is unchanged. RESULTS section 2.8 states each result at the
  strength its test supports.

- **Coverage and loss by regime (ROADMAP 2.2, first part).** `data/vol_lab.json` labels every
  out-of-sample day at the decision, from what was known then (OVX thirds and RV5 thirds against
  earlier sessions only, OVX/RV5 against its trailing median, and whether the target window holds a
  contract roll), and adds the band's coverage, misses, interval score (vol points and log) and a
  HAC Wald test of equal miss rates across regimes for the model of record and the challenger, with
  robustness (20 and 40 lags, every regime against the target, each sampling grid); every model's
  QLIKE by regime, descriptive; the regime labels' cut points; and the OVX/RV5 log gap in the
  weekly series. The research ledger gains a "forecast interval" family of eight rows (the two
  banded models across the four splits), not pre-specified: the labels and the test's form were
  fixed after prototype runs. None is significant at 5%; the model of record across OVX thirds is
  inconclusive at 10 lags and not significant at 20 or 40. The family grows from 75 to 83 rows, so
  most q-values rise slightly (the SPA row's among them); no supported row changes whether it
  survives the adjustments. The generated docs print p- and q-values as the site does, so a value
  near a threshold keeps the digits that keep it off the threshold. A dependence found here is
  reported, never used to change the band. Rebuilt in the pinned container; every other value in
  the artifact is unchanged.

- **The proxy's QLIKE noise floor (ROADMAP 2.1, first part).** `data/vol_lab.json` gains
  `qlike_floor`: the expected QLIKE of a forecast equal to the true variance, against the
  five-return proxy (exact with normal returns of constant variance, −ψ(5/2) − ln(2/5), a lower
  bound when the variance does not react to the week's own shocks; exact and simulated with
  Student-t returns, on the direction noise floor's own simulations; with the kurtosis of the lab's
  GARCH(1,1)-t fit, a definition chosen after two others were found unusable; and with that model's
  variance moving within the week), and the expected loss of the same forecast against the range
  proxy on simulated bars through the same returns (not a lower bound: those bars' proxy runs above
  the true variance). RESULTS section 2.1 states each value with its assumption; daily closes do
  not identify which applies, so nothing estimates a model's distance from its floor and no loss or
  test subtracts it. It adds no research-ledger row: it is a property of the proxy, not a test, and
  a row would either read as "inconclusive" or join the Benjamini-Hochberg family and move most of
  its q-values, the SPA row's among them. Rebuilt in the pinned container; every other value in the
  artifact is unchanged.

### Dashboard

- **The registered status and the online view in LEDG (ROADMAP 2.12, second part).** A `registered` row (declared
  before its result exists) gets its own status chip, sorts last, has its own outlined group in the status strip, reads
  "pending" (or "withdrawn") in its BH and t > 3 cells, and is not counted among the hypotheses tested. Every row with
  a registration shows its registration date beside its status, since Recorded is the artifact's date (for lab rows,
  the snapshot's), which can precede the registration. The table's caption says "Hypotheses". The online view stays off screen: the CSV gains each row's entry date, online position,
  and LORD++ and SAFFRON levels and decisions (yes, no, pending, excluded or n/a), and the method notes (closed by
  default) gain a sentence built from the ledger's online summary, with the procedures' counts, which rows are tested
  at p = 1 (retracted rows, rows whose test could not be computed and any withdrawn registration), the independence
  they assume, the legacy rows' order sensitivity and that no status reads them, and a note on the registered status
  (a withdrawn registration keeps its place in the online order and is tested there at p = 1). METH
  cites LORD++ and SAFFRON; the data-vintage row reads the ledger's latest entry. A research.json without the online
  view renders as before. The status strip reserves its height from its own label layout in each width band and is
  never drawn shorter, so a registered group's label line, or a narrower strip, no longer shifts the table below it.
- **Coverage and loss by regime in CALB and MODL (ROADMAP 2.2, second part).** CALB states the
  model of record's coverage by regime from the lab's labels: the range of each split whose test of
  equal coverage is significant or inconclusive, worded at that test's strength with the ledger's q
  (for a significant split, whether it survives the ledger's Benjamini-Hochberg adjustment) and the
  first robustness check that lands in another band, and the splits where none is detected grouped
  with their p-values. A row of facts per split gives each regime's coverage and days, and the table
  view adds the per-regime counts, misses, interval scores, each regime's own HAC p and the per-grid
  binomial range, and the tests with their robustness and q. The notes say what each regime's p
  tests and count the per-grid binomials shown (50 per model), so values below 0.05 among them are
  expected by chance; none carries a verdict. The old OVX split, which cut
  the whole sample by thirds known only afterwards, is removed. MODL gains a view control (All,
  OVX, OVX/RV5, RV5, Roll; the URL's `modl` key and the palette) that shows each model's QLIKE
  within the regimes of one split, each column with its days. A footnote says it is descriptive
  and that the challenger's lower loss than the record in all 10 regimes across the four splits
  repeats the full-sample comparison that picked it. The title never changes with the view.
- **When the differences arise, in STAB (ROADMAP 2.3, second part).** The rolling 52-week QLIKE
  gap, which the client rebuilt from rounded series and which had no test behind it, is replaced by
  the artifact's rolling Diebold-Mariano t against the OVX-only regression, raw OVX and the
  challenger, on one scale, with the fluctuation test's simulated 5% band; each run outside the band
  is drawn as published, never decided by the client. Under the figure, one reading per comparison,
  worded by its flags: the drawn window's result and the first robustness form in another band, the
  verdict adjusted for the window lengths with the ledger's q, the largest window mean in the same
  direction (each window is scaled by its own variability, so the peak is not where the difference
  was largest), and the challenger's caveat. A control (the URL's `stab` key and the palette) swaps
  in the cumulative QLIKE differences, persistence on its own scale. The notes add the
  Giacomini-White result, counted from the payload; the table view adds both tests per model with
  the ledger's q, and the forms kept as context.
- **The whole predictive distribution, in CALB and MODL (ROADMAP 2.4, second part).** CALB adds a
  PIT histogram after the Mincer-Zarnowitz forest: one row per model (the record, the challenger,
  the others as published, the quantile HAR last and tagged "not in the benchmark"), ten decile
  bars from zero on one scale, each bin's chance range under a correct forecast drawn from the
  artifact's simulated mean and band for that model's PIT construction, and a dashed line at 10%.
  Above it, one computed summary of Berkowitz's test: "rejects" below 0.05, "inconclusive" from
  0.05 to 0.10, "does not reject" otherwise, with the ledger's q for a rejection that does not
  survive its adjustment; the quantile HAR's clause names the one grid of five its rejection rests
  on, its censored form and the randomized-tail p. Below it, a note on the chance ranges, read per
  construction. The table view adds the PIT shares with a chance row per construction and
  Berkowitz grid by grid with its reference, the Bonferroni p, the context the artifact adds
  (Monte Carlo standard error, the χ²(3) p, the randomized-tail p) and the ledger's q; the notes say
  how each distribution is built, why the test runs per grid, why some models need a simulated
  null (and what it rejects), and that these quantiles are not the band. CALB's title, facts and
  caption are unchanged. MODL's view control gains "CRPS" (`?modl=dist`, after the regime views,
  and the palette): the seven models' CRPS and 10%/90% pinball losses in vol points, each with the
  batch-means t and p against the record and the periods it scored lower in, and Berkowitz's p; no
  QLIKE number (these scores use the band's 4,370 days) and no membership matrix. Under the table,
  each score read at its test's strength with the ledger's q, the 2020 and largest-days shares
  only where the record scores lower, the challenger's pinball edge as picked on this sample and
  outside the family, a footnote on what the scores are, and the quantile HAR's QLIKE rerun with
  every setting in or out. The title, default view and ranking stay QLIKE. The figure reserves its
  exact height (rows × 46 + 22 px); MODL's view and CALB's tables, which are text, reserve the
  height measured at 1,440, 768 and 390 px (a lazy placeholder can now hold a third height, from
  641 to 899 px); the readings and both tables load with one lazy chunk. A view control that cannot
  fit its row now wraps instead of running off the panel's left edge, and under forced colours a
  label's tinted part (MZ's row tag, the PIT figure's tag) takes the system text colour with the
  rest of its label. Tests: the verdict bands at
  0.049, 0.05, 0.099 and 0.10 with q at 0.04, 0.05 and 0.06, each reading's direction and verdict
  wording, the order and the tag, the chance note and the rerun footnote from the artifact, every
  cell of both views' tables in its column, the figure's geometry, and in a browser `?modl=dist` and
  `?table=calb` at 1440, 390 and 320 px (no sideways scroll, axe clean, the figure's reserved height
  equal to the drawn one and the text views' close to it, the 10% line apart from the bars and the
  chance ranges on screen and under forced colours, each p printed once).
- **The OVX/RV5 gap on FCST (ROADMAP 2.2, third part).** The FCST table (from 1000 px) gains the
  week's OVX/RV5 log gap at the decision, the quantity the regime split cuts at its trailing median;
  the CSV adds that median, and the chart's keyboard reading of a week names both. A test checks
  that the gap equals ln(OVX/RV5) of the same row within the printed values' rounding.

- **The proxy's noise floor on the QLIKE tile and in MODL (ROADMAP 2.1, second part).** The QLIKE
  tile's footnote adds "proxy's noise floor ≥ 0.213" (the closed form, read from the artifact); its
  glyph, value, comparisons and the other tiles are unchanged (a mark on the glyph would turn the
  lower bound into a point the model's dot is read against). MODL adds one note with each
  five-return value and the returns it assumes (the Student-t(5) one as its simulation's mean and
  range; the exact value is in RESULTS) and the two range-proxy values with theirs, and says that
  daily closes cannot say which applies, so the page does not say how far any model is from its
  floor; that the range values are not lower bounds; and that nothing on the page subtracts it.
  Tests check that every number comes from the artifact and moves with it, that no loss minus a
  floor or ratio of the two appears, that the rows, CSV and tests are byte-identical with and
  without the block, and that no floor value is typed in `src/`. (#98)

## 2.2.0 — 2026-10-30

A minor release: one research result changed. Hansen's SPA test was not studentized (arch 8.0.0
ignores the flag); studentized as Hansen defines it, the search-adjusted test rejects "no
alternative beats the model of record" (p = 0.011, 0.072 before), though not after the ledger's
Benjamini-Hochberg adjustment (see Errata). The model of record, the pinned 52-week promotion test
and the sealed live record are unchanged; the first two live calls have resolved, both inside their
band (their windows overlap: one independent week). Each new call stores its fit; the dashboard
fixes the confirmed findings of an eight-lens audit and two independent verification rounds; the
README is a two-minute landing page with a reviewer guide; versions are tagged, and from this one on
each tag gets a GitHub Release with artifact digests.

### Research

- **Hansen's SPA test is now studentized, as Hansen (2005) defines it.** `arch.bootstrap.SPA` 8.0.0
  ignores its `studentize` flag: it maximizes raw mean loss differences, so the noisiest model's
  bootstrap swings set the maximum. `forecast_eval.spa_test` divides each model's mean loss
  difference by its long-run standard deviation (arch's own stationary-bootstrap kernel), on the
  same bootstrap draws, and is checked against arch where arch is right (the variance kernel, and
  the non-studentized p-values to the last digit), against a second, vectorized implementation of the
  studentized p-values on the same draws, on a designed case and on one known answer (T = 0 gives
  p = 1). The artifact keeps the
  old figures as `non_studentized`, and adds the test at blocks of 10 and 40 days and over 2008–2016
  and 2017 onward (`spa_robustness_qlike`). The promotion test, the model of record and the live
  record are unchanged.
- **Wording.** A p-value from 0.05 to 0.10 now reads "inconclusive" everywhere it is generated, as
  the project's rules say, not "significant at 10%". A tie is worded as a tie: the findings no
  longer say most of the skill is the options market's, and they add that HAR-range, from daily
  price ranges without OVX, is statistically tied with the model of record too, so these data do
  not show that OVX is needed to reach its loss. Every sentence that states the SPA rejection
  carries the ledger's Benjamini-Hochberg result. The README's "What it does not claim", the model
  card's caveats (with the 99% VaR's breach counts: the VaR may understate the 1% tail, although
  Kupiec's test does not reject) and the limitation on risk use are now
  generated from the artifacts, like the rest of the results.

### Errata (published numbers that were wrong)

| Claim as published | Correction | Evidence |
|---|---|---|
| Hansen SPA, null that no model beats the model of record: p = 0.072 (artifact `p_lower` 0.045, `p_upper` 0.7048), "significant at 10% but not at 5%", so the challenger's edge was "inconclusive" after the search | That was the non-studentized test (White's Reality Check with Hansen's recentring); arch 8.0.0 returns it whatever its `studentize` flag says. The studentized test on the same draws gives p = 0.011 (lower 0.0104, upper 0.012), significant at 5%, with HAR-IV-range the model with the largest studentized gain (t 2.91). The p-value for the same null is 0.005 to 0.027 across block lengths and sub-periods, though over 2008–2016 the largest gain is the Combination's. It does not survive the ledger's Benjamini-Hochberg adjustment (q = 0.090), and the challenger still replaces the model of record only through the pinned 52-week live test | `data/vol_lab.json` `leaderboard.spa_qlike_vs_har_iv` (`p_consistent`, `non_studentized`, `t_stats`) and `leaderboard.spa_robustness_qlike`; `data/research_ledger.json` row `vol_spa_beats_record` |

### Live record

- **Each new call stores its fit.** New record entries also store the coefficients and the smearing
  factor that produced the forecast (additive, optional fields; the entries already sealed are
  untouched, and recording, sealing, resolution and scoring never read them). A sealed call can now
  be recomputed from its own entry: median = 100·exp(b0 + Σ bk·ln xk), forecast = median·√smearing.

### Dashboard

- **What moved the call.** When the newest call and the one before it both stored their fit, the
  hero splits the change between them into each input's move (at the previous call's coefficients),
  the refit and the smearing factor, in vol points that add up to the change. It is shown only when
  both calls reproduce from their own recorded fits.
- **The hand arithmetic shows again.** "How X is computed" was hidden whenever the one-decimal
  median times √smearing missed the one-decimal forecast by more than rounding (47.5 × √1.4128 =
  56.46 against the recorded 56.4), although the fit reproduces the call. It now prints the
  coefficients at the six decimals the payload stores and chains from a two-decimal median (47.45 ×
  √1.4128 = 56.40).
- **No layout shift on a stale snapshot.** The stale-data notice sat above the page, so it pushed
  everything down when the data arrived (layout shift 0.04 to 0.09); it now renders inside the page
  with the dashboard (0.004).
- **Typography.** Tabular figures apply only to values, tables and chart text: on body text Inter's
  tabular forms also widened hyphens and thousands separators ("HAR - IV", "4 , 634").
- **Tablets and phones.** RISK's method names stack up to 1139px, so its backtest table fits from
  900px; MODL hides only its descriptive Inputs and Family columns below 1000px; numeric ranges,
  tile values and a parenthesis after a section chip no longer break across lines; ledger cards on a
  phone set their statistics two to a line (about 1,800px shorter); LIVE shows each call's seal
  margin under its status on a phone; chart time labels and the largest-miss note are left out
  where the plot's edge would cut them; deep-link placeholders match the mounted charts at 390 px
  and on desktop (at 320 and about 600 px some still differ by 14 to 62 px; HANDOFF lists them).
- **Accessibility.** Every sideways-scrolling region is a keyboard stop, including METH's
  reproduce commands; pressed range and table toggles carry a mark, not only a shade; inputs have a
  3:1 border; MODL and RISK announce their sort; in forced-colors mode SVG text, halos, the noise
  zone and the focused table row use the system colours; printed SVG figures scale to their column
  and code blocks wrap.

- **Numbers as recorded.** A value the record stores at two decimals is never rounded again to one
  (the hero and CONE showed 48.6% for a stored 48.65 whose one-decimal value is 48.7%); the model
  card's mean is the hero's own arithmetic (it printed 47.5% × √1.413 ≈ 56.5% against a 56.4%
  call); its 72.6% is labelled as vol-direction accuracy beside its noise floor, not "price
  direction"; LIVE's call-to-call input moves print at the two decimals the record stores.
- **Titles name their samples.** CALB's title and coverage heading name the years and the 4,370
  days with a band; STDY's title is one framing claim (two descriptive studies, with their
  samples) and no longer says supply removal "beat" placebo dates on the peak alone; without
  research.json its supply-shock title carries the ordinary-date baseline; the carry column shows
  its unit.
- **The live record, whatever its state.** The footnote explains every never-scored status the
  record holds (a contract roll, a late seal, an expired window), from its counts; the counts
  print once; a promotion test behind the independent-week count says the later weeks wait for a
  pending call; a result due before the snapshot's date reads "overdue since" in the chart, the
  row, the footnote, the title, the evidence list and the tile.
- **Charts.** FCST no longer offers "Reset view" before it is touched; a poll that returns the same
  snapshot keeps a reader's pan; dashed legend keys are drawn as dashes; RISK has keys for its
  breach colours and keeps its rounding note in the method notes; the STAB caption sits under its
  figure and its row titles keep their year count; README Figure 1 spans every plotted value.
- **Wrapped lines.** No meta line, source footer or tile footnote starts or ends a wrapped line
  with a separator dot, and text that wraps inside an item starts at the line's edge.
- **Print.** Printing keeps every leaderboard column (the tablet column hides apply to screens); the
  Print button prints every chart at any time, and a plain Ctrl+P does once the background queue has
  drawn the canvas charts (about 4 s after load).
- **Links.** The full results and the reviewer guide are linked from METH and the footer.

### Engineering

- **Releases.** Every version is a `vX.Y.Z` tag (2.0.0 and 2.1.0 tagged on their merge commits).
  `scripts/bump_version.py` moves the version in every file together and dates the changelog; from
  2.2.0 on, `.github/workflows/release.yml` publishes the tag's GitHub Release with its changelog
  section and `SHA256SUMS` of every committed file under `data/` (2.0.0 and 2.1.0 predate it and
  have no Release); `tests/test_release_metadata.py` fails when one file's version is edited alone.
  `data/**` checks out byte for byte on every platform, so the digests verify on a fresh Windows
  checkout too (an older one refreshes with `git rm -r -q --cached data && git reset -q --hard`).
- **Browser checks in CI.** A new "Interface" job renders the built site against the fixtures at
  1440 and 390px, fresh and stale, and requires no console error, no sideways page scroll, every
  scroll region keyboard-reachable, no serious axe violation, layout shift under 0.02, the skip link
  and jump palette by keyboard, and the first screen's scripts within budget; it also checks that
  an untouched chart offers no "Reset view", the lazy-mount order and print, that an identical poll
  keeps a pan, the table announcements, and the separator lists (no clipped text, no dangling dot).
- **A lighter first load.** research.json is preloaded with data.json, and late research and polls
  render as transitions: largest contentful paint on a throttled phone (390px, 4x CPU) went from
  3.8-4.4 s to 2.6-2.8 s. Canvas charts mount near the viewport, or last in the background, which
  cut background long tasks there from 3.2-3.6 s to about 0.5 s; an identical poll is not rendered
  again; the number formatters are cached; a `?table=` link no longer announces on load.
- **Code health.** One breach rule (`src/lib/var.js`), one character-width constant, and no dead CSS
  or JS.
- `scripts/capture_figures.mjs` regenerates the README screenshot from a build and a snapshot.
- eslint ignores the in-repository `.venv` the cloud session's hook creates.

### Documentation and verification

- **A README a reviewer can read in two minutes.** The README (740 lines) becomes a 150-line landing
  page: the answer in four computed findings, each at the strength its test supports, the results
  at a glance, how to check each claim, how the system works and what it does not claim. The full
  write-up moves intact, every generated block included, to `docs/RESULTS.md`, which joins the
  `cog --check` gate.
- **`docs/REVIEWER_GUIDE.md`.** Five checks in about ten minutes, each with its command and what a
  passing run prints.
- **`scripts/verify_record.py`.** Checks the sealed live record from the record file alone: each
  entry's scoring window, the margin between its seal and the settlement that opens the window,
  the roll rule, the realized volatility recomputed from its stored closes, its QLIKE, and the
  forecast recomputed from its stored fit. Standard library only.
- **A link check.** A test resolves every relative link and heading anchor in the README and the docs.

## 2.1.0 — 2026-10-27

A release of the dashboard. No research result changed: the models, the benchmark lab, the ledger
and every committed artifact are as in 2.0.0, and the live record is recorded, sealed and scored as
before.

### Dashboard

- **The answer first.** The page opens on the research question and a one-line answer computed from
  the benchmark lab's Diebold-Mariano tests, with the statistics and the sample behind it. Below the
  tiles, an index lists the computed headlines of FCST, MODL, STAB, CALB, RISK, VRP and LIVE, each
  linked to its section; a test keeps every row equal to its section's heading.
- **This week's call, as recorded.** The hero shows the call the live record holds: its target
  window, when it was recorded and sealed, the change since the previous call, the last calls, the
  80% band with the region outside it, how many past weeks landed inside, below and above the band,
  and the typical miss. A recomputation is labelled not scored, the probability that volatility
  rises is one sentence labelled not calibrated, and the arithmetic is shown only when it reproduces
  the number.
- **Tiles** each pin one sample, with the weekly production figure beside it; a footnote names the
  exceptions (coverage on the days with a band, VaR on weekly grid 0).
- **Sections.** Thirteen, in four groups: evidence, market context, integrity and reference. FCST
  draws the validated band and marks the weeks realized volatility fell outside it, and its table
  gives each week's miss, log error and QLIKE. STAB compares each year with the OVX-only regression.
  MODL shows Model Confidence Set membership with its robustness to the test's settings and the
  sampling grids. CALB, CONE, RISK and VRP have dated marks, reconciled samples, and captions that
  match their tables. LIVE draws the recent recorded calls with their bands and a 52-cell strip for
  the promotion test, counts calls and independent weeks separately, and links the record's commit
  history. LEDG is searchable and linkable. METH holds a model card, the data vintage, and how to
  cite, correct and reuse the work.
- **Reading tools.** Method notes in closed disclosures, which open for print, find-in-page and
  links; glossary notes for QLIKE, MCS, SPA, DM, MZ, Kupiec, Christoffersen, DQ, conformal intervals
  and more; source lines that link the payload files, and reproduce commands that link their
  modules, with copy buttons; a copy-link button on each section; table views of the charts;
  client-side CSV export (RFC 4180); view state in the URL, of which only reserved keys are read;
  section codes grouped in the top bar, tracking the current section; a jump palette (`/` or
  Ctrl/Cmd+K) and keyboard shortcuts (`?`), whose single-key shortcuts can be switched off; a print
  stylesheet.
- **Accessibility and loading.** Chart marks meet 3:1 contrast, the page supports forced colors, the
  canvas charts can be read point by point from the keyboard, and labels with notation (VaR, p) are
  no longer set in capitals. Lazy charts and the footer no longer shift the layout (cumulative
  layout shift was 0.20 to 0.26); `data.json` and the fonts are preloaded.
- **Errors.** A missing `research.json` shows a notice with Retry, and the sections that need it say
  so; an invalid `data.json` gets a specific error.

### Fixed

- The forecast and VaR charts format their time-axis labels in en-US, like the rest of the page.
  They used the visitor's `navigator.language`, which threw on a POSIX locale tag (`en-US@posix`)
  and left both charts blank. The price chart, which formats its own labels, carries the same
  locale.
- **The newest recorded call.** The hero matched calls on the snapshot's as-of date, so the Oct 26
  refresh, which got data only through Oct 23, showed the Oct 23 call as this week's call while the
  record already held one from the Oct 26 close. When the newest recorded call of the same model
  version is from a later close than the snapshot, the hero, the forecast chart's live point, CONE
  and METH now show that call, with a note that the snapshot is older; a call of another model
  version is never substituted.
- **One count per quantity.** RISK's 95% breach count was 46 in the caption (Kupiec) and 45 in the
  chart summary (rounded series). The caption gives the Kupiec counts and, when rounding makes them
  differ, the drawn counts and why. SPA and Mincer-Zarnowitz p-values, ledger t-statistics, counts,
  %/month spreads and supply-study p-values each keep one precision across sections. The RISK title
  names the VaR method (filtered historical simulation), and the model card names the sample of its
  direction accuracy.
- **Review findings.** A review of the live page through three lenses (layout at seven widths,
  interaction and accessibility, data states) confirmed 41 findings, each reproduced by an
  independent check; all are fixed. Among them: tablet tables show their result columns first; chart
  badges and markers no longer cover labels or lines; cold deep links to model rows scroll to the
  row; glossary popups no longer widen the phone layout; printing early shows the charts; the hero
  says when a call will never be scored, for example because its window spans a roll; LIVE hides
  QLIKE values it calls too few to compare; promotion wording follows the verdict; days to expiry
  age with the snapshot.

### Pipeline and docs

- The live record summary's `recent` rows repeat more of what each entry already stores (recording
  and seal times, base session, the probability that volatility rises, the recorded inputs) and say
  whether the window spans a roll (`spans_roll`, the test resolution already applies), so the page
  can show each seal against the settlement that opens its window. The data contract and
  `validate_frozen_payload.py` cover the new optional fields.
- zod 4.6.7 (GHSA-mrhx-c7xc-m3w5; a dev-only transitive dependency).
- The README's dashboard screenshot and the link-preview image are regenerated from the new page,
  and the README and `docs/ARCHITECTURE.md` describe it.

## 2.0.0 — 2026-10-20

### Research

- **Benchmark field and loss-based evaluation** (`backend/vol_lab.py`, `data/vol_lab.json`): 14
  models on the production walk-forward, every out-of-sample day plus each 5-session sampling grid;
  QLIKE, MSE and realized utility on variance-consistent forecasts; Model Confidence Set, Hansen SPA,
  Diebold-Mariano, Mincer-Zarnowitz; weekly VaR backtests; delayed-feedback adaptive conformal
  intervals; a range-based second proxy; the direction noise floor; coefficient paths.
- **Reproducibility.** A hash-pinned snapshot of the Yahoo and FRED data (`data/market/`), a test
  that rebuilds `data/vol_lab.json` from it, and a CI workflow (Reproduce) that runs that test under
  a pinned numeric environment on changes to the lab's inputs and every week. A rebuild matches when
  every model set, flag, label and count is identical and every number is within 1e-4 relative or
  within one unit of the last decimal it is published with (`vol_lab.compare_reports`). The
  GARCH-family refits converge to a 1e-9 tolerance, so across BLAS thread counts and CPU kernels
  every figure stays within that bound; a rounded figure can still move by one unit in its last
  decimal (a rebuild on the default, unpinned AVX-512 BLAS and NumPy kernels gives one yearly GJR-GARCH QLIKE as 0.5471 against 0.5472). The unit
  suite rebuilds the carry and supply-shock studies from committed EIA files, the research ledger,
  and a subset of the leak anatomy's runs. The production validation
  (`data/vol_forecast_validation.json`) and the direction post-mortem (`data/wf_*.json`) are records
  of runs on downloaded data and are not regenerated in CI.
- **Model of record v2** (`har-iv/2`): OVX lagged one session (entry-time clean); losses, risk and
  the published forecast use the variance-consistent mean (Duan smearing); the median decides the
  direction call; a model-implied probability of rising vol; an adaptive conformal 80% interval; an
  implied-vol-only comparator and a same-day-OVX robustness row inside the production validation.
- **Challenger** (`har_iv_range`, chosen by rule: the lowest-QLIKE feasible model in the Model
  Confidence Set other than the model of record) forecast live alongside the model of record, with a
  promotion test fixed before any live result exists.
- **Live forward record** (`backend/vol_record.py`): one entry per session, sealed by the publish
  job immediately before it is committed and pushed to `live-data`, and scored on a window that
  opens at least an hour after the forecast was issued and recorded. An entry not sealed more than
  five minutes before the settlement that opens its window is `late_commit` and never scored.
- **Economic evaluation** judged on risk control (realized vol vs target, tails, drawdown) with
  bootstrap Sharpe-difference tests; the variance risk premium in variance units with a HAC CI, the
  vol-point comparison against a zero-premium null, and a non-normal test of whether
  short-volatility Sharpe ratios are positive.
- **Secondary studies**: a placebo null for the supply-shock event study, power and Sharpe-difference
  tests for carry, a leak-anatomy demonstration, and a research ledger of every hypothesis tested
  with Benjamini-Hochberg and Holm adjustments.

### Corrections made in review, before release

- **Range features at the settlement.** Session *t*'s high and low run to 17:00 ET, after the 14:30 ET
  decision, so the range-based features read part of the first target return. They now use the full
  bars of earlier sessions and, for session *t*, only the overnight and open-to-settlement returns
  (`har_range`, the challenger `har_iv_range`, LightGBM). The look-ahead test also widens day *t*'s
  post-settlement range.
- **Model Confidence Set on feasible models only.** The same-day-OVX variant uses information
  published after the decision. It is now a timing control: its losses and Diebold-Mariano tests are
  reported, and it is excluded from every confidence set (its MCS fields are null), the SPA test,
  the out-of-sample selection and the choice of challenger. The model of record is outside the
  full-sample 90% set.
- **Ledger.** The short vol-swap Sharpe row uses the Mertens (2002) / Opdyke (2007) non-normal test
  and is inconclusive; supply-shock rows need both the unmatched and the year-matched placebo (the
  larger p-value), so settle after supply removal and the OPEC-cut peak are no longer supported;
  "HAR-IV beats the mean-reversion rule on direction" is retracted (with nothing to forecast HAR
  already beats that rule); per-family counts.
- **Live record.** The seal and the `late_commit` status replace the claim that each forecast is
  committed before the data that will score it: the window was anchored on the build job's record
  time and nothing checked the commit.
- **Promotion.** The rule is now implemented as a single fixed-sample test
  (`vol_record.promotion_test`) whose status and statistics the record summary publishes. Its
  p-value is from Student's t with 51 degrees of freedom (the Harvey-Leybourne-Newbold reference for
  52 one-step differences), not the normal, whose 10% critical value (1.2816, against 1.2984) would
  reject with a size of about 10.3%. The summary also gives the earliest date a pending entry can
  be scored (`next_result_due`).
- **Carry.** The rank-correlation power uses the two-sided level of the test it describes.
- **Leak anatomy.** The block-shuffled `CL=F` runs permute the same returns and are not
  independent, and their base rate is not 50%: both are stated, with per-run tests against each
  run's own base rate; its Sharpe ratios are labelled gross (the retracted 2.47 is after costs). The
  ledger's rows on those runs no longer pool them: each claims that every run beats its own base
  rate, with the largest of the per-run p-values (an intersection-union test, valid however the runs
  depend on one another), and is marked not pre-specified because that test replaced the pooled one
  after the runs were seen.
- **Supply study.** Event pairs fewer than 25 sessions apart are listed as overlapping, a stated
  caveat.
- **Ledger statuses.** The status "rejected" is renamed "not supported" and defined as p ≥ 0.10 or
  an estimate pointing the other way: a failure to reject, not evidence against the hypothesis.
  Where the artifact records a test's power, the row says whether it was underpowered (the post-2007
  carry spread test is, at 67% against an 80% target). The model card's "timing was tested and
  rejected" now reads "not supported".
- **Post-selection test out of the multiplicity family.** The challenger's pairwise
  Diebold-Mariano test against the model of record (p = 0.002) was listed among the claims that
  survive Benjamini-Hochberg (q = 0.010) and clear t > 3, although the challenger was picked as the
  lowest-loss model of the field on the same sample. The row is now marked selected after a search
  and left out of the adjustments; the search-adjusted test of the same question, Hansen's SPA,
  gives p = 0.072, so after the search the challenger's edge is inconclusive.
- **Coefficient reading.** Realized volatility averages 0.865 times the previous session's OVX; the
  README attributed that to the variance risk premium plus OVX's basis. More than half of it, in
  logs, is the Jensen gap of a noisy five-session realized volatility, which a forecast unbiased in
  variance shows too (the model of record: 0.920), and in variance units the gap has no stable sign.
- **Risk use.** The abstract and the summary table credited the model of record with cutting the
  overlay's kurtosis and with a better VaR. Both are properties of scaling by volatility: sizing on
  trailing realized volatility gets most of the way (excess kurtosis 1.96 against 1.82), raw OVX
  passes the VaR tests as often, and only the overlay's Sharpe differences are tested.
- **Promotion pair pinned.** The promotion test took its pair from the newest record entry, so a
  plain-HAR fallback forecast or a re-chosen challenger would restart the sample and drop a finished
  verdict from the summary. The pair is now pinned in `vol_record` (`PROMOTION_MODEL_VERSION`,
  `PROMOTION_CHALLENGER`); entries of another pair are recorded and counted by reason but never
  enter the test, the model-of-record statistics cover the pinned version only, and a unit test
  fails if the live model version or the lab's challenger changes without a new declaration.
- **Comparators on variance-consistent forecasts.** In the production validation, the HAR-without-OVX
  and leverage variants were scored on median forecasts against a variance loss; they now use the
  smeared forecast, as the model of record does (QLIKE 0.524 → 0.432 and 0.44 → 0.375), and the
  yearly level R² is on the smeared forecast too.
- **One direction noise floor.** The lab and the production validation run the same simulation
  (`vol_forecast.noise_floor`, 10 draws); the production figure moves from 75.5% on 5 draws to
  75.2%.
- **Fallbacks are reported.** When the OHLC bars, an OVX source, the economic tests or the challenger
  fail, the forecast logs a warning and records the reason (`live.ovx_error`,
  `live.challenger_error`, `economic.unavailable_reason`), which the validator checks and the
  dashboard shows.
- **Names.** The OVX-only regression and raw OVX each have one name across the README, the
  dashboard and the ledger (they were "Implied-vol regression" and "Implied vol (raw OVX)"), and
  ledger rows name supply-shock groups by their display names, not their keys.
- **Dashboard.** Headlines are conditional on the data, labelled by sample and compared with the
  strongest simple baseline (the OVX-only regression, trailing-vol targeting); the direction
  probability is demoted and labelled model-implied and uncalibrated.
- **Documentation.** Every table, result statistic and data-dependent verdict in the README, and
  every table in the model card and the datasheet, is generated from the artifacts by
  `scripts/readme_blocks.py`, and CI fails if they disagree; descriptive facts about the design (the
  number of models, schedules, time limits) are written by hand. Reproducibility is described
  artifact by artifact; "weekday grids" are 5-session sampling grids (each grid's dates fall on
  every weekday). The lab's `HAR-RV + semivariance` is relabelled `HAR-RV + downside semivol`: it
  adds one five-session downside semivolatility term to HAR-RV.

### Pipeline and dashboard

- The retracted direction model no longer runs in production; the deploy is gated on the volatility
  forecast instead (the freeze went from about 115 s to about 15 s).
- `data.json` v3 and a separate `research.json` built only from committed artifacts
  ([docs/DATA_CONTRACT.md](docs/DATA_CONTRACT.md)).
- NewsAPI and the other optional providers are no longer called (the free NewsAPI plan is not
  licensed for production); the only secret the workflows use is the EIA key.
- The direction model's live record and e-mail alert are retired.
- The dashboard is rebuilt as a research terminal around the validated forecaster.

### Errata (published numbers that were wrong)

| Claim as published | Correction | Evidence |
|---|---|---|
| Vol forecaster: "about 73% next-week vol-direction accuracy vs a 52% base rate (z ≈ 12, HAC z ≈ 16)" was the headline evidence of skill | Not evidence of skill: with nothing to forecast (i.i.d. returns) the same pipeline, run as HAR without OVX, scores about 75%, because the five-session realized vol it compares against is itself noisy. Skill is now judged by losses, where the model beats persistence, GARCH, EWMA, HAR-RV and LightGBM but is statistically tied with implied volatility alone | `data/vol_lab.json` `noise_floor`, `leaderboard` |
| Vol forecaster QLIKE 0.422 | That scored the median forecast against a variance loss; the variance-consistent forecast (and lagged OVX) gives 0.376 on the production run ([full results, robustness](docs/RESULTS.md#27-robustness)) and the lab figures in the [benchmark field](docs/RESULTS.md#21-the-benchmark-field) | `data/vol_forecast_validation.json` `har_qlike`, `har_qlike_median_forecast` |
| "OVX at day t is known at t (no leak)" | OVX settles at 16:15 ET, about 1h45m after the CL settlement that opens the target window; the same-day print is measurably more informative, so version 2 uses the previous session's OVX | `vol_lab.json` model `har_iv_sameday`; `validation.robustness_same_day_ovx` |
| "Outscores the same model without OVX (z 2.5)" on direction | With lagged OVX the direction gain is not significant; the OVX gain is clear on QLIKE | `data/research_ledger.json` rows `vol_ovx_gain_*` |
| Variance risk premium "real" and "genuinely there": OVX above the following month's realized vol in 72.5% of periods (73.5% on the current sample), by 2.5 vol points on average | Read against the wrong null. With zero premium a 20-session realized vol, noisy and right-skewed, still falls below implied vol in about 69.5% of periods, and the vol-point gap averages about 1.5 points (Jensen's inequality); the observed share is not significantly above that (one-sided bootstrap p = 0.318). In variance units, the relevant measure, the premium is not significant either. A premium is not established; nothing shows it is zero | `data/vol_forecast_validation.json` `economic.variance_risk_premium.zero_premium_null`; `data/research_ledger.json` rows `vrp_exists` (retracted) and `vrp_exists_vs_zero_premium` |
| Supply shocks: "threat-only events peak +4.0%, settle +0.5%", read as the market reacting to headlines | A random ordinary date peaks higher under the same path statistic; threat-only events are indistinguishable from it. Announced or physical supply removal does peak more than the placebo | `data/supply_shock_study.json` |
| Carry: "faded to nothing measurable since 2007" | The post-2007 spread test is underpowered and the change in spread is not significant, while the rank correlation did fall; see [the carry section of the full results](docs/RESULTS.md#51-term-structure-carry) for the figures. Columns relabelled: the split is on the prior-months median carry, not backwardation vs contango | `data/carry_signal_test.json` |
| Earlier corrections (1.x): the direction model's Sharpe 2.44/2.47 (a look-ahead leak; purged −0.98), the roll-biased carry test, the supply-shock grouping | See the [post-mortem](docs/RESULTS.md#4-post-mortem-the-direction-model) and the 1.x history in git | `data/wf_*`, `data/leak_anatomy.json` |

## 1.x — 2026-06 to 2026-10

The direction-model post-mortem and retraction, the leak-free walk-forward engine, the first HAR-IV
forecaster, the carry and supply-shock studies, the contract calendar and the least-privilege deploy.
See the git history before this release.
