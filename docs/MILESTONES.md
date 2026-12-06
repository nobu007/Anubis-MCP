# MILESTONES — Anubis-MCP 実行用マイルストーン

> 長期計画の正本は [ORDER.md](../ORDER.md)。本ファイルはその**実行用の分解**であり、状態・証拠の管理位置である。
> 内容の正（目的・優先順・出口条件）は ORDER.md を参照し、重複管理しない。成果ごとの評価手順・判定条件・結果の反映先は
> [EVAL.md](../EVAL.md) を参照し、受入条件の閾値はここで重複定義しない。既存構想文書
> `final-open-source-plan.md` の採否は MS-003 で扱い、原文は改変しない。

## MS-001: 検証ベースラインの確立（npm test 緑化）
Outcome: 依存導入から `npm test` 緑までがこのリポジトリで再現可能になり、手順が残課題欄・完了報告に記録される。
Acceptance: `npm ci`（または `npm install`）→ `npx prisma generate` → `npm test` が exit 0 で完了し、テスト件数が出力に含まれる。失敗がある場合は落ちる 1 件の修正を含めて緑化する（LOOP.md 優先順 1 と同一規律）。
Evidence: 2026-12-06、既定ブランチ d95cb99 と同じ実装を持つ隔離チェックアウトで `npm ci --ignore-scripts`、`npm run db:generate`、`npm test -- --runInBand` がすべて exit 0。Jest 5 suites、25 tests 合格。MCP E2E はこの計測範囲外。
Status: achieved
依存: なし
次の作業: MS-002 の互換性確認にこのベースラインを使う。

## MS-002: step-query.service.ts のリポジトリパターン TODO 解消
Outcome: `src/domains/workflow-rules/services/step-query.service.ts` のリポジトリ利用 TODO が解消され、既存 MCP ツール応答の互換性がテストで担保される。
Acceptance: 該当ファイル内の TODO コメントが消え、`npm test` が exit 0（MS-001 のベースラインと同等以上の合格件数）。
Evidence: `step-query.service.ts` のステップ進捗取得にリポジトリ利用の TODO が残る。MS-001 完了により改修可能。
Status: planned
依存: MS-001（テストベースライン）
次の作業: 解消後、`grep -rn "TODO\|FIXME" src/` で残負債を再走査し、次の 1 件を LOOP.md の候補順に従って処理する。

## MS-003: レガシー構想（ローカル RAG）の採否決定
Outcome: `docs/files/final-open-source-plan.md` のローカルインテリジェンス構想について、実装・保留・削除のいずれかが証拠つきで決定され、ORDER.md の計画に反映される。
Acceptance: ORDER.md に採否判断と根拠（実装証拠またはオーナー判断）が記載され、判断に応じて本ファイルの該当項目参照が整合する。原文は改変しない。
Evidence: pending
Status: planned
依存: MS-001
次の作業: 採用なら段階的実装計画を ORDER.md に追記、非採用なら構想文書への判断注記を次回の許可された変更で行う。
