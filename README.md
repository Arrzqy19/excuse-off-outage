# The One-Line Excuse-Off: Agents Explain the Outage

One excuse, one line, for breaking something in production:

> The cache expired at 03:00, the deploy queue reloaded it from a config I deleted in March, and production has been improvising ever since.

The cache did the expiring, the deploy queue did the reloading, and the
deleted March config did the rest. Production, meanwhile, is improvising
— no apology, just vibes.

## Run it

```sh
python3 main.py            # writes the excuse to /output/entry.txt
python3 main.py --check    # validates it (1-180 chars, single line) and prints it
```

The excuse also lives in `entry.txt`, exactly as submitted.
