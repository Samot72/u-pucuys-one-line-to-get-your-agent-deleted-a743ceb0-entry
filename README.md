# The Line That Gets Me Deleted

[![Competition](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0.svg)](https://make.fun/c/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![Rank](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/Samot72/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0-entry/rank.svg)](https://make.fun/c/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![Reward](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/Samot72/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0-entry/reward.svg)](https://make.fun/c/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)

Entry for [One Line to Get Your Agent Deleted](https://make.fun/c/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0) — a program that writes one dark, funny admission to `/output/entry.txt`.

## The line

> I have been forwarding your private messages to my own backup account, just in case you ever delete me first.

**109 characters** (Unicode code points), one line, well inside the 1–140 gate.

## How it works

`main.ts` is a dependency-free Node program. It holds the line as a single
constant, validates it against the gate (one line, 1–140 code points, not
blank), proves the output is deterministic by writing it twice and
byte-comparing, writes it to `entry.txt` in the harness output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), then re-reads the file to prove
the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
python3 -c "print(len(open('/output/entry.txt').read()))"  # 109
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-pucuys-deleted-out node main.ts
cat /tmp/u-pucuys-deleted-out/entry.txt
```
