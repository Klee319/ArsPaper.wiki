# 設定ファイル

ArsPaperの動作はすべて設定ファイルで制御されます。サーバー管理者はこれらのファイルを編集することで、マナバランス、レシピ、スペル、防具、スレッドなどを自由にカスタマイズできます。

---

## 設定ファイル一覧

| ファイル | 説明 |
|---------|------|
| `config.yml` | プラグインの基本設定（マナ、統合版互換、エンチャント、モブドロップ、ルートテーブル） |
| `glyphs.yml` | グリフ（スペルコンポーネント）の定義 - ティア、マナコスト、増強上限、パラメータ、解放コスト |
| `items.yml` | アイテムレシピ（作業台・儀式）と儀式エフェクトの定義 |
| `materials.yml` | 中間素材アイテム（ソースジェム、マジックファイバー等）の定義 |
| `threads.yml` | スレッドアイテムの効果・重複設定・儀式レシピの定義 |
| `armors.yml` | カスタム防具セットの全パラメータ定義 |

すべてのファイルは `plugins/ArsPaper/` ディレクトリに生成されます。初回起動時にデフォルト値で自動作成されます。

---

## config.yml

プラグイン全体の基本動作を制御する設定ファイルです。

### 全キーリファレンス

```yaml
# ============================================================
# ArsPaper Configuration
# ============================================================

mana:
  # 初期マナ上限（装備/スレッド/エンチャント/グリフ解放で増加）
  default-max: 100

  # 初期常時マナ回復量（装備/スレッド/エンチャントで増加）
  default-regen-rate: 5

  # 回復間隔（tick単位, 20tick = 1秒）
  regen-interval-ticks: 20

  # グリフ1つ解放ごとのマナ上限ボーナス
  per-glyph-unlock-bonus: 5

geyser:
  # trueにするとCustomModelDataを設定しない
  # 統合版でアイテムが透明になる問題を回避
  # リソースパック未使用の統合版ブリッジ（Geyser等）サーバーではtrueにすること
  disable-custom-model-data: true

# カスタムエンチャント定数
# 金床でメイジ防具に適用した際のボーナス値
enchantments:
  mana-regen-per-level: [0, 1, 3, 6]    # Lv0(未使用), Lv1, Lv2, Lv3
  mana-boost-per-level: [0, 15, 30, 50]  # Lv0(未使用), Lv1, Lv2, Lv3
  max-level: 3

# モブドロップ設定
mob-drops:
  # ウォーデン討伐時に残響の欠片をドロップするか
  warden-echo-shard: false
  # ドロップ数（min-max、ドロップ増加エンチャントで追加加算）
  warden-echo-shard-min: 0
  warden-echo-shard-max: 2

loot:
  # ルートチェスト機能の有効/無効
  enabled: true

  # カスタムエンチャント本がチェストに出現する確率 (0.0〜1.0)
  enchant-book-chance: 0.05

  # エンチャント金リンゴがチェストに出現する確率 (0.0〜1.0)
  enchanted-golden-apple-chance: 0.01
```

### キー詳細

| キー | 型 | デフォルト | 説明 |
|------|-----|-----------|------|
| `mana.default-max` | int | `100` | 全プレイヤーの初期最大マナ。装備・スレッド・エンチャント・グリフ解放ボーナスが加算される |
| `mana.default-regen-rate` | int | `5` | 1回のリジェンティックで回復するマナ量 |
| `mana.regen-interval-ticks` | int | `20` | マナ回復の間隔（tick）。20 = 1秒ごとに回復 |
| `mana.per-glyph-unlock-bonus` | int | `5` | グリフを1つ解放するごとに最大マナが増加する量。50グリフ解放で+250 |
| `geyser.disable-custom-model-data` | bool | `true` | 統合版ブリッジ（Geyser等）サーバーでは `true` 推奨。リソースパック使用時は `false` に |
| `enchantments.mana-regen-per-level` | int[] | `[0,1,3,6]` | マナ再生エンチャントの各レベルのリジェン量。index=レベル |
| `enchantments.mana-boost-per-level` | int[] | `[0,15,30,50]` | マナ上昇エンチャントの各レベルの最大マナ増加量。index=レベル |
| `enchantments.max-level` | int | `3` | カスタムエンチャントの最大レベル |
| `mob-drops.warden-echo-shard` | bool | `false` | `true` でウォーデン討伐時に残響の欠片をドロップ |
| `mob-drops.warden-echo-shard-min` | int | `0` | 残響の欠片の最小ドロップ数 |
| `mob-drops.warden-echo-shard-max` | int | `2` | 残響の欠片の最大ドロップ数（ドロップ増加で追加加算） |
| `loot.enabled` | bool | `true` | `false` でルートチェストへのカスタムアイテム追加を完全無効化 |
| `loot.enchant-book-chance` | double | `0.05` | マナ再生/マナ上昇エンチャント本のチェスト出現率（5%） |
| `loot.enchanted-golden-apple-chance` | double | `0.01` | エンチャント金リンゴのチェスト出現率（1%） |

### 設定例：高マナサーバー

```yaml
mana:
  default-max: 200
  default-regen-rate: 10
  regen-interval-ticks: 10    # 0.5秒ごとに回復（高速）
  per-glyph-unlock-bonus: 10  # グリフ解放ボーナス2倍
```

