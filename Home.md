# ArsPaper Wiki

**Ars Nouveau MODの機能をバニラ+統合版互換で再現するPaperプラグイン**

[![Paper](https://img.shields.io/badge/Paper-1.21.1+-blue)](https://papermc.io/)
[![Java](https://img.shields.io/badge/Java-21+-orange)](https://www.oracle.com/java/)

---

## 目次

### 基本ガイド
- [[はじめに|Getting-Started]] - インストールと初期設定
- [[コマンド一覧|Commands]] - 全コマンドリファレンス
- [[GUI一覧|GUI-Reference]] - インベントリGUIの操作方法

### スペルシステム
- [[スペルシステム概要|Spell-System]] - フォーム・エフェクト・オーグメントの仕組み
- [[マナシステム|Mana-System]] - マナの仕組みと計算
- [[フォーム一覧|Spell-Forms]] - スペル発動方法（9種）
- [[エフェクト一覧|Spell-Effects]] - スペル効果（~79種）
- [[オーグメント一覧|Spell-Augments]] - スペル増強（~36種）
- [[スペルブック|Spellbooks]] - 魔法書のティアと使い方

### アイテム・装備
- [[カスタムアイテム一覧|Custom-Items]] - 全アイテムリスト
- [[防具システム|Armor-System]] - 3系統×3ティアの防具
- [[スレッドシステム|Thread-System]] - 防具用スレッド（16種）
- [[エンチャント|Enchantments]] - カスタムエンチャント
- [[素材アイテム|Materials]] - 中間素材とレシピ

### ブロック・設備
- [[ソースシステム|Source-System]] - ソースジャー・ソースリンク・ネットワーク
- [[儀式システム|Ritual-System]] - 儀式の核・台座・儀式エフェクト

### 設定
- [[設定ファイル|Configuration]] - 全設定ファイルリファレンス

---

## 概要

ArsPaper は [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau) MODの主要機能をPaper Pluginとして再実装したプロジェクトです。

### 特徴
- **バニラ互換**: 新規アイテムIDを追加せず、PDC + カスタムモデルデータ で実現
- **統合版対応**: 統合版 プレイヤーも利用可能
- **豊富なスペル**: 9種のフォーム × ~79種のエフェクト × ~36種のオーグメント
- **カスタム装備**: 3系統×3ティアの防具 + 16種のスレッド強化
- **儀式システム**: 11種の儀式エフェクト
- **ソースネットワーク**: 5種のソースリンクによる魔力生成・貯蔵・転送

### 技術制約
| 制約 | 対応方法 |
|------|----------|
| 新規アイテムID不可 | PDC + カスタムモデルデータ |
| 統合版互換 | アーマースタンド（マーカー） ベースのブロック表示 |
| GUI | ボタン式Inventory GUI（クリックイベント） |
| カスタムエンチャント | Paper レジストリAPIベース |
