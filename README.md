# vimod

vimod is a command-line checker that scans log files for timestamps that go backwards and prints one line per problem.

Reads the first ISO-style timestamp on each log line and reports lines that are earlier than a line before them.

## Install

```sh
git clone https://github.com/gomyx/vimod
cd vimod
```

It needs Python 3.10 or newer and nothing else: the whole tool is `main.py`.

## Usage

```sh
python3 main.py sample.log
```

Pass several files at once, or `-` to read standard input. From your own code:

```python
from main import check

with open("sample.log", encoding="utf-8") as f:
    for line, message in check(f.read()):
        print(line, message)
```

## What it checks

- A line whose timestamp is earlier than the latest timestamp seen so far.
- A timestamp-shaped value that is not a real date or time, such as month 13.
- Lines without a timestamp (stack traces, continuation lines) are skipped.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.log` file in this repository prints:

```text
sample.log:3: timestamp 2026-03-01 09:59:58 is earlier than line 2
sample.log:6: bad timestamp 2026-13-01 10:00:09
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `python3 main.py <files>` as a build step. The job fails when vimod finds timestamps that go backwards in your log files, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. vimod only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

Logs merged from several hosts interleave clocks that are a few seconds apart. Log rotation can split one burst of events across two files that are later concatenated. Time zones are often implied rather than written, so two sources can be hours apart. Multi-line stack traces carry no timestamp of their own.

## Limitations

Only `YYYY-MM-DD HH:MM:SS` and the `T` separator form are recognised.

## License

MIT. See [LICENSE](LICENSE).