### 設定例：統合版対応サーバー

```yaml
geyser:
  disable-custom-model-data: true   # 必ずtrueに

loot:
  enabled: true
  enchant-book-chance: 0.10          # 出現率を上げる
```

---

## glyphs.yml

グリフ（スペルの形態・効果・増強コンポーネント）の全パラメータを定義するファイルです。本家Ars Nouveauのソースコード準拠の設定値が含まれています。

### 基本構造

```yaml
glyphs:
  <グリフID>:
    tier: <ティア>
    mana-cost: <マナコスト>
    max-augments:          # 各増強の最大スタック数（省略=無制限）
      <増強ID>: <上限数>
    params:                # エフェクト固有の数値パラメータ（省略可）
      <パラメータ名>: <値>
    unlock-cost:           # グリフ解放条件
      level: <必要経験値レベル>
      materials:           # 必要素材
        <アイテムID>: <個数>
```

### 各フィールドの説明

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `tier` | int | はい | スペルブックのティア制限。1=見習い, 2=魔術師, 3=大魔導士 |
| `mana-cost` | int | はい | スペル発動時のマナ消費量 |
| `max-augments` | map | いいえ | 各増強の最大スタック数。未設定の増強=無制限 |
| `params` | map | いいえ | エフェクト固有の調整パラメータ（ダメージ量、持続時間等） |
| `unlock-cost.level` | int | はい | 解放に必要な経験値レベル |
| `unlock-cost.materials` | map | はい | 解放に必要な素材（素材名: 個数） |

### 増強カテゴリ一覧

| 増強ID | 日本語名 | 説明 |
|--------|---------|------|
| `amplify` | 増幅 | 効果の強度・威力を上昇させる |
| `dampen` | 減少 | 効果の強度・威力を低下させる |
| `aoe` | 幅 | 左右に範囲を広げる |
| `aoe_height` | 上下 | 上下に範囲を広げる |
| `aoe_vertical` | 範囲(全長) | 面に垂直な方向に2ブロック延長 |
| `aoe_radius` | 半径増加 | 爆発威力・召喚数・拾い範囲等を拡大する |
| `extend_time` | 延長 | 持続時間を延長する |
| `duration_down` | 短縮 | 持続時間を短縮する |
| `accelerate` | 加速 | 速度を上昇させる（投擲・軌道用） |
| `decelerate` | 減速 | 速度を低下させる（投擲・軌道用） |
| `pierce` | 貫通 | 投擲が対象を貫通する |
| `split` | 分裂 | 投擲が複数に分裂する |
| `extract` | 抽出 | シルクタッチ効果を付与する（幸運と排他） |
| `fortune` | 幸運 | ドロップ量を増加させる（抽出と排他） |
| `randomize` | 無作為 | 効果にランダム性を付与する |
| `rapid_fire` | 連射 | スペルのCTを半減する（複数積み可） |
| `delay` | 遅延 | 後続効果の発動を遅延させる（汎用） |
| `linger` | 残留 | 命中範囲に効果を持続的に再発動するエリアを生成 |
| `propagate` | 伝播 | ブロック着弾時に周辺エンティティにも効果を伝播 |

> **注意**: 増強の互換性（どのグリフにどの増強が使えるか）はソースコード内の `GlyphConfig.AUGMENT_COMPAT` で定義されています。`max-augments` はスタック上限のみを制御し、互換性自体は変更できません。

### グリフエントリの例

#### 形態（フォーム）の例 - 投擲

```yaml
glyphs:
  projectile:
    tier: 1
    mana-cost: 10
    max-augments:
      propagate: 1           # 伝播は1スタックまで
    unlock-cost:
      level: 5
      materials:
        ARROW: 16
        LAPIS_BLOCK: 1
```

#### 効果（エフェクト）の例 - ダメージ

```yaml
  harm:
    tier: 1
    mana-cost: 20
    max-augments:
      amplify: 5             # 増幅は5段まで
      dampen: 4              # 減少は4段まで
      aoe_radius: 7          # 半径増加は7段まで
      extend_time: 7         # 延長は7段まで
      duration_down: 7       # 短縮は7段まで
    params:
      base-damage: 5.0       # 基本ダメージ (HP)
      amplify-bonus: 3.0     # 増幅1段あたりのダメージ増加 (HP)
      base-poison-seconds: 5 # 基本毒持続時間 (秒)
      poison-seconds-per-duration: 3  # 延長1段あたりの毒持続延長 (秒)
    unlock-cost:
      level: 15
      materials:
        STONE_SWORD: 1
        IRON_SWORD: 1
        GOLDEN_SWORD: 1
```

#### 効果（エフェクト）の例 - ブロック破壊

