# HikariScoreBoard

Minecraft 1.18.2 向けの **Fabric サーバーサイド Mod** です。  
プレイヤー統計をランキング表示し、必要に応じて複数サーバーの値を合算できます。

- クライアント側 Mod は不要（vanilla クライアントで利用可）
- `/hikari` コマンドで表示切替・管理
- 複数サーバー合算（sharedDir + aggregate）
- Velocity 経由の高速同期通知（任意）
- Discord Forum への定期投稿（任意）

---

## 1. 主な機能

### 1.1 ランキング表示
表示対象（`StatType`）:

- `BLOCKS_MINED`（総採掘数）
- `BLOCKS_PLACED`（総設置数）
- `ORES_MINED`（鉱石採掘数）
- `VILLAGER_TRADES`（村人交易数）
- `HOSTILE_KILLS`（敵対Mobキル数）
- `DEATHS`（死亡数）
- `PLAYER_LEVEL`（プレイヤーレベル）
- `CRAFTING_COUNT`（クラフト回数）
- `PING`（Ping）
- `HEALTH`（体力）
- `MOB_KILL:<mobId>`（Mob別キル数）
- `ITEM_MINED:<itemId>`（ブロック/アイテム別採掘数）
- `BLOCK_PLACED:<blockId>`（ブロック別設置数）

### 1.2 集計イベント

- ブロック破壊時: `blocks_mined`、鉱石なら `ores_mined`、加えて blockId ごとの採掘数
- ブロック設置時: `blocks_placed`、加えて blockId ごとの設置数
- 敵対Mob撃破時: `hostile_mob_kills`、加えて mobId ごとのキル数
- プレイヤー死亡時: `deaths`
- 村人交易時: `villager_trades`
- クラフト時: `crafting_count`（Shiftクラフトも考慮）
- プレイヤーレベル: ログイン時 + 定期同期

### 1.3 永続化と表示更新

- `stats.dat`（NBT, 圧縮）へ保存
- atomic write で保存（`.tmp` -> 本体）
- 更新通知は `BroadcastScheduler` で coalesce して送信負荷を低減
- `RateLimiter` と `NetworkLoadMonitor` による負荷制御

### 1.4 複数サーバー合算

- 各サーバーの `stats.dat` を `<sharedDir>/<serverId>.dat` として配布
- `AggregateRegistry` が他サーバー `.dat` を読み込み、ランキング/合計に加算
- 反映経路:
  - FileWatcher（共有ディレクトリの変更監視）
  - 定期リスキャン（`rescanIntervalTicks`）
  - Velocity プラグインメッセージ（任意）

### 1.5 Discord 連携（任意）

- Discord Forum にランキングを定期投稿
- `/refresh` スラッシュコマンドで即時更新
- fixed stats + watched 系（mob/item/block）を個別スレッド管理

---

## 2. 動作環境

- Minecraft `1.18.2`
- Fabric Loader + Fabric API
- Java（プロジェクトの Gradle 設定に従う）
- Discord連携時のみ Bot Token / Forum Channel
- Velocity連携時のみ proxy 側プラグイン

---

## 3. 導入手順

## 3.1 単一サーバー

1. `build/libs/hikariscoreboard-<version>.jar` を `mods/` に配置
2. サーバー起動
3. 初回起動で `<world>/data/hikariscoreboard/` に設定/データを生成

## 3.2 複数サーバー合算（s1 + s2 など）

1. 全サーバーから参照できる共有ディレクトリを用意
2. 各サーバーの `sync.json` を編集（`serverId` は必ずユニーク）
3. 各サーバーを再起動
4. `/hikari aggregate list` で読込済みサーバーを確認

## 3.3 Velocity 連携（任意）

1. `velocity-plugin/build/libs/velocity-plugin-<version>.jar` を Velocity の `plugins/` に配置
2. proxy を再起動
3. backend が `hikariscoreboard:sync` で更新通知をブロードキャスト

補足:

- Velocity の通知送信には backend 側に最低1人プレイヤーが必要です
- プレイヤー不在時でも FileWatcher / 定期リスキャンで最終的に反映されます

---

## 4. コマンド一覧（/hikari）

注意:

- 以下のチャット表示は **緑色** で出ます
- `OP2` 表記は `src.hasPermissionLevel(2)` が必要
- `/hikari` 本体はプレイヤー実行前提（コンソール実行非対応）

