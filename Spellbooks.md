# スペルブック

スペルを格納し発動するためのアイテムです。3ティアのスペルブックと3ティアのワンドがあります。

## スペルブック

| ティア | 名前 | アイテムID | スロット数 | 使用可能ティア | 色 |
|--------|------|----------|----------|-------------|------|
| 1 | 見習いの魔法書 | `spell_book_novice` | 3 | ティア1 | 薄紫 |
| 2 | 魔術師の魔術書 | `spell_book_apprentice` | 6 | ティア1〜2 | 濃紫 |
| 3 | 大魔導士の魔導書 | `spell_book_archmage` | 10 | ティア1〜3 | 金 |

### 操作方法

| 操作 | 動作 |
|------|------|
| 右クリック | 選択中スロットのスペルを発動 |
| スニーク+右クリック | スロット切替 |
| スニーク+左クリック | スペルクラフトGUIを開く |

### スペルブックのレシピ

#### 見習いの魔法書 (spell_book_novice)

**作業台レシピ** (定形):
```
  S
P B A
  V
```
- S = 鉄の剣 (IRON_SWORD)
- P = 鉄のツルハシ (IRON_PICKAXE)
- B = 本 (BOOK)
- A = 鉄の斧 (IRON_AXE)
- V = 鉄のシャベル (IRON_SHOVEL)

#### 魔術師の魔術書 (spell_book_apprentice)

**儀式レシピ** (見習いの魔法書からアップグレード):
- **コアアイテム**: 見習いの魔法書 (custom:spell_book_novice) x1
- **ペデスタル**:
  - ダイヤモンドブロック (DIAMOND_BLOCK) x1
  - エメラルドブロック (EMERALD_BLOCK) x1
  - ラピスブロック (LAPIS_BLOCK) x1
  - レッドストーンブロック (REDSTONE_BLOCK) x1
  - 金ブロック (GOLD_BLOCK) x1
  - クォーツブロック (QUARTZ_BLOCK) x1
  - ブレイズロッド (BLAZE_ROD) x1
  - ソースジェムブロック (custom:source_gem_block) x1
- **Source消費**: 1,000

#### 大魔導士の魔導書 (spell_book_archmage)

**儀式レシピ** (魔術師の魔術書からアップグレード):
- **コアアイテム**: 魔術師の魔術書 (custom:spell_book_apprentice) x1
- **ペデスタル**:
  - ネザースター (NETHER_STAR) x1
  - ネザライトブロック (NETHERITE_BLOCK) x1
  - 泣く黒曜石 (CRYING_OBSIDIAN) x1
  - エコーの欠片 (ECHO_SHARD) x1
  - エンドクリスタル (END_CRYSTAL) x1
  - エンダーアイ (ENDER_EYE) x1
  - 不死のトーテム (TOTEM_OF_UNDYING) x1
  - ソースジェムブロック (custom:source_gem_block) x1
- **Source消費**: 5,000

---

## スペルワンド

| ティア | 名前 | アイテムID | スロット数 | 使用可能ティア |
|--------|------|----------|----------|-------------|
| 1 | 見習いのワンド | `wand_novice` | 1 | ティア1 |
| 2 | 魔術師のワンド | `wand_apprentice` | 1 | ティア1〜2 |
| 3 | 大魔導士のワンド | `wand_archmage` | 1 | ティア1〜3 |

### 操作方法

| 操作 | 動作 |
|------|------|
| 右クリック | スペルを発動 |
| スニーク+右クリック | スペルクラフトGUIを開く |

> ワンドのレシピはitems.ymlに未定義です。`/ars give` コマンドで入手できます。

---

## その他のツール

### 刻印台 (scribing_table)

グリフをアンロックするための台です。

**作業台レシピ** (定形):
```
L G L
  B
  B
```
- L = ラピスラズリ (LAPIS_LAZULI)
- G = ソースジェム (custom:source_gem)
- B = 本棚 (BOOKSHELF)

### ドミニオンワンド (dominion_wand)

Sourceネットワークの接続に使用するツールです。

**作業台レシピ** (定形):
```
    G
  S
S
```
- G = 金インゴット (GOLD_INGOT)
- S = 棒 (STICK)

---

## スペルバインド

スペルを任意のアイテムにバインドすることもできます。

```
/ars spell bind <スロット番号>
```

手持ちアイテムにスペルをバインドし、右クリックで発動可能にします。

## ベースアイテム

- スペルブック: BOOK（バニラの本）
- スペルワンド: BLAZE_ROD（ブレイズロッド）
