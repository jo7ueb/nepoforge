# Nepoforge

**Autonomous R&D Factory** — Human-directed. Agent-driven. Continuously improving.

人間が目的・制約を決め、AI が研究開発を継続的に遂行する実行基盤。品質と安全性を維持しながら、費用・時間・人間の介入を削減する。

> [!IMPORTANT]
> **開発保留中（2026-12-02）｜Phase 2: 評価・最適化**
>
> 通常の `/nfgo` 運用は停止中。本来の研究開発を優先し、当面は [OpenCode 単体運用](docs/investigate/opencode-standalone-context.md) で進める。

## 現在地

| 段階 | 状態 |
| --- | --- |
| Phase 0–1：基盤・MVP | 完了 |
| Phase 2：評価・最適化 | **ここで保留** |
| Phase 3 以降：ワークフロー拡張・自律実行 | 将来構想 |

CLI、タスク別モデル選択、並列委譲、計画検証、起動前予算ゲート、RuntimeGuard コアは実装済み。並列委譲は実証したが、制御往復による遅延と実行中の費用超過が判明した（[PR #78](https://github.com/jo7ueb/nepoforge/pull/78)、[PR #82](https://github.com/jo7ueb/nepoforge/pull/82)）。

**再開地点:** 実行中監視・異常停止の統合（[Draft PR #87](https://github.com/jo7ueb/nepoforge/pull/87)）、起動経路に依存しない制御（[#86](https://github.com/jo7ueb/nepoforge/issues/86)）。通常有料運用は [安全ゲート](ROADMAP.md#再開ゲート人間が判断) と人間の承認を満たすまで再開しない。

## 設計思想

Delegation-first / Leaf-first efficiency / Lightweight Coordinator / On-demand Intelligence / Deterministic Control / Fail closed / Human-on-the-Loop

OpenCode は暫定的な実行基盤であり、必須要件ではない。既存 OSS の再利用を含め、目的に適した手段を選ぶ。

## ドキュメント

| 文書 | 内容 |
| --- | --- |
| [ROADMAP](ROADMAP.md) | 進捗・残課題・再開条件 |
| [Architecture](docs/architecture.md) | 設計原則・実行制御 |
| [長期構想](docs/future-factory-engineering.md) | 自律型研究開発工場 |
| [導入・操作手順（保留前の記録）](https://github.com/jo7ueb/nepoforge/blob/23e3fbb38eb5cc913b053d640291c33132646c6f/README.md#インストール-ユーザー単位一度だけ) | CLI・設定・利用方法。通常運用の再開許可ではない |
| [AGENTS.md](AGENTS.md) | 開発規約 |

詳細文書の現状同期・操作手順の整理は [#96](https://github.com/jo7ueb/nepoforge/issues/96) に残す。

## ライセンス

[GPL-3.0](LICENSE)（本ツールによる生成成果物には適用しない）。
