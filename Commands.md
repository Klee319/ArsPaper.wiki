# コマンド一覧

全コマンドは `/ars` をベースにしています。

## 一般コマンド（arspaper.use）

| コマンド | 説明 |
|---------|------|
| `/ars mana` | 現在のマナ情報を表示（最大マナ、リジェン速度、各種ボーナス） |
| `/ars spell list` | アンロック済みグリフの一覧を表示 |
| `/ars spell set <slot> <Name:form> <effects...>` | スペルスロットにスペルを設定 |
| `/ars spell bind <slot>` | スペルをホットバーにバインド |
| `/ars backpack` | バックパックGUIを開く（スレッド装着時） |
| `/ars recipes` | レシピブラウザGUIを開く |
| `/ars ranking glyphs` | グリフアンロック数ランキング |
| `/ars ranking mana` | マナ消費量ランキング |

## 管理コマンド（arspaper.admin）

| コマンド | 説明 |
|---------|------|
| `/ars give <itemId>` | カスタムアイテムを付与（タブ補完対応） |
| `/ars reload [reset]` | 設定ファイルを再読込（`reset`で初期化） |
| `/ars cleanup` | 残留ArmorStandを除去 |
| `/ars debug` | デバッグモード（マナ無限）のトグル。サーバー再起動後も維持される |
| `/ars fixmana [player]` | プレイヤーのマナ値を再計算・修正 |
| `/ars pvp <on\|off>` | PVPモードの切替 |
| `/ars glyph unlockall` | 全グリフをアンロック |
| `/ars glyph lockall` | 全グリフをロック |

## スペル設定の例

```
/ars spell set 1 ファイアボール:projectile harm ignite amplify
/ars spell set 2 回復:self heal extend_time
/ars spell set 3 採掘:touch break amplify amplify fortune
```

### フォーマット
```
/ars spell set <スロット番号> <スペル名>:<フォーム> <エフェクト1> [オーグメント...] [エフェクト2] [オーグメント...]
```

- スペル名は自由に設定可能（日本語OK）
- オーグメントは直前のエフェクトに適用される
- 同じオーグメントを複数回指定でスタック（上限あり）
