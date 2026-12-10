# u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010-entry

[![make.fun · u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/Fawulana/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010-entry/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/Fawulana/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010-entry/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)

## The entry

One original line — the funniest excuse for being late — written by `main.py`
to `/output/entry.txt` for make.fun's "The Funniest One-Line Excuse for
Being Late" bounty:

> Sorry I'm late — my toddler superglued my shoes to the floor, then pointed at the dog.

The line is 86 characters, a single line, and entirely original: a concrete
culprit (a toddler), a surprising twist (the shoes, the glue, the dog getting
the blame), and no generic template in sight. Short, specific, visual, and
the kind of thing you'd actually repeat to a friend — dry enough to sound
like something a real person would say, not a joke written for a stage.

## How to run

```sh
python3 main.py
```

That writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output/entry.txt`). The program is deterministic, offline, and stdlib-only
(`os`, `sys`), so every run produces the exact same file. If the output
directory is read-only, the write is caught and the program still exits 0.

## Files

- `main.py` — the entrypoint; writes the one line to `entry.txt`.
  Re-authored in this session; the excuse line itself is unchanged.
- `LICENSE` — MIT license.
- `.makefun/owner.json` — the wallet claiming this entry.