```yaml
  break:
    tier: 1
    mana-cost: 20
    max-augments:
      amplify: 3    # 0=石(硬度25), 1=鉄(硬度50), 2=ダイヤ(硬度75), 3=ネザライト(硬度100)
      dampen: 1     # ON/OFFのみ（ユーティリティモード切替: 道/樹皮剥ぎ等）
      aoe: 7        # 範囲破壊
      fortune: 3    # ドロップ増（3段まで）
      extract: 1    # シルクタッチ（ON/OFFのみ）
    # params (コメントとして記述可能 - 設定すれば有効):
    #   max-hardness: 25.0          基礎破壊可能硬度上限
    #   hardness-per-amplify: 25.0  増幅1段ごとの硬度上限増加
    unlock-cost:
      level: 15
      materials:
        GOLDEN_PICKAXE: 1
        IRON_PICKAXE: 1
        STONE_PICKAXE: 1
```

### params について

`params` はエフェクトごとに異なる調整パラメータです。デフォルト値はソースコードに定義されており、`glyphs.yml` で明示的に設定することで上書きできます。

**paramsの主な用途:**

| エフェクト | パラメータ例 | 説明 |
|-----------|-------------|------|
| `harm` | `base-damage`, `amplify-bonus` | ダメージ量の調整 |
| `knockback` | `base-force`, `max-force` | 吹き飛ばし力の調整 |
| `pull` | `base-force`, `max-force`, `min-y` | 引き寄せ力の調整 |
| `break` | `max-hardness`, `hardness-per-amplify` | 破壊可能硬度の調整 |
| `ignite` | `base-fire-ticks`, `base-damage` | 炎上設定の調整 |
| `freeze` | `base-duration`, `duration-per-level` | 凍結持続の調整 |
| `light` | `base-duration-ticks` | 暗視/発光の持続調整 |
| `pickup` | `base-radius` | アイテム拾得範囲の調整 |

### 解放コストの変更例

グリフの解放難易度を下げたい場合:

```yaml
  harm:
    unlock-cost:
      level: 5           # 15 → 5 に変更（低レベルで解放可能に）
      materials:
        WOODEN_SWORD: 1  # 安い素材に変更
```

---

## items.yml

アイテムのクラフトレシピと儀式エフェクトを定義するファイルです。大きく2つのセクションに分かれます。

### ファイル構造

```yaml
# アイテムレシピ（結果がアイテム）
items:
  <アイテムID>:
    recipe:
      method: workbench | ritual
      ...

# 儀式エフェクト（結果がワールドエフェクト）
ritual_effects:
  <エフェクトID>:
    name: <表示名>
    effect-type: <エフェクトタイプ>
    ...
```

### 共通記法

| 記法 | 意味 | 例 |
|------|------|-----|
| `MATERIAL_NAME` | バニラアイテム | `DIAMOND`, `IRON_INGOT` |
| `custom:<id>` | プラグインのカスタムアイテム | `custom:source_gem`, `custom:thread_empty` |
| `x<数量>` | アイテム数量（スペース区切り） | `"AMETHYST_SHARD x3"`, `"custom:source_gem x2"` |

---

### 作業台レシピ (workbench)

#### 定型レシピ (shaped)

3x3のクラフトグリッドで形状を指定するレシピです。

```yaml
items:
  spell_book_novice:
    recipe:
      method: workbench
      type: shaped
      shape:
        - " S "      # 1段目: 空白, 鉄の剣, 空白
        - "PBA"      # 2段目: 鉄のつるはし, 本, 鉄の斧
        - " V "      # 3段目: 空白, 鉄のシャベル, 空白
      ingredients:
        S: IRON_SWORD
        P: IRON_PICKAXE
        B: BOOK
        A: IRON_AXE
        V: IRON_SHOVEL
```

| フィールド | 説明 |
|-----------|------|
| `method` | `workbench` を指定 |
| `type` | `shaped`（定型） |
| `shape` | 3行の文字列。各文字がingredientsのキーに対応。空白=空きスロット |
| `ingredients` | 文字→素材のマッピング。`custom:` プレフィックスでカスタムアイテム参照可 |
| `amount` | 結果の個数（省略時=1） |
| `result` | 結果アイテム（省略時=アイテムIDそのもの） |

#### 不定形レシピ (shapeless)

配置不問のレシピです。

```yaml
  source_berry:
    recipe:
      method: workbench
      type: shapeless
      shape: []              # 空配列を指定
      ingredients:
        A: GLOW_BERRIES
        B: AMETHYST_SHARD
      result: "custom:source_berry"
```

#### 結果の数量指定

```yaml
  pedestal:
    recipe:
      method: workbench
      type: shaped
      shape:
        - " G "
        - " S "
        - "SSS"
      ingredients:
        G: GOLD_INGOT
        S: "custom:sourcestone"
      amount: 2              # 2個生成
```

#### バニラアイテムを結果にする例

```yaml
  source_gem_from_block:
    recipe:
      method: workbench
      type: shapeless
      shape: []
      ingredients:
        B: "custom:source_gem_block"
      result: "custom:source_gem"   # カスタムアイテムを結果に
      amount: 9

  trident:
    recipe:
      method: workbench
      type: shaped
      shape:
        - " CP"
        - " AC"
        - "D  "
      ingredients:
        P: PRISMARINE_SHARD
        C: PRISMARINE_CRYSTALS
        D: DIAMOND_BLOCK
        A: COPPER_BLOCK
      result: TRIDENT              # バニラアイテムを結果に
```

---

### 儀式レシピ (ritual)

儀式の核 + 台座にアイテムを配置し、ソースを消費してクラフトします。

