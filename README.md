# Nepoforge

**Autonomous R&D Factory** — Human-directed. Agent-driven. Continuously improving.

人間が目的・制約・予算を決め、AI が調査・設計・実装・実験・検証を遂行する研究開発基盤。品質と安全性を維持しながら、成果物あたりの費用・時間・人間の介入を減らす。将来は複数の研究開発プロジェクトを承認範囲内で継続運転することを目指す。

> [!IMPORTANT]
> **開発保留中（2026-12-02）｜Phase 2: 評価・最適化**
>
> 実行中の費用制御と委譲効率に課題があり、通常の `/nfgo` 運用は停止中。本来の研究開発を優先し、当面は [OpenCode 単体運用](docs/investigate/opencode-standalone-context.md) で進める。

## 現在地

| Phase | 到達点 |
| --- | --- |
| 0 — 基盤整備 | 完了 |
| 1 — MVP | 基本エージェント・指定 Issue の実行を実装 |
| **2 — 評価・最適化** | **CLI・タスク別モデル選択・並列委譲・予算制御を実装。実運用の安全性・効率が未達** |
| 3 — ワークフロー拡張 | 未着手 |
| 4 以降 — 自律実行・研究開発工場 | 将来構想（[#37](https://github.com/jo7ueb/nepoforge/issues/37)） |

### 機能と検証状況

| 機能 | 到達点・制約 |
| --- | --- |
| 導入・管理 | ユーザー単位の CLI、5 職種のエージェント、プロファイル切替、権限制御、設定検証・CI を実装 |
| タスク実行 | TaskSpec / TaskResult に基づく分解・並列委譲、タスク別モデル選択、依存・編集競合・受入判定を実装。分解品質は課題（#49/#52/#53） |
| 費用管理 | 起動前予算予約、並列バッチ判定、事後の費用・時間報告を実装（#12/#15）。実支出の上限保証ではない |
| 実行中の安全制御 | Python RuntimeGuard コア・事故 fixture はマージ済み（[#85](https://github.com/jo7ueb/nepoforge/pull/85)）。OpenCode 監視 PoC は [Draft #87](https://github.com/jo7ueb/nepoforge/pull/87)、実行経路・報告との統合は未達 |
| 効率改善 | 軽量 Coordinator・制御往復・コンテキスト削減の効果は未検証（#79/#92）。単体運用の暫定手順は整備済み（#90） |

### 実証結果

| 実測 | 判明したこと |
| --- | --- |
| [PR #78](https://github.com/jo7ueb/nepoforge/pull/78)：26 委譲・最大4並列、承認後16分29秒（目標3分） | 並列化だけでは不十分。LLM の制御往復、コンテキスト消費、手戻りを減らす必要がある |
| [PR #82](https://github.com/jo7ueb/nepoforge/pull/82)：単一タスクの予約1.39円に対し推定148.73円、edit 失敗139回 | 起動前ゲートだけでは異常支出を防げない。実行中の監視・停止が必要（請求実額ではなく推定） |

**再開地点:** #12/#15/#61 の実行中観測・予算停止・異常検出を #87 と統合し、#84 の残余損失・迂回耐性、[#86](https://github.com/jo7ueb/nepoforge/issues/86) の起動経路非依存の制御を確認する。通常有料運用は [安全ゲート](ROADMAP.md#再開ゲート人間が判断) と人間の承認を満たすまで再開しない。3分目標や完全自律化は研究開発を続ける前提にしない。

## アーキテクチャと設計思想

```text
人間（目的・制約・承認）
  └─ Coordinator（計画・委譲・統合）
      ├─ explore / expert   調査
      ├─ architect          設計
      ├─ implementer        実装・局所テスト
      └─ reviewer           独立レビュー
  決定的制御：依存・競合・モデル選択・予算・受入
  実行基盤：OpenCode / LLM Provider
  成果物：GitHub PR（人間が承認）、実行記録
```

上図は現行の責務構造と目標を示す。実行中の強制停止など、未達の制御もある。

| 原則 | 設計上の意味 |
| --- | --- |
| Delegation-first | 独立作業は早期に分解し、依存・競合・予算の範囲内で並列化 |
| Leaf-first efficiency | 末端は品質要件を満たす軽量モデルを優先 |
| Lightweight Coordinator / On-demand Intelligence | 統括と専門判断を分離し、必要な知能を必要な時だけ使う |
| Deterministic Control / Fail closed | 機械判定可能な制御はプログラムで執行。不明時は停止し、保証できない範囲を明示 |
| Human-on-the-Loop | 人間が目的・予算・作業範囲を決定し、成果物を承認。無承認マージは禁止 |
| Portability / Build vs. Reuse | OpenCode は暫定基盤。既存 OSS の再利用・独自実装・基盤の置換を目的への貢献で比較 |
| Self-Improving Factory | 記録・失敗・評価から基盤自体を改善する長期構想 |

## 導入・利用

以下は実装済み機能の参考手順。**通常の `/nfgo` 運用は停止中。** Linux/WSL、Python 3.11+、OpenCode、`gh` が前提。root 不要。

```sh
uv tool install git+https://github.com/jo7ueb/nepoforge.git
nepoforge init --dry-run
nepoforge init
# FastMetal を使う場合は init --provider fastmetal と認証設定
nepoforge doctor

cd /path/to/repo
nepoforge enable --dry-run
nepoforge enable
```

`init` はユーザー単位でエージェント・コマンドを配置し、`enable` はプロジェクト単位の guardrail を有効化する。既存設定との衝突時は停止する。認証は環境変数または `opencode auth login` で管理する。

| 操作 | コマンド |
| --- | --- |
| 状態確認・診断 | `nepoforge status` / `nepoforge doctor` |
| 配布設定の検証 | `nepoforge validate` |
| プロファイル切替 | `nepoforge profile use economy` |
| 更新 | パッケージを更新後、`nepoforge update --dry-run` → `nepoforge update` |
| 撤去 | `nepoforge disable` / `nepoforge uninstall` |
| Issue 実行（停止中） | OpenCode 内で `/nfgo 18`（調査 → 設計 → 実装 → 検証 → PR） |

### プロジェクトの Data Policy

プロファイル（economy / balanced / performance / local）はユーザー単位。Data Policy は別軸で、未設定は confidential。

| Data Policy | 学習利用 | 保持 |
| --- | --- | --- |
| open | 許容 | 許容 |
| private | 学習不使用必須 | 許容 |
| confidential | 学習不使用必須 | ゼロ保持必須 |

現行はリポジトリの宣言とユーザー側の承認台帳で管理し、初回送信前にモデル・経路を手動確認する。設定一元化・Coordinator 自動選択は未実装（#73/#81）。予算上限と Data Policy は独立した制約であり、管理外の送信まで強制できるわけではない。

## ドキュメント

| 文書 | 内容 |
| --- | --- |
| [ROADMAP](ROADMAP.md) | フェーズ・残課題・運用再開条件 |
| [Architecture](docs/architecture.md) | 詳細設計・責務・信頼境界 |
| [設計メモ](docs/design/) / [調査報告](docs/investigate/) | 設計判断・実測記録 |
| [長期構想](docs/future-factory-engineering.md) | Loop / Graph Engineering、Self-Improving Factory |
| [OpenCode 単体運用](docs/investigate/opencode-standalone-context.md) | 暫定設定・撤回・費用監査 |
| [詳細操作手順（保留前の版）](https://github.com/jo7ueb/nepoforge/blob/23e3fbb38eb5cc913b053d640291c33132646c6f/README.md) | pipx/pip、更新、移行、モデル・Data Policy 設定、開発環境 |
| [AGENTS.md](AGENTS.md) | 常時適用する安全原則・共通規約の取得・作業別参照先 |
| [開発手順](docs/development.md) | 開発・PR・検証の固有手順 |

作業開始時は AGENTS.md を読み、指定された Neporein の共通規約を確認する。固有手順は必要な節だけ参照する。

現状の基準: master `fa6971a`（2026-12-02 時点）。README 以外の文書・操作手順の同期は [#96](https://github.com/jo7ueb/nepoforge/issues/96) で管理する。

## ライセンス

[GPL-3.0](LICENSE)。本ツールを使って生成された成果物のライセンスは制約しない。
