# ソースシステム

ソースはArsPaperの魔力エネルギーです。儀式やソースリンクの燃料として使用されます。

## ソースジャー

魔力を貯蔵するブロックです。

| 項目 | 値 |
|------|-----|
| アイテムID | `source_jar` |
| ベースブロック | DECORATED_POT（壺） |
| 最大容量 | 10,000 ソース |
| 設置 | 右クリックで設置、スニークで回収 |

### クリエイティブソースジャー
- アイテムID: `creative_source_jar`
- 無限にソースを供給するクリエイティブ専用ジャー

## ソースリンク

自動的にソースを生成し、近接するソースジャーに供給する装置です。

### ヴォルカニック（Volcanic）
| 項目 | 値 |
|------|-----|
| アイテムID | `volcanic_sourcelink` |
| ベースブロック | FURNACE |
| 生成方式 | 燃焼可能アイテムを右クリックで投入 |

#### 燃料価値テーブル

石炭=5を基準としたソース変換量です。

| カテゴリ | アイテム | ソース/個 |
|---------|---------|----------|
| 最低 | STICK, BAMBOO, WHITE_CARPET, 木材ハーフブロック各種, 板材各種 | 1 |
| やや低 | 原木各種（OAK_LOG等） | 3 |
| 基準 | COAL, CHARCOAL | 5 |
| 高価値 | BLAZE_ROD, DRIED_KELP_BLOCK | 10 |
| 非常に高い | COAL_BLOCK | 45 |
| 最高 | LAVA_BUCKET | 100 |

### マイセリアル（Mycelial）
| 項目 | 値 |
|------|-----|
| アイテムID | `mycelial_sourcelink` |
| ベースブロック | SMOKER |
| 生成方式 | 食料アイテムを右クリックで投入 |

#### 食料価値テーブル

| カテゴリ | アイテム | ソース/個 |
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

| カテゴリ | アイテム | ソース/個 |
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
| 生成量 | 5 ソース/ティック + 15 ソース/キル（半径10ブロック） |

### ボタニカル（Botanical）
| 項目 | 値 |
|------|-----|
| アイテムID | `botanical_sourcelink` |
| ベースブロック | BEEHIVE（ハチの巣箱） |
| 生成方式 | 近くで作物・植物が成長するとソースを生成（燃料不要） |
| 生成量 | 5 ソース/成長イベント |
| 検知範囲 | 半径10ブロック |

ボタニカルソースリンクは完全イベント駆動型です。燃料の投入は不要で、検知範囲内の作物（小麦、ニンジン、ジャガイモ等）や植物が成長するたびに自動的にソースが生成されます。畑に隣接して設置するだけで継続的にソースを供給します。

## ホッパー連携

燃料ベースのソースリンク（Volcanic, Mycelial, Alchemical）はホッパーからのアイテム自動投入に対応しています。

- ソースリンクの上にホッパーを設置すると、アイテムが自動的にソースに変換されます
- 変換レートは右クリック投入と同一です
- 対応していないアイテムはホッパーからの搬入がブロックされます（ホッパー内に残ります）
- 大量の燃料を自動供給する仕組みとして活用できます

## ソースネットワーク

### ドミニオンワンド
ソースジャー同士、またはソースリンクとソースジャーを接続するツールです。

| 項目 | 値 |
|------|-----|
| アイテムID | `dominion_wand` |
| ベースアイテム | STICK |
| 使い方 | 接続元→接続先の順に右クリック |

### 転送
- ソースリンクは近接するソースジャーに自動でソースを供給
- ソースジャー間はドミニオンワンドで接続することで転送可能
- 転送はスケジューラーにより定期的に実行