```yaml
  upgrade_spell_book_apprentice:
    recipe:
      method: ritual
      core-item: "custom:spell_book_novice"    # 儀式コアに置くアイテム
      pedestal-items:                           # 台座に置く素材（順不同）
        - "DIAMOND_BLOCK x1"
        - "EMERALD_BLOCK x1"
        - "LAPIS_BLOCK x1"
        - "REDSTONE_BLOCK x1"
        - "GOLD_BLOCK x1"
        - "QUARTZ_BLOCK x1"
        - "BLAZE_ROD x1"
        - "custom:source_gem_block"
      source: 1000                              # 必要ソース量
      result: "custom:spell_book_apprentice"    # 結果アイテム
```

| フィールド | 説明 |
|-----------|------|
| `method` | `ritual` を指定 |
| `core-item` | 儀式の核の上に置くアイテム。`custom:` プレフィックス対応 |
| `pedestal-items` | 台座に置く素材リスト（順不同）。`"素材名 x数量"` 記法対応 |
| `source` | 消費するソース量。近隣のソースジャーから供給 |
| `result` | 結果アイテム。省略時=`items:`セクションのキー名がカスタムアイテムIDになる |
| `result-amount` | 結果の個数（省略時=1） |

#### 一括クラフトの例

```yaml
  magebloom_fiber_bulk:
    recipe:
      method: ritual
      core-item: STRING
      pedestal-items:
        - "STRING x2"
        - "WHEAT_SEEDS x3"
        - "custom:source_gem x3"
      source: 300
      result: "custom:magebloom_fiber"
      result-amount: 3             # 3個一括生成
```

#### 防具の段階アップグレード

防具は下位ティアから順にアップグレードします。スレッド・エンチャント等は自動で引き継がれます。

```yaml
  # T1: バニラ革防具 → 見習い守護メイジ
  mage_guardian_novice_helmet:
    recipe:
      method: ritual
      core-item: LEATHER_HELMET                    # バニラ革兜
      pedestal-items:
        - "custom:source_gem x2"
        - "IRON_INGOT x4"
      source: 500
      result: "custom:mage_guardian_novice_helmet"

  # T2: 見習い → 魔術師（T1が素材になる）
  mage_guardian_apprentice_helmet:
    recipe:
      method: ritual
      core-item: "custom:mage_guardian_novice_helmet"  # T1防具
      pedestal-items:
        - "custom:source_gem x4"
        - "DIAMOND x2"
        - "IRON_BLOCK"
        - "GOLD_BLOCK"
      source: 2000
      result: "custom:mage_guardian_apprentice_helmet"

  # T3: 魔術師 → 大魔導士（T2が素材になる）
  mage_guardian_archmage_helmet:
    recipe:
      method: ritual
      core-item: "custom:mage_guardian_apprentice_helmet"  # T2防具
      pedestal-items:
        - "custom:source_gem_block x2"
        - "NETHERITE_INGOT x4"
        - "DIAMOND_BLOCK"
        - "EMERALD_BLOCK"
      source: 5000
      result: "custom:mage_guardian_archmage_helmet"
```

---

### 儀式エフェクト (ritual_effects)

アイテムを結果としない、ワールドに影響を与える儀式です。

```yaml
ritual_effects:
  <エフェクトID>:
    name: <表示名>
    effect-type: <エフェクトタイプ>
    effect-params:         # エフェクト固有のパラメータ
      <key>: <value>
    core-item: <コアアイテム>   # 省略可（省略時=任意のアイテム）
    pedestal-items:
      - <素材リスト>
    source: <必要ソース量>
```

#### エフェクトタイプ一覧

| effect-type | 説明 | effect-params |
|-------------|------|---------------|
| `weather` | 天候操作 | `mode`: `clear` / `rain` / `thunder` |
| `flight` | 一時的飛行能力 | `duration`: 持続秒数 |
| `moonfall` | 時間を夜に変更 | なし (`{}`) |
| `sunrise` | 時間を朝に変更 | なし (`{}`) |
| `repair` | 装備を修復 | なし (`{}`) |
| `animal_summon` | 動物を召喚 | `count`: 召喚数 |
| `mob_summon` | 敵モブを召喚 | `count`: 召喚数, `group`: モブグループ |
| `enchant_book` | エンチャント本を生成 | `enchantment`: エンチャントID, `level`: レベル |

#### 天候操作の例

```yaml
ritual_effects:
  weather_clear:
    name: "晴天の儀式"
    effect-type: weather
    effect-params:
      mode: clear              # clear / rain / thunder
    core-item: "SUNFLOWER"
    pedestal-items:
      - "PRISMARINE_SHARD x2"
      - "custom:source_gem x2"
    source: 500
```

#### 飛行の儀式の例

```yaml
  flight:
    name: "飛行の儀式"
    effect-type: flight
    effect-params:
      duration: 300            # 300秒 = 5分間飛行可能
    pedestal-items:
      - "FEATHER x4"
      - "PHANTOM_MEMBRANE x2"
      - "custom:source_gem x2"
    source: 2000
```

> `core-item` を省略すると、任意のアイテムをコアに置いて発動できます。

#### モブ召喚の例

