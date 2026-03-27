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

#### 燃料価値テーブル

| カテゴリ | アイテム | Source/個 |
|---------|---------|----------|
| 低価値 | STICK, BAMBOO, WHITE_CARPET | 10 |
| やや低 | 木材ハーフブロック各種（OAK_SLAB等） | 15 |
| 中価値 | 板材各種（OAK_PLANKS等）, 原木各種（OAK_LOG等） | 20 |
| 中やや上 | CHARCOAL | 25 |
| 高価値 | COAL, DRIED_KELP_BLOCK | 30 |
| 非常に高い | BLAZE_ROD, COAL_BLOCK | 40 |
| 最高 | LAVA_BUCKET | 50 |

### マイセリアル（Mycelial）
| 項目 | 値 |
|------|-----|
| アイテムID | `mycelial_sourcelink` |
| ベースブロック | SMOKER |
| 生成方式 | 食料アイテムを右クリックで投入 |

#### 食料価値テーブル

| カテゴリ | アイテム | Source/個 |
|---------|---------|----------|
| 低価値 | COOKIE, DRIED_KELP, MELON_SLICE, SWEET_BERRIES, GLOW_BERRIES, POISONOUS_POTATO, TROPICAL_FISH | 10 |
| やや低 | APPLE, BEETROOT, CARROT, POTATO, BAKED_POTATO, SPIDER_EYE, COD, SALMON, CHICKEN, MUTTON, RABBIT | 15 |
| 中価値 | BREAD, COOKED_COD, COOKED_SALMON, MUSHROOM_STEW, BEETROOT_SOUP, SUSPICIOUS_STEW, PORKCHOP, BEEF | 20 |
| やや高 | COOKED_CHICKEN, COOKED_MUTTON, COOKED_RABBIT | 25 |
| 高価値 | COOKED_PORKCHOP, PUMPKIN_PIE | 30 |
| 非常に高い | COOKED_BEEF, RABBIT_STEW | 35 |
| 特殊（高） | GOLDEN_APPLE | 40 |
| 最高 | GOLDEN_CARROT, ENCHANTED_GOLDEN_APPLE | 50 |

### アルケミカル（Alchemical）
| 項目 | 値 |
|------|-----|
| アイテムID | `alchemical_sourcelink` |
| ベースブロック | BLAST_FURNACE（溶鉱炉） |
| 生成方式 | 醸造・錬金素材を右クリックで投入 |

#### 錬金素材価値テーブル

| カテゴリ | アイテム | Source/個 |
|---------|---------|----------|
| 低価値 | GLASS_BOTTLE, SUGAR, GUNPOWDER, REDSTONE, GLOWSTONE_DUST, SPIDER_EYE | 10 |
| 中価値 | NETHER_WART, FERMENTED_SPIDER_EYE, GLISTERING_MELON_SLICE, GOLDEN_CARROT, PUFFERFISH, MAGMA_CREAM | 20 |
| ポーション | POTION | 25 |
| やや高 | BLAZE_POWDER, RABBIT_FOOT, PHANTOM_MEMBRANE, TURTLE_HELMET, SPLASH_POTION | 30 |
| ポーション（残留） | LINGERING_POTION | 35 |
| 高価値 | GHAST_TEAR, EXPERIENCE_BOTTLE | 40 |
| 最高 | DRAGON_BREATH | 50 |

### バイタリック（Vitalic）
| 項目 | 値 |
|------|-----|
| アイテムID | `vitalic_sourcelink` |
| ベースブロック | BARREL |
| 生成方式 | 定期生成 + 近くでMobが倒されるとボーナス |
| 生成量 | 20 Source/ティック + 50 Source/キル（半径10ブロック） |

## ホッパー連携

燃料ベースのSourcelink（Volcanic, Mycelial, Alchemical）はホッパーからのアイテム自動投入に対応しています。

- Sourcelinkの上にホッパーを設置すると、アイテムが自動的にSourceに変換されます
- 変換レートは右クリック投入と同一です
- 対応していないアイテムはホッパーからの搬入がブロックされます（ホッパー内に残ります）
- 大量の燃料を自動供給する仕組みとして活用できます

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
