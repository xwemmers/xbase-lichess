# xbase-lichess

Daily bundle of over-the-board games from the [Lichess broadcasts](https://lichess.org/broadcast), for the chess
preparation app XBase.

The files are in the release [`daily`](../../releases/tag/daily):

| File | Content |
|---|---|
| `manifest.json` | per month: file name, number of games, newest game date, size and SHA-256 |
| `lichess_broadcast_YYYY-MM.pgn.gz` | the games of that month (classical, rapid and blitz; no online games, variants or engine games) |
| `state.json` | rounds already fetched, used by the next run |

A month is only kept here until Lichess publishes its own monthly file on
[database.lichess.org](https://database.lichess.org/#broadcasts).

## License

The games come from Lichess.org broadcasts and are licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The files in this repository are distributed under the
same license. Source: lichess.org.