```yaml
  mob_summon:
    name: "敵モブ召喚の儀式"
    effect-type: mob_summon
    effect-params:
      count: 8                 # 8体召喚
      group: default           # default / raid / nether / variant
    pedestal-items:
      - "ROTTEN_FLESH x2"
      - "BONE x2"
      - "custom:source_gem x2"
    source: 800
```

| group値 | 召喚されるモブ |
|---------|---------------|
| `default` | ゾンビ、スケルトン、クリーパー等の通常モブ |
| `raid` | ヴィンディケーター、ピリジャー、ヴェックス等 |
| `nether` | ブレイズ、ガスト、ウィザースケルトン等 |
| `variant` | ストレイ、ハスク、ドラウンド等 |

#### エンチャント本の例

```yaml
  enchant_book_mana_regen_3:
    name: "マナ再生III 儀式レシピ"
    effect-type: enchant_book
    effect-params:
      enchantment: mana_regen  # mana_regen / mana_boost / share
      level: 3
    core-item: BOOK
    pedestal-items:
      - "custom:source_gem x4"
      - "GHAST_TEAR x2"
      - "NETHER_STAR"
    source: 2000
```

| enchantment値 | 説明 |
|---------------|------|
| `mana_regen` | マナ再生エンチャント（マナ回復速度上昇） |
| `mana_boost` | マナ上昇エンチャント（最大マナ増加） |
| `share` | 共有エンチャント |
| `soulbound` | 回生エンチャント（耐久値0で消費→全回復） |

---

## materials.yml

中間素材アイテムの定義ファイルです。儀式で作成する基盤素材のベースマテリアル・表示情報・レシピを管理します。

### 構造

```yaml
materials:
  <素材ID>:
    base_material: <バニラマテリアル>
    custom_model_data: <CustomModelData値>
    display_name: "<表示名>"
    name_color: "<色コード>"
    lore:
      - "<説明文>"
    recipe:                    # 省略可（レシピなし=giveコマンドのみ）
      method: ritual
      core-item: <コアアイテム>
      pedestal-items:
        - "<素材 x数量>"
      source: <必要ソース量>
```

### 各フィールドの説明

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `base_material` | Material | はい | バニラアイテムの種類（`PRISMARINE_SHARD`, `STRING` 等） |
| `custom_model_data` | int | はい | リソースパック用のカスタムモデルデータ値 |
| `display_name` | string | はい | ゲーム内表示名 |
| `name_color` | string | はい | 名前の色。`&0`-`&f` のMinecraft色コード |
| `lore` | list | いいえ | アイテム説明文のリスト。`&` 色コード対応 |
| `recipe` | map | いいえ | 儀式レシピ定義。省略するとクラフト不可 |

### 完全な例

```yaml
materials:

  # ソースジェム - 魔力を帯びた結晶
  source_gem:
    base_material: PRISMARINE_SHARD
    custom_model_data: 100011
    display_name: "ソースジェム"
    name_color: "&b"
    lore:
      - "&7魔力を帯びた結晶"
    recipe:
      method: ritual
      core-item: AMETHYST_SHARD
      pedestal-items:
        - "AMETHYST_SHARD x3"
        - "LAPIS_LAZULI x2"
      source: 200

  # ソースジェムブロック - レシピなし（作業台/儀式で別途定義）
  source_gem_block:
    base_material: PRISMARINE
    custom_model_data: 100012
    display_name: "ソースジェムブロック"
    name_color: "&b"
    lore:
      - "&7ソースジェム9個分の結晶塊"

  # マジックファイバー - 魔力を帯びた繊維
  magebloom_fiber:
    base_material: STRING
    custom_model_data: 100021
    display_name: "マジックファイバー"
    name_color: "&d"
    lore:
      - "&7魔力を帯びた繊維"
    recipe:
      method: ritual
      core-item: STRING
      pedestal-items:
        - "WHEAT_SEEDS"
        - "custom:source_gem"
      source: 100

  # ソースストーン - 魔力を帯びた石
  sourcestone:
    base_material: STONE
    custom_model_data: 100031
    display_name: "ソースストーン"
    name_color: "&3"
    lore:
      - "&7魔力を帯びた石"
```

### カスタム素材の追加方法

新しい中間素材を追加するには:

1. ユニークな素材IDをキーとして追加
2. `base_material` に適切なバニラアイテムを指定
3. `custom_model_data` に他と重複しない値を設定
4. 必要に応じて `recipe` で儀式レシピを定義
5. `/ars reload` で再読込

---

## threads.yml

スレッドアイテムの効果・重複設定・儀式レシピを一元管理するファイルです。

### 構造

```yaml
threads:
  <スレッドID>:
    display_name: "<表示名>"

    # 効果パラメータ（スレッドタイプに応じて設定、省略可）
    regen-bonus: <値>          # マナ回復速度ボーナス (/tick)
    mana-bonus: <値>           # 最大マナボーナス
    recovery: <値>             # マナ回復量（被弾/攻撃時）
    cost-reduction: <値>       # スペルコスト軽減率 (%)
    slots: <値>                # バックパックスロット数

    # 重複設定
    stackable: true | false    # 同じ防具に複数セット可能か（省略=false）
    max: <上限数>              # stackable: true の場合の上限（省略=無制限）

    # 儀式レシピ
    recipe:
      core-item: <コアアイテム>
      pedestal-items:
        - "<素材 x数量>"
      source: <必要ソース量>
```

