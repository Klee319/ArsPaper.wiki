# ArsPaper Wiki

**Ars Nouveau MODの機能をバニラ+Geyser互換で再現するPaperプラグイン**

[![Paper](https://img.shields.io/badge/Paper-1.21.1+-blue)](https://papermc.io/)
[![Java](https://img.shields.io/badge/Java-21+-orange)](https://www.oracle.com/java/)

---

## 目次

### 基本ガイド
- [[はじめに|Getting-Started]] - インストールと初期設定
- [[コマンド一覧|Commands]] - 全コマンドリファレンス

### スペルシステム
- [[スペルシステム概要|Spell-System]] - Form / Effect / Augment の仕組み
- [[フォーム一覧|Spell-Forms]] - スペル発動方法（8種）
- [[エフェクト一覧|Spell-Effects]] - スペル効果（69種）
- [[オーグメント一覧|Spell-Augments]] - スペル増強（22種）
- [[スペルブック|Spellbooks]] - 魔法書のティアと使い方

### アイテム・装備
- [[カスタムアイテム一覧|Custom-Items]] - 全アイテムリスト
- [[防具システム|Armor-System]] - 3系統×3ティアの防具
- [[スレッドシステム|Thread-System]] - 防具用スレッド（16種）
- [[素材アイテム|Materials]] - 中間素材とレシピ

### ブロック・設備
- [[Sourceシステム|Source-System]] - Source Jar / Sourcelink / ネットワーク
- [[儀式システム|Ritual-System]] - Ritual Core / Pedestal / 儀式エフェクト

### その他
- [[エンチャント|Enchantments]] - カスタムエンチャント（PDCベース）
- [[マナシステム|Mana-System]] - マナの仕組みと計算
- [[GUI一覧|GUI-Reference]] - インベントリGUIの操作方法
- [[設定ファイル|Configuration]] - config.yml リファレンス

---

## 概要

ArsPaper は [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau) MODの主要機能をPaper Pluginとして再実装したプロジェクトです。

### 特徴
- **バニラ互換**: 新規アイテムIDを追加せず、PDC + CustomModelData で実現
- **Geyser対応**: Bedrock Edition プレイヤーも利用可能
- **豊富なスペル**: 8種のフォーム × 69種のエフェクト × 22種のオーグメント
- **カスタム装備**: 3系統×3ティアの防具 + 16種のスレッド強化
- **儀式システム**: 11種の儀式エフェクト
- **Sourceネットワーク**: 4種のSourcelinkによる魔力生成・貯蔵・転送

### 技術制約
| 制約 | 対応方法 |
|------|----------|
| 新規アイテムID不可 | PDC + CustomModelData |
| Geyser互換 | ArmorStand (Marker:1) ベースのブロック表示 |
| GUI | ボタン式Inventory GUI（クリックイベント） |
| カスタムエンチャント | PDCベース（Bootstrap不使用） |
