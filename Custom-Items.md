# カスタムアイテム一覧

すべてのカスタムアイテムはバニラアイテムをベースに、PDC（Persistent Data Container）で識別されています。

## スペル道具

| アイテムID | ベース | 説明 |
|----------|-------|------|
| `spell_book_novice` | BOOK | 見習いの魔法書（3スロット、ティア1） |
| `spell_book_apprentice` | BOOK | 魔術師の魔術書（6スロット、ティア2） |
| `spell_book_archmage` | BOOK | 大魔導士の魔導書（10スロット、ティア3） |
| `wand_novice` | BLAZE_ROD | 見習いのワンド（1スロット、ティア1） |
| `wand_apprentice` | BLAZE_ROD | 魔術師のワンド（1スロット、ティア2） |
| `wand_archmage` | BLAZE_ROD | 大魔導士のワンド（1スロット、ティア3） |
| `dominion_wand` | STICK | ドミニオンワンド（ソース接続ツール） |

## ブロック

| アイテムID | ベース | 説明 |
|----------|-------|------|
| `scribing_table` | LECTERN | スクライビングテーブル（グリフアンロック台） |
| `source_jar` | DECORATED_POT | ソースジャー（ソース貯蔵、最大10,000） |
| `creative_source_jar` | DECORATED_POT | クリエイティブソースジャー（クリエイティブ用） |
| `ritual_core` | ENCHANTING_TABLE | 儀式の核（儀式の中心ブロック） |
| `pedestal` | BREWING_STAND | 台座（儀式の素材台座） |
| `waystone` | BEACON | ウェイストーン（テレポート先マーカー、ダイヤブロック上に設置） |

## ソースリンク

| アイテムID | ベース | 説明 |
|----------|-------|------|
| `volcanic_sourcelink` | FURNACE | ヴォルカニック（燃料消費でソース生成） |
| `mycelial_sourcelink` | SMOKER | マイセリアル（食料消費でソース生成） |
| `alchemical_sourcelink` | BREWING_STAND | アルケミカル（醸造でソース生成） |
| `vitalic_sourcelink` | BARREL | バイタリック（生命力でソース生成） |

## 消費アイテム

| アイテムID | ベース | 説明 |
|----------|-------|------|
| `source_berry` | GLOW_BERRIES | ソースベリー（マナ25即時回復） |
| `teleport_compass` | COMPASS | テレポートコンパス（ウェイストーンへテレポート） |

## 中間素材

| アイテムID | ベース | 説明 |
|----------|-------|------|
| `source_gem` | PRISMARINE_SHARD | ソースジェム |
| `source_gem_block` | PRISMARINE | ソースジェムブロック |
| `magebloom_fiber` | STRING | メイジブルームファイバー |
| `sourcestone` | STONE | ソースストーン |

## 防具

→ 詳細: [[防具システム|Armor-System]]

## スレッドアイテム

→ 詳細: [[スレッドシステム|Thread-System]]

## アイテム入手方法

- **管理コマンド**: `/ars give <itemId>` で直接入手
- **クラフトレシピ**: レシピブラウザ (`/ars recipes`) で確認
- **儀式**: 儀式の核を使用した儀式クラフト
- **ルートテーブル**: 一部アイテムはモンスタードロップに追加
