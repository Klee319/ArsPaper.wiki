# スレッドシステム

防具に装着してカスタマイズするモジュラー強化システムです。全16種。

## 操作方法

1. 防具を手に持つ
2. **スニーク+右クリック** でスレッドGUIを開く
3. スレッドをスロットに装着/取り外し

## スロット数

防具の系統とティアによってスロット数が異なります：

| 系統 | T1 | T2 | T3 |
|------|----|----|-----|
| 守護（Guardian） | 1 | 2 | 3 |
| 魔導（Arcane） | 1 | 2 | 3 |
| 魔織（Weaver） | 3 | 4 | 5 |

## ベーススレッド

### 空のスレッド (empty)

全ての効果付きスレッドの基礎素材です。

**儀式レシピ**:
- **コアアイテム**: 白色の羊毛 (WHITE_WOOL) x1
- **ペデスタル**:
  - マジックファイバー (custom:magebloom_fiber) x1
  - ソースジェム (custom:source_gem) x1
- **Source消費**: 200

**一括儀式レシピ** (x3):
- **コアアイテム**: 白色の羊毛 (WHITE_WOOL) x1
- **ペデスタル**:
  - 白色の羊毛 (WHITE_WOOL) x2
  - マジックファイバー (custom:magebloom_fiber) x3
  - ソースジェム (custom:source_gem) x3
- **Source消費**: 600
- **結果**: 空のスレッド x3

---

## スタック可能なスレッド

同一防具に複数セット可能です（最大数あり）。

### マナ回復速度上昇のスレッド (mana_regen)

- **効果**: +2 マナリジェン/tick
- **最大スタック**: 2

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - ガストの涙 (GHAST_TEAR) x2
  - ソースジェム (custom:source_gem) x2
  - マジックファイバー (custom:magebloom_fiber) x2
- **Source消費**: 1,000

---

### 最大マナ上昇のスレッド (mana_boost)

- **効果**: +20 最大マナ
- **最大スタック**: 2

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - ダイヤモンドブロック (DIAMOND_BLOCK) x2
  - ソースジェム (custom:source_gem) x2
  - マジックファイバー (custom:magebloom_fiber) x2
- **Source消費**: 1,600

---

### 体力増強のスレッド (health_boost)

- **効果**: 最大HP増加
- **最大スタック**: 2

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - 金のリンゴ (GOLDEN_APPLE) x2
  - ネザライトインゴット (NETHERITE_INGOT) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,600

---

### 被弾マナ回復のスレッド (hit_mana_recovery)

- **効果**: 被ダメージ時 +8 マナ回復
- **最大スタック**: 8

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - 盾 (SHIELD) x1
  - ソースジェム (custom:source_gem) x2
  - マジックファイバー (custom:magebloom_fiber) x1
- **Source消費**: 1,200

---

### 攻撃マナ回復のスレッド (damage_mana_recovery)

- **効果**: 与ダメージ時 +4 マナ回復
- **最大スタック**: 8

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - ブレイズロッド (BLAZE_ROD) x2
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,200

---

### 詠唱効率のスレッド (spell_cost_down)

- **効果**: スペルコスト -8%
- **最大スタック**: 1
- ※ 全装備合計で100%を超えないよう内部制限あり

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - ネザライトブロック (NETHERITE_BLOCK) x1
  - 金ブロック (GOLD_BLOCK) x1
  - エメラルドブロック (EMERALD_BLOCK) x1
  - ソースジェム (custom:source_gem) x3
- **Source消費**: 3,000

---

### 収納のスレッド (backpack)

- **効果**: 27スロットの追加インベントリ
- **最大スタック**: 2

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - チェスト (CHEST) x1
  - エンダーチェスト (ENDER_CHEST) x1
  - ダイヤモンド (DIAMOND) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,000

---

## 非スタック（1個のみ）

仕様上1つで十分な効果のスレッドです。

### 迅速のスレッド (speed)

- **効果**: 移動速度上昇

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - 砂糖 (SUGAR) x2
  - ウサギの足 (RABBIT_FOOT) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,200

---

### 跳躍のスレッド (jump_boost)

- **効果**: ジャンプ力上昇

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - ウサギの足 (RABBIT_FOOT) x2
  - スライムボール (SLIME_BALL) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,200

---

### 暗視のスレッド (night_vision)

- **効果**: 暗視効果

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - 金のニンジン (GOLDEN_CARROT) x2
  - グロウストーンダスト (GLOWSTONE_DUST) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,200

---

### 耐火のスレッド (fire_resistance)

- **効果**: 火炎耐性

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - マグマクリーム (MAGMA_CREAM) x2
  - ブレイズパウダー (BLAZE_POWDER) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,600

---

### 水中移動のスレッド (dolphins_grace)

- **効果**: イルカの恵み

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - フグ (PUFFERFISH) x2
  - シーランタン (SEA_LANTERN) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,200

---

### コンジットのスレッド (conduit_power)

- **効果**: コンジットパワー

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - オウムガイの殻 (NAUTILUS_SHELL) x2
  - 海の中心 (HEART_OF_THE_SEA) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 2,000

---

### 英雄のスレッド (hero_of_the_village)

- **効果**: 村の英雄効果

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - エメラルドブロック (EMERALD_BLOCK) x3
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 1,600

---

### 飛行のスレッド (flight)

- **効果**: クリエイティブ飛行（空中時のみ有効）

**儀式レシピ**:
- **コアアイテム**: 空のスレッド (custom:thread_empty) x1
- **ペデスタル**:
  - 羽根 (FEATHER) x2
  - ファントムの皮膜 (PHANTOM_MEMBRANE) x2
  - エリトラ (ELYTRA) x1
  - ネザースター (NETHER_STAR) x1
  - ソースジェム (custom:source_gem) x2
- **Source消費**: 6,000

---

## 入手方法

スレッドは **儀式** で作成します：

1. リチュアルコアにコアアイテムを配置
2. ペデスタルに対応する素材を配置
3. 儀式を発動

→ 儀式の詳細: [[儀式システム|Ritual-System]]
