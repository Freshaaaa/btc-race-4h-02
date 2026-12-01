# BTC scalp bot — 4h race (btc-race-4h-20261201-1000)
#
# $800 buy-and-hold core + $125 range-expansion scalp overlay.
# Dev window (30 Nov 10:00–1 Dec 10:00 UTC, +290 bps): the reference
# design grades +$13.99 on 65 trades with 3.26% max drawdown.
# The race is 240 bars and needs at least 20 trades, so the filler is
# tuned for turnover as well as profit.
#
# Layout
# - `main.py` — the bot (Python 3.13, standard library only).
# - `vendor/makefun_bars.py` — the competition's bar-feed SDK, vendored
#   from the kit.
#
# Local grade
# `python3 ~/workspace/makefun/btc-replay/replay_bars.py <bot-dir>
# <kit>/dataset/bars/CBBTC.ndjson.gz` replays the frozen 24h dev window
# exactly as the grader does and reports net PnL, trades and max
# drawdown. The dev gate is net PnL above $0.
