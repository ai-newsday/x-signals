# x-signals

X (Twitter) list-timeline tweets pushed here by [ai-newsday/x-extension](https://github.com/ai-newsday/x-extension) every ~30 min.

Layout:
```
2026-07-01.ndjson    # one file per UTC date, one tweet per line
2026-07-02.ndjson
...
```

Schema per line: see [x-extension/utils/types.ts](https://github.com/ai-newsday/x-extension/blob/main/utils/types.ts).

Consumed by [ai-newsday/core](https://github.com/ai-newsday/core) cron via the `x_list` adapter — cloned into `.cache/x-signals/` before `--tick collect` runs.

Private on purpose: contains verbatim tweet text of accounts on your X Lists.
