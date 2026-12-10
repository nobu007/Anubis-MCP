# ORDER — Anubis-MCP 長期計画（正本）

> このファイルが長期計画の**内容の正本（原本）**である。`REPO_METADATA.json` はこの投影であり、
> 実行用の分解は `docs/MILESTONES.md` が担う。成果ごとの評価手順・判定条件は [評価](EVAL.md)（`EVAL.md`）が担う。
> 本ファイル更新時は MILESTONES.md の参照と REPO_METADATA.json の `source_hash` を同一変更で整合させること。
> 所有者指示 OI-20261025-11（2026-10-22）により新設。事業目的・権限・予算は本計画では変更しない。

Plan-Status: in_progress
Updated: 2026-12-06

## 既存目的との関係

- `PURPOSE.md` の Autonomous Intent（LOOP.md 由来）は**運用ループ**（1 run = 1 改善、テスト失敗 → TODO → docs 不整合の優先順）を定義する。本計画はそのループが積み上げる先の**長期到達点**を定義するものであり、ループの実行規約を置き換えない。
- `docs/files/final-open-source-plan.md` は過去に提案された「ローカル完結インテリジェンス構想」（Chroma / LlamaIndex / ローカル埋め込み、外部 API ゼロ）である。実装証拠のない提案文書として重複管理せず、採否を MS-003 で証拠つき判断する（履歴・根拠は原文に保持）。
- プロダクト目的（AI エージェント向けワークフロー誘導 MCP サーバー、npm `@hive-academy/anubis` / Docker 公開）は README.md のとおり継続。

## 到達点

- npm パッケージ `@hive-academy/anubis` v1.2.20・Docker イメージ `hiveacademy/anubis` として公開済み（`package.json`、`README.md`）。
- 3 ドメインが実装済み: `src/domains/workflow-rules/`、`src/domains/task-management/`、`src/domains/init-rules/`。
- リポジトリパターン移行が workflow-rules 配下で部分適用（`repositories/`、`docs/files/repository-pattern-implementation.md`）。ただし `step-query.service.ts` にリポジトリ利用への TODO が残存（451–473 行付近）。

## 現状との差

- 既定ブランチ `d95cb99` と同じ実装で、依存導入・Prisma 生成・単体テストを確認した。手順と結果は [MS-001](docs/MILESTONES.md#ms-001-検証ベースラインの確立npm-test-緑化) に記録する。
- レガシー構想（ローカル RAG）と現実装の差が大きく、採用・保留・削除が未決。
- ソース内に既知負債 TODO が残存（上記 step-query.service.ts）。

## 優先順

1. **検証可能性の基盤** — `npm test` の緑ベースライン確立と維持（MS-001）。全改善の前提。
2. **既知負債の解消** — リポジトリパターン TODO の回収（MS-002）。
3. **計画の整理** — レガシー構想の採否決定と計画文書の整合（MS-003）。

## 依存

- MS-002・MS-003 は MS-001（テストベースライン）に依存する。
- 依存導入後は `npx prisma generate` が必要（fleet の `.npmrc` が `ignore-scripts=true` のため postinstall が走らない）。Prisma スキーマ変更時も同様。

## 出口条件

- 優先順 1〜3 の全マイルストーンが `docs/MILESTONES.md` で `achieved`（受入条件に照らした証拠つき）となり、`npm test` が緑で維持されていること。
- 全項目達成後は `PURPOSE.md` の運用ループ内で次の増分（例: docs と実装の手順不一致解消）を検討し、目的全体の達成も確認できたら本計画に `Plan-Status: achieved` を記す。

## 次の一手

- [docs/GOAL.md](docs/GOAL.md) から、`step-query.service.ts` のステップ進捗取得を既存リポジトリへ移す MS-002 に進む。
- MS-003 は MS-001 の完了を受けて候補に残す。採否は構想と実装の比較で判断する。
