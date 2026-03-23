# 設定ファイル

## config.yml

プラグインの基本設定ファイルです。

```yaml
# マナシステム設定
mana:
  default-max: 100          # 初期最大マナ
  default-regen: 5           # 基本リジェン速度（/秒）
  regen-interval: 20         # リジェン間隔（tick）
  per-glyph-bonus: 5         # グリフアンロック1つあたりの最大マナボーナス

# Geyser互換性設定
geyser:
  disable-custom-model-data: true   # CustomModelData無効化（Bedrock向け）

# ルートテーブル設定
loot:
  enabled: true                      # ルートテーブル有効/無効
  enchant-book-chance: 0.05          # エンチャント本ドロップ率（5%）
  enchanted-golden-apple-chance: 0.01 # 金りんごドロップ率（1%）
```

## glyphs.yml

スペルコンポーネント（グリフ）の定義ファイルです。各グリフのアンロック条件、マナコスト、ティア、対応オーグメントなどが設定されています。

### 構造
```yaml
glyphs:
  break:
    tier: 1
    mana_cost: 20
    unlock_level: 5
    unlock_items:
      - DIAMOND_PICKAXE:1
    allowed_augments:
      - amplify
      - aoe
      - extract
      - fortune
```

## items.yml

アイテムレシピと儀式レシピの定義ファイルです。

### 作業台レシピ
```yaml
recipes:
  workbench:
    source_berry:
      result_item: source_berry
      result_amount: 4
      shape:
        - " A "
        - "ABA"
        - " A "
      ingredients:
        A: AMETHYST_SHARD
        B: GLOW_BERRIES
```

### 儀式レシピ
```yaml
recipes:
  ritual:
    mage_guardian_1_helmet:
      core_item: LEATHER_HELMET:1
      pedestal_items:
        - source_gem:2
        - IRON_INGOT:2
      source_cost: 500
      effect_type: thread
      result_item: mage_guardian_1_helmet
```

## materials.yml

中間素材アイテムの定義ファイルです。

## armors.yml

防具セットの定義ファイルです。3系統×3ティアの防具パラメータが設定されています。

## threads.yml

スレッドシステムの定義ファイルです。16種のスレッドパラメータが設定されています。

## 設定の再読込

```
/ars reload        # 設定ファイルを再読込
/ars reload reset  # 設定をデフォルトに初期化して再読込
```