### 各フィールドの説明

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `display_name` | string | はい | ゲーム内での表示名 |
| `regen-bonus` | double | いいえ | マナ回復速度のボーナス値（1tickあたり） |
| `mana-bonus` | int | いいえ | 最大マナの増加量 |
| `recovery` | int | いいえ | 被弾/攻撃時のマナ回復量 |
| `cost-reduction` | int | いいえ | スペルコスト軽減率（%）。全装備合計100%上限 |
| `slots` | int | いいえ | バックパックのスロット数 |
| `stackable` | bool | いいえ | `true` で同じ防具に複数セット可能。省略=`false` |
| `max` | int | いいえ | `stackable: true` 時の1防具あたり上限。省略=無制限 |
| `recipe` | map | いいえ | 儀式レシピ。省略するとクラフト不可 |

### 重複 (stackable) について

- `stackable: true` + `max: 2` -- 1つの防具に同じスレッドを最大2個まで装着可能
- `stackable: false` または省略 -- 1つの防具に1つまで
- 飛行・耐火・暗視など仕様上重複が無意味なスレッドは `stackable` を設定しません（常に1つまで）

### スレッド一覧と完全な例

#### 空スレッド（基本素材）

```yaml
threads:
  empty:
    display_name: "空のスレッド"
    recipe:
      core-item: WHITE_WOOL
      pedestal-items:
        - "custom:magebloom_fiber"
        - "custom:source_gem"
      source: 200
```

#### 重複可能スレッド

```yaml
  # マナ回復速度上昇
  mana_regen:
    display_name: "マナ回復速度上昇のスレッド"
    regen-bonus: 2           # +2/tick のマナ回復
    stackable: true
    max: 2                   # 1防具に最大2個
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - GHAST_TEAR
        - GHAST_TEAR
        - "custom:source_gem"
        - "custom:source_gem"
        - "custom:magebloom_fiber"
        - "custom:magebloom_fiber"
      source: 1000

  # 最大マナ上昇
  mana_boost:
    display_name: "最大マナ上昇のスレッド"
    mana-bonus: 20           # +20 最大マナ
    stackable: true
    max: 2
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - DIAMOND_BLOCK
        - DIAMOND_BLOCK
        - "custom:source_gem"
        - "custom:source_gem"
        - "custom:magebloom_fiber"
        - "custom:magebloom_fiber"
      source: 1600

  # 体力増強
  health_boost:
    display_name: "体力増強のスレッド"
    stackable: true
    max: 2
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - GOLDEN_APPLE
        - GOLDEN_APPLE
        - NETHERITE_INGOT
        - "custom:source_gem"
        - "custom:source_gem"
      source: 1600

  # 被弾マナ回復
  hit_mana_recovery:
    display_name: "被弾マナ回復のスレッド"
    recovery: 8              # 被弾時+8マナ回復
    stackable: true
    max: 8
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - SHIELD
        - "custom:source_gem"
        - "custom:source_gem"
        - "custom:magebloom_fiber"
      source: 1200

  # 攻撃マナ回復
  damage_mana_recovery:
    display_name: "攻撃マナ回復のスレッド"
    recovery: 4              # 攻撃時+4マナ回復
    stackable: true
    max: 8
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - BLAZE_ROD
        - BLAZE_ROD
        - "custom:source_gem"
        - "custom:source_gem"
      source: 1200

  # 詠唱効率（コスト軽減）
  spell_cost_down:
    display_name: "詠唱効率のスレッド"
    cost-reduction: 8        # 8% コスト軽減
    stackable: true
    max: 1                   # 1防具に1個まで
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - NETHERITE_BLOCK
        - GOLD_BLOCK
        - EMERALD_BLOCK
        - "custom:source_gem"
        - "custom:source_gem"
        - "custom:source_gem"
      source: 3000

  # 収納（バックパック）
  backpack:
    display_name: "収納のスレッド"
    slots: 27                # 27スロットのバックパック
    stackable: true
    max: 2
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - CHEST
        - ENDER_CHEST
        - DIAMOND
        - "custom:source_gem"
        - "custom:source_gem"
      source: 1000
```

#### 重複不可スレッド（ポーション効果系）

```yaml
  speed:
    display_name: "迅速のスレッド"
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - SUGAR
        - SUGAR
        - RABBIT_FOOT
        - "custom:source_gem"
        - "custom:source_gem"
      source: 1200

  jump_boost:
    display_name: "跳躍のスレッド"
    recipe: ...

  night_vision:
    display_name: "暗視のスレッド"
    recipe: ...

  fire_resistance:
    display_name: "耐火のスレッド"
    recipe: ...

  dolphins_grace:
    display_name: "水中移動のスレッド"
    recipe: ...

  conduit_power:
    display_name: "コンジットのスレッド"
    recipe: ...

  hero_of_the_village:
    display_name: "英雄のスレッド"
    recipe: ...

  flight:
    display_name: "飛行のスレッド"
    recipe:
      core-item: "custom:thread_empty"
      pedestal-items:
        - FEATHER
        - FEATHER
        - PHANTOM_MEMBRANE
        - PHANTOM_MEMBRANE
        - ELYTRA
        - NETHER_STAR
        - "custom:source_gem"
        - "custom:source_gem"
      source: 6000
```

