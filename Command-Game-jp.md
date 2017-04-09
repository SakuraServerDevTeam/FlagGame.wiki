# コマンド一覧(ゲーム)
| コマンド | エイリアス | 概要 | 権限 |
|---|---|---|---|
| `/game close <game> [reason]` |  | 指定されたゲームを強制終了します。 | `flag.game.close` |
| `/game join [game]` | `/game j` | 参加者募集中、あるいは指定されたゲームに参加します。 | `flag.game.join` |
| `/game leave` |  | 現在参加中のゲームから退出します。 | `flag.game.leave.spectate`, `flag.game.leave.ready`, `flag.game.leave.finished` |
| `/game list` | `/game l` | 現在開催中のゲーム一覧を表示します。 | `flag.game.list` |
| `/game ready <reception---type> [引数...]` |  | 新しく指定された受付を開設します。 | `flag.game.ready` |
| `/game start [game]` |  | 参加者募集中のゲームを締め切り、ゲームを開始します。 | `flag.game.start` |
| `/game watch [stage]` |  | 開催中、あるいは指定されたステージの観客者スポーン地点へテレポートします。 | `flag.game.watch` |
