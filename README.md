# 🏥 quarantine

[![Documentation](https://img.shields.io/badge/docs-quarantine--py.aritro.cloud-004d40.svg)](https://quarantine-py.aritro.cloud/)
[![PyPI version](https://img.shields.io/pypi/v/quarantine-py.svg)](https://pypi.org/project/quarantine-py/)
[![Conda Version](https://img.shields.io/conda/vn/conda-forge/quarantine-py.svg)](https://anaconda.org/conda-forge/quarantine-py)
[![Python versions](https://img.shields.io/pypi/pyversions/quarantine-py.svg)](https://pypi.org/project/quarantine-py/)
[![CI](https://github.com/halcyon-past/quarantine/actions/workflows/ci.yml/badge.svg)](https://github.com/halcyon-past/quarantine/actions/workflows/ci.yml)

**When one bad item crashes your loop of 10,000 — don't crash. Set it aside, keep going, fix it later.**

![The whole workflow in 25 seconds: the run survives 4 bad rows, quarantine list shows them, quarantine retry recovers them](https://raw.githubusercontent.com/halcyon-past/quarantine/main/docs/assets/demo.gif)

```bash
pip install quarantine-py
```

```python
from quarantine import quarantine


@quarantine
def process(item): ...  # your normal code, unchanged


for item in items:
    process(item)
```

That's it. Bad items no longer kill your job. They get saved to a `.quarantine/` folder — with their full error and the exact input that caused it — and your loop keeps running.

At the end:

```
✓ 9,996 processed · ✗ 4 quarantined → .quarantine/  (run `quarantine retry` after fixing)
```

---

## The problem (explained like you're new to this)

Imagine you're processing 10,000 records — rows from a CSV, URLs to scrape, images to resize. You write a loop:

```python
for item in items:
    process(item)
```

You run it. It works... until **item #5,247**, which is malformed in some way you didn't expect. Your script crashes. You lost 5,246 items of finished work and 3 hours.

So you fix the bug for that one weird item and rerun from the start. Three hours later it crashes again — at item #7,913, for a *different* reason.

This cycle is one of the most common, most painful experiences in programming. `quarantine` ends it.

## "Can't I just use try/except?"

Yes — try/except is exactly what quarantine uses under the hood. But here's the try/except version once you make it actually safe:

```python
failed = []
for item in items:
    try:
        process(item)
    except Exception as e:
        failed.append(item)  # ❌ lost forever if the script dies later
        print(f"failed: {e}")  # ❌ traceback gone — good luck debugging tomorrow
        # ❌ how do I re-run JUST these failures after I fix the bug?
        # ❌ what if 500 fail in a row because the API is down — keep going?!
        # ❌ how do I save a weird object (DataFrame row? bytes?) to look at later?
```

Every ❌ is a real problem you'd have to solve yourself, in every script, forever. quarantine solves them once:

| | `try/except` by hand | `@quarantine` |
|---|---|---|
| Loop survives bad items | ✅ | ✅ |
| Failures survive a crash/restart | ❌ in RAM, gone | ✅ saved to disk instantly |
| Full traceback kept for later | ❌ usually just printed | ✅ stored with the item |
| The exact bad input saved | ❌ you'd have to serialize it | ✅ automatic |
| Re-run *only* the failures | ❌ build it yourself | ✅ `quarantine retry` |
| Debug with the real bad input | ❌ archaeology in logs | ✅ `quarantine debug 2` |
| Detects "everything is failing, stop" | ❌ | ✅ halts on failure streaks |
| Skips already-known-bad items on rerun | ❌ | ✅ |

**quarantine is not a replacement for try/except. It's the 200 lines of bookkeeping you'd have to write around it — done correctly, once.**

## The idea in one picture

Hospitals don't shut down when one patient has an infection. They **quarantine** the patient, treat everyone else, and come back with the right medicine.

```
items ──▶ process() ──▶ ✓ done
              │
              ✗ raises an exception
              ▼
        .quarantine/          ◀── the "sick bay" folder
          ├── item + its data
          ├── the full error traceback
          └── when/why it failed
```

Your job finishes. The sick items wait for you, with their full medical charts.

---

## Installation

Available on [**PyPI**](https://pypi.org/project/quarantine-py/) and [**conda-forge**](https://anaconda.org/conda-forge/quarantine-py/) as `quarantine-py`:

### pip

```bash
pip install quarantine-py
```

### conda / mamba / pixi

From conda-forge:

```bash
# conda
conda install -c conda-forge quarantine-py

# mamba
mamba install -c conda-forge quarantine-py

# pixi
pixi add quarantine-py
```

### uv

```bash
uv add quarantine-py            # inside a uv project
uv pip install quarantine-py    # standalone with uv
```

### pipx (CLI standalone)

If you only want the standalone `quarantine` command-line tool isolated:

```bash
pipx install quarantine-py
```

### For development / from source

```bash
# Install latest unreleased main directly from GitHub
pip install git+https://github.com/halcyon-past/quarantine

# Or clone for local development
git clone https://github.com/halcyon-past/quarantine.git
cd quarantine
pip install -e ".[dev]"       # includes pytest, ruff, mypy, hypothesis
```

**Requirements**

| | |
|---|---|
| Python | 3.10 or newer (CPython; tested on 3.10 - 3.13) |
| Runtime dependencies | none - it is standard library only. (The optional `s3://`, `gs://`, and `azure://` backends add their client libraries: `pip install "quarantine-py[s3]"`, `[gcs]`, or `[azure]`.) |
| Operating systems | Linux, macOS, Windows (tested on all three in CI) |
| Type checking | Fully typed, ships `py.typed` - works with mypy and Pyright out of the box (the codebase itself passes strict mypy) |

Installing also puts a `quarantine` command on your `PATH`. Check both halves:

```bash
$ quarantine --version
quarantine 2.1.0
$ python -c "import quarantine; print(quarantine.__version__)"
2.1.0
```

If the command is not found (a common `--user` install wrinkle), the module
form always works and takes the same arguments:

```bash
python -m quarantine list
```

Nothing needs configuring. The first time a call fails, `.quarantine/` appears
next to wherever you started Python. Add it to your `.gitignore` -
**quarantined inputs are real data, and real data does not belong in git.**

```gitignore
.quarantine/
```

---

## Usage

### 1. Basic — decorate and forget

```python
from quarantine import quarantine


@quarantine
def process(row):
    price = float(row["price"])  # crashes on "N/A"? quarantined.
    save_to_db(row["id"], price)


for row in rows:
    process(row)
```

### 2. See what got quarantined

```bash
$ quarantine list
  #  when         function   error                          input preview
  1  09:14:02     process    ValueError: could not convert  {'id': 8812, 'price': 'N/A', ...}
  2  09:31:44     process    KeyError: 'price'              {'id': 9107, ...}
```

### 3. Fix your code, then retry only the failures

```bash
$ quarantine retry
✓ 3 recovered · ✗ 1 still failing (kept in quarantine)
```

No rerunning the 9,996 items that already worked. 

*(Note: If your function lives in a standalone script rather than an installed package, use `-i` to tell quarantine where to import it from: `quarantine retry -i my_script.py`)*

### 4. Debug with the actual bad input

```bash
$ quarantine debug 2
# opens a Python debugger with `item` set to the exact input that failed
```

*(You can use `-i` here too: `quarantine debug 2 -i my_script.py`)*

The single biggest time-saver: you never have to *reproduce* the bug. The bug's exact input is sitting on disk.

### 5. Safety valve — when it's not the data's fault

If 50 items fail **in a row**, that's not bad data — that's your database being down. Quarantining 10,000 items would be silly. quarantine halts instead:

```
✋ 50 consecutive failures — this looks systemic, not bad data. Halting.
   Last error: ConnectionError: db.internal:5432 refused
```

Tune it: `@quarantine(halt_after=100)`.

### 6. Options (all optional)

```python
@quarantine(
    dir=".quarantine",  # where the sick bay lives - a folder, or s3://, gs://, azure://
    only=(ValueError, KeyError),  # only quarantine these; others still crash
    halt_after=50,  # consecutive-failure circuit breaker
    max_items=10_000,  # cap disk usage
    retries=2,  # retry transient failures
    backoff=0.5,  # base delay between retries
    backoff_factor=2.0,  # grow the delay per retry (exponential backoff)
    jitter=0.25,  # randomise the delay so workers spread out
    dead_after=5,  # records failing 5+ retries are skipped by blanket retries
    redact=["api_key", "password"],  # scrub these fields before saving inputs
    on_quarantine=my_alert_fn,  # e.g., send a Slack ping
    on_retry_success=my_metric_fn,  # hooks for the retry lifecycle too
)
def process(item): ...
```

### 7. Works on loops too, without a decorator

```python
from quarantine import shield

for item in shield(items, using=process):
    ...
```

---

## What's in the `.quarantine/` folder?

Plain files. No database, no magic — you can inspect everything yourself:

```
.quarantine/
├── 0001/
│   ├── input.pkl        # the exact item (pickle, JSON fallback for simple data)
│   ├── input.txt        # human-readable repr, so you can just *look* at it
│   ├── traceback.txt    # full error, exactly as it would have printed
│   └── meta.json        # function name, timestamp, attempt count, python/pkg versions
└── index.json
```

Design rules:
- **Atomic writes** — a crash mid-save never corrupts the folder.
- **Redaction before disk** — fields you mark as secret never touch the filesystem.
- **Dedup on rerun** — an item already in quarantine is skipped (no log spam), unless you `quarantine retry` it.
- **Serialization fallbacks** — pickle → JSON → repr. Something readable is *always* saved, even for exotic objects.

---

## Architecture & Guarantees

### Execution Path

```mermaid
flowchart TD
    A[Item] --> B["@quarantine wrapper"]
    B --> C{Known bad?}
    C -->|Yes| D[Return SKIPPED]
    C -->|No| E["Run target(*args, **kwargs)"]
    E -->|Success| F[Reset streak & return result]
    E -->|Exception| G{Retries left?}
    G -->|Yes| H[Exponential backoff + jitter] --> E
    G -->|No| I{Quarantinable?}
    I -->|No| J[Re-raise original exception]
    I -->|Yes| K[Redact secrets & serialize]
    K --> L["Stage in .tmp-* / write temp file"]
    L --> M["flush() + os.fsync()"]
    M --> N["Atomic commit: os.replace() / os.rename()"]
    N --> O["DLQ (Local / S3 / GCS / Azure / Unity Catalog / Redis)"]
    O --> P{Consecutive failures >= halt_after?}
    P -->|Yes| Q[Raise SystemicFailure]
    P -->|No| R[Return QUARANTINED]
```

### Why Atomic Disk Rename (`temp -> os.replace` / `os.rename`)

`quarantine` never writes directly to a committed record path or appends to a shared log file. Instead, it stages every record in a hidden temporary directory (`.tmp-*`), writes and `fsync`s each file (`meta.json` via `tempfile.mkstemp` → `flush()` → `os.fsync()` → `os.replace()`), and commits the record directory with `os.rename()`.

On POSIX filesystems, `rename()` / `os.replace()` within the same directory is an **atomic metadata operation**:
- If the process is killed (`SIGKILL`), loses power, or the disk fills up (`ENOSPC`) mid-write, the target record directory either **exists completely** or **does not exist at all**.
- You never end up with a half-written, truncated, or corrupted DLQ record—nor do concurrent threads/processes ever observe a partial write.
- Any orphaned `.tmp-*` staging directories left behind by a hard crash are invisible to readers and cleaned up automatically by `quarantine reindex`.

*(On object-store backends like S3, GCS, Azure, and Unity Catalog, `meta.json` is uploaded **last** as the commit point, so readers ignore any prefix without it.)*

### Failure Modes & Contract

`quarantine` is built around one core invariant: **never silently lose a failure.** When the DLQ backend itself fails, the contract is **fail loud (raise), never silently drop, and never silently fall back**:

| Failure Mode | Behavior |
|---|---|
| **Disk full / permission error** (local store) | Cleans up the `.tmp-*` staging directory and raises `StorageError` (chained from `OSError`). Nothing is dropped or half-written. |
| **Remote backend unreachable / timeout** (S3, GCS, Azure, Unity Catalog, Redis) | Raises `StorageError`. It **does not** silently fall back to local disk or drop the record—if your configured DLQ is down, you find out immediately. |
| **DLQ capacity reached** (`max_items`) | Raises `QuarantineFull` chained from the original exception (`raise QuarantineFull(...) from exc`). |
| **Systemic outage** (`halt_after` streak) | Persists the triggering record first, then raises `SystemicFailure`. |
| **`index.json` cache write fails** | Emits a warning and continues. `index.json` is an expendable cache; the record directory is the source of truth and `index.json` rebuilds on demand. |
| **Alert hook fails** (`on_quarantine`) | Emits a warning and continues so a broken Slack/Sentry webhook does not kill the batch run. |

### Architecture Decision Records (ADRs)

Deep-dive design trade-offs live in [`docs/adr/`](docs/adr/README.md) (and [`docs/on-disk-format.md`](docs/on-disk-format.md)):

- [ADR 0001 — Rename-based atomicity (temp-dir + rename vs. locks)](docs/adr/0001-rename-based-atomicity.md)
- [ADR 0002 — Directory per record vs. JSONL / SQLite](docs/adr/0002-directory-per-record.md)
- [ADR 0003 — Pickle-first serialization with lossy fallback chain](docs/adr/0003-pickle-first-serialization.md)
- [ADR 0004 — Zero runtime dependencies (stdlib vs. Pydantic/third-party)](docs/adr/0004-zero-runtime-dependencies.md)
- [ADR 0005 — Stateless poison detection](docs/adr/0005-stateless-poison-detection.md)
- [ADR 0006 — Hooks, not embedded servers](docs/adr/0006-hooks-not-servers.md)
- [ADR 0007 — Commit point for object-store backends](docs/adr/0007-object-store-commit-point.md)

---

## Command-line reference

Every command takes `-d/--dir PATH` (default: `$QUARANTINE_DIR`, else
`./.quarantine`), and `list`, `show`, `retry` and `stats` all take `--json` so
you can pipe them somewhere useful.

| Command | What it does |
|---|---|
| `quarantine list` | Table of everything quarantined. `ls` works too. `-f/--function NAME`, `-n/--limit N`. |
| `quarantine show ID [ID...]` | One record in full: metadata, the input, the whole traceback. |
| `quarantine retry [ID...]` | Re-run records; delete the ones that now succeed. `-f/--function NAME`, `--dry-run`, `-i/--import FILE.py` (for functions that live in a script). |
| `quarantine debug ID` | Re-run one record and drop you into `pdb` **on the frame that raised**. `-p/--print` to just dump it, `--no-post-mortem` to skip re-running and get the input in scope, `-i/--import FILE.py` as above. |
| `quarantine clear [ID...]` | Delete records. With no ids it clears everything and asks first; `-y/--yes` skips the prompt. `rm` works too. |
| `quarantine stats` | Counts by function and by error type, plus how much disk the folder is using. |
| `quarantine reindex` | Rebuild `index.json` from the record folders and sweep up leftover temp files from a hard crash. |
- `quarantine ui` spins up a local web dashboard to view tracebacks visually.


Exit codes, for scripts and CI:

| Code | Meaning |
|---|---|
| `0` | Everything you asked for succeeded. |
| `1` | The command ran, but something is still wrong - a retry failed again, or a record could not be replayed. |
| `2` | Bad usage, or the folder could not be read. |

```bash
# fail a nightly job if anything is still sitting in quarantine
quarantine retry || echo "still broken - look at: $(quarantine list -n 3)"
```

## Python API reference

```python
from quarantine import quarantine, shield, Quarantine, QUARANTINED, records, retry
```

**Decorating and looping**

| | |
|---|---|
| `@quarantine` / `@quarantine(...)` | Wrap one function. Options are listed under [Options](#6-options-all-optional). Works on `async def`. |
| `shield(items, using=fn, **options)` | Iterator yielding only the results that worked. |
| `ashield(items, using=fn, **options)` | Same, for `async def` work and/or async iterables. |

**Return values.** A quarantined call returns the `QUARANTINED` sentinel; an
input recognised as already-bad returns `SKIPPED`. Both are falsy, so
`if process(item):` does the sensible thing. Use `is_quarantined(result)` /
`is_skipped(result)` when you want to be explicit.

**The explicit object**, when you would rather pass something around than rely
on a decorator:

```python
from quarantine import Quarantine

q = Quarantine("build/bad-rows", halt_after=10, redact=["api_key"])

safe = q.wrap(process)  # same as the decorator
q.call(process, item)  # one-off call, same protection
await q.acall(fetch, url)  # async one-off
q.records()  # list[Record], oldest first
q.retry()  # -> RetryResult(recovered, still_failing, unretryable)
await q.aretry()  # for records from async functions
q.clear()  # empty the folder
q.stats  # Stats(processed, quarantined, skipped, recovered)
q.summary_line()  # the one-line report, or None
len(q), list(q)  # how many records; iterate them
```

**Module-level shortcuts** operate on the default folder (or `dir=`):
`records()`, `retry()`, `aretry()`, `clear()`, `summary()`.

**A `Record`** is what you get back from `records()`:

```python
record = records()[0]
record.id  # 1
record.function  # "process" (qualified name in .qualified_name)
record.error_type  # "ValueError"
record.summary  # "ValueError: could not convert string to float: 'N/A'"
record.attempts  # 2, after one retry
record.redacted  # ["api_key"] - what was scrubbed
record.path  # Path(".quarantine/0001")
record.traceback_text()  # the stored traceback
record.load_call()  # Call(args=({...},), kwargs={}) - the original input
record.load_call().item  # the item itself
```

**Exceptions** (all subclass `QuarantineError`, and none of them are ever
quarantined themselves):

| | |
|---|---|
| `SystemicFailure` | The `halt_after` circuit breaker tripped. `.count`, `.last_error`. |
| `QuarantineFull` | `max_items` reached. Nothing is dropped silently - this is raised instead, chained from the original error. |
| `StorageError` | The folder could not be read or written. |
| `ResolutionError` | A retry could not import the function a record came from. |

**Environment**

| | |
|---|---|
| `QUARANTINE_DIR` | Default folder for both the library and the CLI. |

## Documentation

Rendered and searchable at **[quarantine-py.aritro.cloud](https://quarantine-py.aritro.cloud)**, or browse the sources:

| | |
|---|---|
| [PyPI: quarantine-py](https://pypi.org/project/quarantine-py/) | The released package - versions, wheels, and metadata. |
| [Conda-forge: quarantine-py](https://anaconda.org/conda-forge/quarantine-py) | Conda feedstock package for conda, mamba, and pixi. |
| [Releases](https://github.com/halcyon-past/quarantine/releases) | New versions, with notes. **Watch → Custom → Releases** on this repo to get notified. |
| [docs/installation.md](https://quarantine-py.aritro.cloud/installation/) | Installing, verifying, upgrading, uninstalling. |
| [docs/usage.md](https://quarantine-py.aritro.cloud/usage/) | The full guide: options, async, threads, retry loops, alerting, recipes. |
| [docs/examples.md](https://quarantine-py.aritro.cloud/examples/) | Practical real-world examples and the file structure behind the scenes. |
| [docs/recipes.md](https://quarantine-py.aritro.cloud/recipes/) | Framework recipes: a pandas ETL job, a web scraper, an Airflow task, a FastAPI background worker. |
| [docs/cli.md](https://quarantine-py.aritro.cloud/cli/) | Every command, flag and exit code, with output samples. |
| [docs/api.md](https://quarantine-py.aritro.cloud/api/) | Complete Python API reference. |
| [docs/on-disk-format.md](https://quarantine-py.aritro.cloud/on-disk-format/) | What is in `.quarantine/`, and the guarantees about it. |
| [docs/remote-storage.md](https://quarantine-py.aritro.cloud/remote-storage/) | One shared quarantine on S3, GCS, Azure Blob Storage, Redis, or Databricks Unity Catalog Volumes for a fleet of workers: setup, credentials, IAM. |
| [docs/aws-s3.md](https://quarantine-py.aritro.cloud/aws-s3/) | AWS S3 guide: IAM policies, ECS/EKS/Lambda auth, SSE-KMS, and LocalStack. |
| [docs/gcp-gcs.md](https://quarantine-py.aritro.cloud/gcp-gcs/) | Google Cloud Storage guide: ADC, GKE Workload Identity, CMEK, and fake-gcs-server. |
| [docs/azure-blob.md](https://quarantine-py.aritro.cloud/azure-blob/) | Azure Blob Storage guide: Entra ID Managed Identity, connection strings, AKS, and Azurite. |
| [docs/observability.md](https://quarantine-py.aritro.cloud/observability/) | Wiring the hooks into Prometheus, Datadog, Sentry and plain logging. |
| [docs/benchmarks.md](https://quarantine-py.aritro.cloud/benchmarks/) | What the decorator costs when nothing fails, with the methodology. |
| [docs/troubleshooting.md](https://quarantine-py.aritro.cloud/troubleshooting/) | "It skipped my item", "retry says it cannot import", and friends. |
| [docs/faq.md](https://quarantine-py.aritro.cloud/faq/) | Longer answers to the questions below. |
| [docs/adr/](https://quarantine-py.aritro.cloud/adr/) | Architecture decision records: why rename-based atomicity, why not JSONL, why pickle-first, and friends. |
| [CHANGELOG.md](https://github.com/halcyon-past/quarantine/blob/main/CHANGELOG.md) | What changed, and when. |
| [ENHANCEMENTS.md](https://github.com/halcyon-past/quarantine/blob/main/ENHANCEMENTS.md) | What is coming next - more storage backends (Redis, Databricks) - and why. |
| [SECURITY.md](https://github.com/halcyon-past/quarantine/blob/main/SECURITY.md) | Reporting vulnerabilities, the threat model, and the supply-chain posture. |
| [CONTRIBUTING.md](https://github.com/halcyon-past/quarantine/blob/main/CONTRIBUTING.md) | Setup, the checks, and the ground rules for changes. |

## When NOT to use quarantine

Honesty section:

- **You want the crash.** In a bank transfer pipeline, stopping on the first error might be correct. Silently continuing is a choice — make it deliberately.
- **You're already on Celery/Kafka/Airflow.** Those have dead-letter queues; use them. quarantine is for the 95% of scripts that will never justify that machinery.
- **Failures are expected and normal** (e.g., "404 means skip"). Handle those with a normal `if`/`except` — quarantine is for *unexpected* failures you'll want to investigate.

## FAQ

**Is this just a dead-letter queue?**
Yes — that's exactly the pattern, ported from message-queue infrastructure to a plain Python for-loop. No broker, no server, one decorator.

**Async?**
`@quarantine` works on `async def` too.

**Threads/processes?**
Yes — safe under `threading`, `multiprocessing` and `concurrent.futures`. Writes are atomic, ids cannot collide, and the folder is append-only per item; the test suite proves it with real concurrent processes sharing one folder. Details in [docs/usage.md](https://quarantine-py.aritro.cloud/usage/).

---

**Created by [Aritro Saha](https://www.aritro.cloud)** · [Architecture Case Study](https://www.aritro.cloud/projects/quarantine) · [Engineering Deep-Dive](https://www.aritro.cloud/blog/python-dead-letter-queue-batch-pipelines)

*Made for everyone whose overnight job died at item 5,247.*