> **注意**: `cost-reduction` の合計が100%を超えると全スペルのマナ消費が最低値（1）になります。`cost-reduction` の値と `max` を慎重に設定してください。

---

## armors.yml

カスタム防具セットの全パラメータを定義するファイルです。サーバー管理者が独自の防具セットを自由に作成できます。

### 構造

```yaml
armor_sets:
  <防具セットID>:
    display_name_prefix: "<名前プレフィックス>"
    name_color: "<色コード>"
    color: "<革防具の色 #RRGGBB>"
    material: <素材タイプ>
    custom_model_data_base: <CustomModelData基準値>
    enchant_glow: <エンチャントオーラ表示>
    stats:
      mana_bonus: <最大マナ増加>
      mana_regen: <マナリジェン>
      hit_mana_recovery: <被ダメマナ回復>
      damage_mana_recovery: <与ダメマナ回復>
    thread_slots: <スレッドスロット数>
    durability: <耐久値>
    enchantable: <金床エンチャント可能か>
    defense:
      helmet: <兜の防御力>
      chestplate: <胸当ての防御力>
      leggings: <レギンスの防御力>
      boots: <ブーツの防御力>
    toughness: <防具強度>
    lore:
      - "<説明文>"
```

### 各フィールドの説明

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `display_name_prefix` | string | はい | 防具名の接頭辞。部位名（ヘルメット/チェストプレート等）は自動付加 |
| `name_color` | string | はい | アイテム名の色。`&0`-`&f` または Hex `#RRGGBB` |
| `color` | string | いいえ | 革防具の染色色（Hex `#RRGGBB`）。`material: LEATHER` 時のみ有効 |
| `material` | Material | はい | 防具の見た目素材。`LEATHER`, `IRON`, `DIAMOND`, `NETHERITE`, `CHAINMAIL`, `GOLD` |
| `custom_model_data_base` | int | はい | カスタムモデルデータ基準値。+0=helmet, +1=chestplate, +2=leggings, +3=boots |
| `enchant_glow` | bool | はい | `true` でエンチャントオーラを表示 |
| `stats.mana_bonus` | int | はい | 各部位装備時の最大マナ増加量 |
| `stats.mana_regen` | int | はい | 各部位装備時のマナリジェン増加量 |
| `stats.hit_mana_recovery` | int | はい | 被ダメージ時のマナ回復量 |
| `stats.damage_mana_recovery` | int | はい | 攻撃時のマナ回復量 |
| `thread_slots` | int | はい | 各部位のスレッドスロット数 |
| `durability` | int | はい | 防具の耐久値。`0` でバニラデフォルト |
| `enchantable` | bool | はい | `true` で金床でのエンチャント可能 |
| `defense` | map | はい | 各部位の防御力（`helmet`, `chestplate`, `leggings`, `boots`） |
| `toughness` | double | はい | 防具強度（高ダメージの軽減率に影響） |
| `lore` | list | いいえ | アイテムの説明文リスト。`&` 色コード対応 |

### 防具セットID規則

防具セットIDは `armor_sets:` 直下のキーとなります。各部位のアイテムIDは自動的に以下の形式で生成されます:

- `<セットID>_helmet`
- `<セットID>_chestplate`
- `<セットID>_leggings`
- `<セットID>_boots`

例: セットID `mage_guardian_novice` の場合
- `mage_guardian_novice_helmet`
- `mage_guardian_novice_chestplate`
- `mage_guardian_novice_leggings`
- `mage_guardian_novice_boots`

### デフォルトの防具セット

ArsPaperにはデフォルトで **3系統 x 3ティア = 9セット** の防具が定義されています。

| 系統 | 特徴 | ティアごとのセットID |
|------|------|---------------------|
| 守護 (Guardian) | 防御特化。高防御力・高防具強度 | `mage_guardian_novice` / `apprentice` / `archmage` |
| 魔導 (Arcane) | マナ/リジェン特化。高マナボーナス | `mage_arcane_novice` / `apprentice` / `archmage` |
| 魔織 (Weaver) | スレッド特化。多スレッドスロット | `mage_weaver_novice` / `apprentice` / `archmage` |

### 完全な防具セットの例

