# ORDER — Anubis-MCP 短期計画

> 全体計画（長期）の正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。本ファイルは**短期計画**であり、
> どの到達点へ進むか、直近の成果、順序、制約、Plan ID を示す。Work の受入条件と状態・証拠は
> [MILESTONES.md](docs/MILESTONES.md)、現在の着手項目は [GOAL.md](docs/GOAL.md)、成果ごとの評価手順・判定条件は
> [EVAL.md](EVAL.md) が担う。`REPO_METADATA.json` は本ファイルの投影であり、更新時は各 `source_hash` を同一変更で整合させる。
> 所有者指示 OI-20261025-11（2026-10-22）により新設。事業目的・権限・予算は本計画では変更しない。

Plan-Status: in_progress
Updated: 2026-12-26

## 既存目的との関係

- 目的・保護条件・責務境界の正本は [PURPOSE.md](PURPOSE.md)。`PURPOSE.md` の Autonomous Intent（LOOP.md 由来）は**運用ループ**（1 run = 1 改善、テスト失敗 → TODO → docs 不整合の優先順）であり、本短期計画はそのループが次に進める 1 件を Plan ID と Work ID で指定する。ループの実行規約は置き換えない。
- 全体計画（到達点・現状との差・依存・出口条件）は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md) に統合した。長期節の旧パスは同ファイルの「以前の計画から変える判断」から参照できる。
- プロダクト目的（AI エージェント向けワークフロー誘導 MCP サーバー、npm `@hive-academy/anubis` / Docker 公開）は README.md のとおり継続。

## 計画ノードと Plan ID

|Plan ID|計画ノード|対象範囲|Work ID|状態|
|---|---|---|---|---|
|PLAN-001|検証ベースライン（`npm test` 緑）の維持|`package.json`, `prisma/`, `src/**/*.spec.ts`|MS-001（main 側）|achieved|
|PLAN-002|step-query のリポジトリパターン TODO 解消|`src/domains/workflow-rules/services/step-query.service.ts`, 同 `repositories/`, 同 `*.spec.ts`|WP-001 → WP-002（main 側 MS-002 と同一対象）|WP-001 ready|
|PLAN-003|レガシー構想（ローカル RAG）の採否決定|`ORDER.md`, `docs/MILESTONES.md`, `docs/files/final-open-source-plan.md`（原文は改変しない）|MS-003（main 側）|planned|
|PLAN-004|MCP 利用者受入境界の確定（conditional）|`src/domains/*/mcp-operations/`, `package.json`|WP-003|pending（入力未確定）|

事業参照（business_id / goal_id@revision / business_activity_id）は Task Packet に提供されていない。ID を推測・発行せず、リポの既存目的から作業を続ける。Plan ID はリポジトリ内で一意・安定とし、再試行・文言修正・同じ成果の継続で変更しない。

## 直近の成果

- PLAN-001: 2026-12-06、既定ブランチ d95cb99 と同じ実装を持つ隔離チェックアウトで `npm ci --ignore-scripts`、`npm run db:generate`、`npm test -- --runInBand` がすべて exit 0（Jest 5 suites、25 tests）。手順と結果は [MS-001](docs/MILESTONES.md#ms-001-検証ベースラインの確立npm-test-緑化) に記録済み。`d95cb99..753d7b3` で `src/`・`prisma/`・`package.json` の差分はない。

## 順序

1. **PLAN-002** — WP-001（`getStepExecutionHistory`）→ WP-002（`getRoleStepStatistics`）。同一 `StepQueryService` を編集するため並行しない。
2. **PLAN-001** — PLAN-002 の各 Work で `npm test` 緑を維持する（変更のたびに MS-001 の手順で再確認）。
3. **PLAN-003** — 採否は構想と実装の比較で判断する。PLAN-002 完了を妨げない。
4. **PLAN-004** — 対象 client・実行環境・権限が確定するまで着手しない。

## 制約

- 依存導入後は `npx prisma generate` が必要（fleet の `.npmrc` が `ignore-scripts=true` のため postinstall が走らない）。Prisma スキーマ変更時も同様。
- PLAN-002 の変更範囲は対象 service と必要最小の test/repository wiring に限る。DB schema、公開 tool schema、UI、実行基盤、release workflow は変更しない。
- リポジトリパターン移行の前提は `docs/files/repository-pattern-implementation.md`。既存 MCP ツール応答の互換性をテストで担保する。
- 実行規約・権限・予算は `LOOP.md` と各 Task Packet が担い、本計画は変更しない。

## 次の一手

- [docs/GOAL.md](docs/GOAL.md) の `## Next Action` が指す ready Work（WP-001）を実行する。
- WP-001・WP-002 の完了後、PLAN-003（MS-003）と PLAN-004（WP-003）を証拠と入力の確定度で再評価する。
