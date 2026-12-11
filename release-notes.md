Over-the-board games from the [Lichess broadcasts](https://lichess.org/broadcast) of the current month, updated daily.
Used by XBase until Lichess publishes its own monthly file on [database.lichess.org](https://database.lichess.org/#broadcasts).

- `manifest.json`: per month the monthly file and the daily files, with number of games, size and SHA-256
- `lichess_broadcast_YYYY-MM.pgn.gz`: all games of that month so far (classical, rapid and blitz; no online games, variants or engines)
- `lichess_broadcast_YYYY-MM_YYYY-MM-DD_HHmm.pgn.gz`: only the games that were new or changed in that daily run (UTC); never changes after publication
- `state.json`: rounds already fetched (for the next run)

Source: Lichess.org broadcasts, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
These files are distributed under the same license.