| コマンド | 権限 | 説明 | 主なチャット表示 |
|---|---|---|---|
| `/hikari` | なし | GUIを開く | 通常は表示なし（レート制限時: `Please wait a moment before reopening the menu.`） |
| `/hikari blocks_mined` | なし | 総採掘数に切替 | `スコアボードをTotal Blocks Minedに変更しました` |
| `/hikari blocks_placed` | なし | 総設置数に切替 | `スコアボードをTotal Blocks Placedに変更しました` |
| `/hikari deaths` | なし | 死亡数に切替 | `スコアボードをTotal Deathsに変更しました` |
| `/hikari hostile_kills` | なし | 敵対Mobキル数に切替 | `スコアボードをTotal Hostile Killsに変更しました` |
| `/hikari ores_mined` | なし | 鉱石採掘数に切替 | `スコアボードをTotal Ores Minedに変更しました` |
| `/hikari villager_trades` | なし | 村人交易数に切替 | `スコアボードをTotal Villager Tradesに変更しました` |
| `/hikari playerlevel` | なし | レベル表示に切替 | `スコアボードをPlayer Levelに変更しました` |
| `/hikari ping` | なし | Ping表示に切替 | `スコアボードをPing (ms)に変更しました` |
| `/hikari health` | なし | 体力表示に切替 | `スコアボードをHealthに変更しました` |
| `/hikari crafting` | なし | クラフト回数に切替 | `スコアボードをCrafting Countに変更しました` |
| `/hikari mob <mobId>` | なし | Mob別キルに切替 | `スコアボードをMob Kills (<mobId>)に変更しました` |
| `/hikari mine <itemId>` | なし | item/block別採掘に切替 | `スコアボードを<itemId> Minedに変更しました` |
| `/hikari place <blockId>` | なし | block別設置に切替 | `スコアボードを<blockId> Placedに変更しました` |
| `/hikari show` | なし | 表示ON | `Scoreboard shown.` |
| `/hikari hide` | なし | 表示OFF | `Scoreboard hidden.` |
| `/hikari view <@s\|@a\|@o\|playerName> <stats>` | OP2 | 対象プレイヤーの表示設定を変更 | 成功: `Updated scoreboard for <n> player(s).` 失敗: `Unknown stats value.` / `No players found.` |
| `/hikari set <@s\|@a\|@o\|playerName> <stats> <value>` | OP2 | 統計値を直接設定 | 例: `Set blocks_mined to 100 for 1 player(s).`、失敗: `Ping cannot be set manually.` など |
| `/hikari block add <playerName>` | OP2 | ブロックリスト追加 | `Added to blocklist.` / 失敗: `Unknown player.` |
| `/hikari block remove <playerName>` | OP2 | ブロックリスト削除 | `Removed from blocklist.` / 失敗: `Unknown player.` |
| `/hikari block list` | OP2 | ブロックリスト表示 | `Blocklist is empty.` または `Blocklist: ...` |
| `/hikari aggregate reload` | OP2 | aggregate再読込 | `Reloaded aggregate sources: <n>` |
| `/hikari aggregate list` | OP2 | aggregate読込先一覧 | `No aggregate sources.` または `Aggregate sources: ...` |
| `/hikari refresh` | OP2 | Discord即時更新要求 | `Discord leaderboard refresh queued.` / 不可時: `Discord refresh is unavailable. Check bot settings or startup state.` |
| `/hikari toplimit <1-500>` | OP2 | 表示上限変更 | `Top limit set to <value>` |

`view/set` の `stats` 引数は次を受け付けます:

- `blocks_mined` / `blocks_placed` / `deaths` / `hostile_kills` / `ores_mined`
- `villager_trades` / `player_level` / `playerlevel` / `ping` / `health`
- `crafting_count` / `crafting`
- `mob:<mobId>` / `mine:<itemId>` / `place:<blockId>`

---

## 5. 設定ファイル

配置先: `<world>/data/hikariscoreboard/`

## 5.1 `stats.dat`

- メイン統計データ（NBT）
- `topLimit`、プレイヤー統計、blocked を保持

## 5.2 `player_settings.json`

- プレイヤーごとの表示設定（表示中stat、mob/item/blockサブID、visible）

## 5.3 `sync.json`

```json
{
  "serverId": "s1",
  "sharedDir": "/opt/minecraft/shared/hikariscoreboard",
  "sharedEnabled": true,
  "aggregateEnabled": true,
  "rescanIntervalTicks": 600,
  "publishIntervalTicks": 600
}
```

