# Schedule Rehearsal

A C# / .NET 10 tool for previewing how an IANA time zone rule change affects persisted Quartz.NET triggers in SQLite, approving the exact trigger moves by hash, and safely resuming if the migration process gets killed halfway through.

[Interactive replay](https://naxe.dev/labs/schedule-rehearsal/) · [Sample run receipt](web/receipts/morning.json)

## The problem it tests

When a jurisdiction cancels or shifts daylight saving rules after jobs are already scheduled, a naive migration breaks one of two kinds of jobs:

• **Local wall time jobs** (like a 9:00 AM daily briefing) need their stored UTC fire time updated to stay at 9:00 AM local time.
• **Fixed UTC jobs** (like a 14:00 UTC settlement export) must keep their exact UTC instant.

Schedule Rehearsal tracks job intent explicitly using Noda Time TZDB rules, compares the three policies against fresh SQLite databases, and tests killing the worker with `SIGKILL` right after the first trigger commits to verify idempotent restart.

| Scenario (fresh SQLite DBs) | Intent aware | Keep UTC instant | Recompute wall time |
| --- | ---: | ---: | ---: |
| Morning dispatch (missed jobs) | 0 / 4 | 2 / 4 | 2 / 4 |
| Midnight DST fold (missed jobs) | 0 / 2 | 1 / 2 | 1 / 2 |

## Running the suite

Requires the .NET 10 SDK and Python 3.9+ (macOS or Linux). Time zone rule files are checked in.

```sh
sh scripts/verify.sh
```

This builds the CLI, creates temporary SQLite databases, kills the child process mid migration with `SIGKILL`, restarts it to finish the remaining triggers, replays the approval to confirm zero duplicate callbacks, and checks the results against the saved JSON receipts (covering Havana, Winnipeg, New York, and Lord Howe DST edge cases).

## Stepping through manually

```sh
lab() { dotnet src/bin/Release/net10.0/Rehearsal.dll "$@"; }
db="$(mktemp -d)/morning.db"
lab init "$db" scenarios/morning.json
lab preview "$db"
hash="$(lab preview "$db" | jq -r .hash)"
lab approve "$db" "$hash"
lab interrupt "$db"      # press Ctrl-C after "trigger-committed"
lab inspect "$db"
lab resume "$db"         # finishes remaining triggers
lab resume "$db"         # idempotent replay, zero extra callbacks
```

You can also run `lab edit-local "$db" 09:15` between preview and approval to see stale hash rejection, or serve the static replay UI locally with `python3 -m http.server 8000 --directory web`.

## Key files

• `src/Rules.cs`: Noda Time TZDB rule loading, DST fold handling, and spring gap detection
• `src/Runner.cs`: Plan hashing, stale approval rejection, and Quartz trigger reconciliation
• `src/Ledger.cs`: Transactional SQLite callback and effect ledger preventing silent duplicates
• `scripts/replay.py`: `SIGKILL` process interruption harness

## Scope & credits

Tested against single writer / single worker SQLite setups with a simulated Quartz `FakeTimeProvider` clock (clustered scheduling and crashes inside an already running job are out of scope). Built on Quartz.NET, Noda Time, and IANA TZDB data; see [NOTICE](NOTICE) and [licenses](licenses).
