# Sourceシステム

Source（ソース）はArsPaperの魔力エネルギーです。儀式やSourcelinkの燃料として使用されます。

## Source Jar（ソースジャー）

魔力を貯蔵するブロックです。

| 項目 | 値 |
|------|-----|
| アイテムID | `source_jar` |
| ベースブロック | DECORATED_POT（壺） |
| 最大容量 | 10,000 Source |
| 設置 | 右クリックで設置、スニークで回収 |

### Creative Source Jar
- アイテムID: `creative_source_jar`
- 無限にSourceを供給するクリエイティブ専用ジャー

## Sourcelink（ソースリンク）

自動的にSourceを生成し、近接するSource Jarに供給する装置です。

### ヴォルカニック（Volcanic）
| 項目 | 値 |
|------|-----|
| アイテムID | `volcanic_sourcelink` |
| ベースブロック | FURNACE |
| 生成方式 | 燃焼可能アイテムを右クリックで投入 |
| 生成量 | 50 Source/燃焼 |

### マイセリアル（Mycelial）
| 項目 | 値 |
|------|-----|
| アイテムID | `mycelial_sourcelink` |
| ベースブロック | SMOKER |
| 生成方式 | 食料アイテムを右クリックで投入 |
| 生成量 | 30 Source/食料（栄養価に応じて変動） |

### アルケミカル（Alchemical）
| 項目 | 値 |
|------|-----|
| アイテムID | `alchemical_sourcelink` |
| ベースブロック | BREWING_STAND |
| 生成方式 | ポーションを消費して生成 |
| 生成量 | 40 Source/ティック |

### バイタリック（Vitalic）
| 項目 | 値 |
|------|-----|
| アイテムID | `vitalic_sourcelink` |
| ベースブロック | BARREL |
| 生成方式 | 定期生成 + 近くでMobが倒されるとボーナス |
| 生成量 | 20 Source/ティック + 50 Source/キル（半径10ブロック） |

## Sourceネットワーク

### ドミニオンワンド
Source Jar同士、またはSourcelinkとSource Jarを接続するツールです。

| 項目 | 値 |
|------|-----|
| アイテムID | `dominion_wand` |
| ベースアイテム | STICK |
| 使い方 | 接続元→接続先の順に右クリック |

### 転送
- Sourcelinkは近接するSource Jarに自動でSourceを供給
- Source Jar間はドミニオンワンドで接続することで転送可能
- 転送はスケジューラーにより定期的に実行