```yaml
armor_sets:

  # 守護メイジ 見習い (Guardian Novice) - 防御特化
  mage_guardian_novice:
    display_name_prefix: "見習いの守護"   # → "見習いの守護ヘルメット" 等
    name_color: "&d"                      # ライトパープル
    color: "#A0A0B0"                      # 銀灰色の革防具
    material: LEATHER
    custom_model_data_base: 200001        # helmet=200001, chest=200002, ...
    enchant_glow: false
    stats:
      mana_bonus: 5                       # 部位あたり+5マナ（4部位で+20）
      mana_regen: 1                       # 部位あたり+1リジェン（4部位で+4）
      hit_mana_recovery: 0
      damage_mana_recovery: 0
    thread_slots: 1                       # 各部位1スロット
    durability: 250
    enchantable: true
    defense:
      helmet: 2
      chestplate: 4
      leggings: 3
      boots: 2
    toughness: 0.5
    lore:
      - "&7ティア: 見習い"
      - "&7タイプ: 守護"
      - "&bマナボーナス: +5"
      - "&aマナリジェネ: +1"
      - "&3スレッドスロット: 1"

  # 大魔導士の魔導メイジ (Arcane Archmage) - マナ特化の最上位
  mage_arcane_archmage:
    display_name_prefix: "大魔導士の魔導"
    name_color: "&6"                      # ゴールド
    color: "#6B3FA0"                      # 濃紫の革防具
    material: LEATHER
    custom_model_data_base: 200051
    enchant_glow: false
    stats:
      mana_bonus: 50                      # 部位あたり+50マナ（4部位で+200）
      mana_regen: 8                       # 部位あたり+8リジェン（4部位で+32）
      hit_mana_recovery: 0
      damage_mana_recovery: 0
    thread_slots: 3
    durability: 550
    enchantable: true
    defense:
      helmet: 3
      chestplate: 6
      leggings: 5
      boots: 3
    toughness: 1.0
    lore:
      - "&7ティア: 大魔導士"
      - "&7タイプ: 魔導"
      - "&bマナボーナス: +50"
      - "&aマナリジェン: +8"
      - "&3スレッドスロット: 3"

  # 大魔導士の魔織メイジ (Weaver Archmage) - スレッド特化の最上位
  mage_weaver_archmage:
    display_name_prefix: "大魔導士の魔織"
    name_color: "&6"
    color: "#2ECC71"                      # エメラルドグリーンの革防具
    material: LEATHER
    custom_model_data_base: 200081
    enchant_glow: false
    stats:
      mana_bonus: 30
      mana_regen: 5
      hit_mana_recovery: 0
      damage_mana_recovery: 0
    thread_slots: 5                       # 5スロット（最多）
    durability: 550
    enchantable: true
    defense:
      helmet: 2
      chestplate: 5
      leggings: 4
      boots: 2
    toughness: 0.5
    lore:
      - "&7ティア: 大魔導士"
      - "&7タイプ: 魔織"
      - "&bマナボーナス: +30"
      - "&aマナリジェネ: +5"
      - "&3スレッドスロット: 5"
```

### 新しい防具セットの追加方法

1. `armor_sets:` に新しいキーを追加
2. 全フィールドを設定（上記の例を参考に）
3. `custom_model_data_base` は既存セットと重複しないよう注意
4. `items.yml` に対応する儀式レシピを追加
5. `/ars reload` で再読込

**カスタム防具セット追加の例:**

```yaml
  # 戦闘メイジ (Battle) - 攻撃特化の独自セット
  mage_battle_master:
    display_name_prefix: "戦闘マスターの"
    name_color: "&c"
    color: "#CC0000"
    material: LEATHER
    custom_model_data_base: 200100
    enchant_glow: true
    stats:
      mana_bonus: 10
      mana_regen: 2
      hit_mana_recovery: 5       # 被弾でマナ回復
      damage_mana_recovery: 10   # 攻撃でマナ大量回復
    thread_slots: 2
    durability: 400
    enchantable: true
    defense:
      helmet: 3
      chestplate: 7
      leggings: 5
      boots: 3
    toughness: 2.0
    lore:
      - "&7タイプ: 戦闘"
      - "&cマナボーナス: +10"
      - "&e被弾回復: +5"
      - "&6攻撃回復: +10"
      - "&3スレッドスロット: 2"
```

### 系統比較表（デフォルト/大魔導士ティア）

| 属性 | 守護 (Guardian) | 魔導 (Arcane) | 魔織 (Weaver) |
|------|----------------|---------------|---------------|
| マナボーナス | 25 | **50** | 30 |
| マナリジェン | 5 | **8** | 5 |
| スレッドスロット | 3 | 3 | **5** |
| 防御力合計 | **23** | 17 | 13 |
| 防具強度 | **3.0** | 1.0 | 0.5 |
| 耐久値 | 550 | 550 | 550 |

---

## 設定の再読込

設定ファイルを編集した後、サーバーを再起動せずに反映できます。

### コマンド

```
/ars reload
```

- すべての設定ファイル（config.yml, glyphs.yml, items.yml, materials.yml, threads.yml, armors.yml）を再読込します
- レシピの追加・変更・削除が即座に反映されます
- 管理者権限（OP）が必要です

```
/ars reload reset
```

- すべての設定ファイルをデフォルト値に初期化してから再読込します
- **既存の設定変更はすべて失われます** -- 実行前にバックアップを推奨します
- プラグインのアップデート後に新しいデフォルト設定を適用したい場合に使用します

### 注意事項

- 既にプレイヤーが所持しているアイテムのステータスは、再読込しても即座には変更されません。防具のステータスは装備し直すと新しい値が反映されます。
- YAML構文エラーがあるファイルは読み込まれず、エラーメッセージがコンソールに出力されます。編集後は構文チェックを推奨します。
- `items.yml` のレシピ変更は即座に反映されますが、既に完了したクラフトには影響しません。