各項目:

- `serverId`: サーバー識別子（**必ずユニーク**）
- `sharedDir`: 共有ディレクトリ（空ならローカル aggregate を利用）
- `sharedEnabled`: 自サーバー `.dat` の publish / watcher 利用のON/OFF
- `aggregateEnabled`: ランキングに他サーバー分を加算するか
- `rescanIntervalTicks`: 定期再読込間隔（tick）
- `publishIntervalTicks`: 自サーバー publish 間隔（tick）

## 5.4 `aggregate/<serverId>.dat`

- 他サーバーのスナップショット
- `AggregateRegistry` が読み込み対象とするファイル

## 5.5 `discord.properties`

```properties
enabled=true
token=YOUR_BOT_TOKEN_HERE
channelId=1234567890123456789
primary=true
publishIntervalMs=3600000
topLimit=15
watchedMobs=creeper,zombie,skeleton
watchedItems=diamond_ore,ancient_debris
watchedBlocks=oak_log,stone
```

各項目:

- `enabled`: Discord連携を有効化
- `token`: Bot token
- `channelId`: Forum Channel ID
- `primary`: 複数サーバー時、Discord投稿実行サーバーを1台に限定するためのフラグ
- `publishIntervalMs`: 投稿間隔（最小1000ms）
- `topLimit`: Discord表示件数（最小1）
- `watchedMobs`: `mob:<id>` 投稿対象（CSV）
- `watchedItems`: `mine:<id>` 投稿対象（CSV）
- `watchedBlocks`: `place:<id>` 投稿対象（CSV）

自動生成:

- `discord_threads.properties`（スレッドID/メッセージIDの保持）

---

## 6. Velocity プラグイン詳細

場所: `velocity-plugin/`

- プラグインID: `hikariscoreboard`
- チャネル: `hikariscoreboard:sync`
- 挙動:
  - backend から受けた sync メッセージを、送信元以外の backend へ中継
  - 中継時は各 backend の接続プレイヤー1名を transport として利用

この通知を受けると backend 側 `VelocityBridge` が `AggregateRegistry.reloadOne(serverId)` を実行し、該当サーバー分のみ再読込します。

---

## 7. Discord 連携の使い方

1. Discord Developer Portal で Bot 作成
2. Forum へ bot を招待（`bot` + `applications.commands`）
3. 権限付与（最低限）

- `View Channel`
- `Send Messages`
- `Manage Messages`
- `Create Public Threads`
- `Manage Threads`

4. `discord.properties` を設定
5. `primary=true` のサーバーのみ bot を起動
6. `/hikari refresh` または Discord `/refresh` で即時更新

補足:

- 固定投稿対象: `blocks_mined`, `blocks_placed`, `ores_mined`, `villager_trades`, `hostile_kills`, `deaths`, `crafting_count`
- watched 系は設定した ID のみ投稿
- 1ページあたり文字数制限に合わせ自動分割

---

## 8. データ移行

### 8.1 旧 `stats.json` から

- 起動時に `stats.dat` へ自動移行
- 移行後、旧ファイルは `stats.json.imported` へリネーム

### 8.2 旧 MySQL スナップショットから

`scripts/import_mysql_snapshots.py` を使用:

```bash
pip install pymysql nbtlib
python3 scripts/import_mysql_snapshots.py \
  --host 127.0.0.1 --db minecraft --user root --password xxxxx \
  --table hikariscoreboard_merge_snapshots \
  --out /opt/minecraft/shared/hikariscoreboard \
  --self-server-id s1
```

---

## 9. ビルド

```bash
./gradlew :compileJava            # Fabric mod のコンパイル
./gradlew :build                  # Fabric mod (remapJar含む)
./gradlew :velocity-plugin:build  # Velocity plugin のビルド
```

生成物:

- Fabric mod: `build/libs/hikariscoreboard-<version>.jar`
- Velocity plugin: `velocity-plugin/build/libs/velocity-plugin-<version>.jar`

---

## 10. 運用上の注意

- `serverId` 重複は不可
- `primary=true` は複数サーバー中で通常1台だけ
- `sharedDir` は全サーバーから読み書き可能なパスを指定
- コンソールから `/hikari` 直実行は非対応（プレイヤー専用）
- `PING` / `HEALTH` は `/hikari set` で手動設定不可

---

## 11. ライセンス

MIT
