# EVAL — Anubis-MCP 評価指示

> 長期計画の正本は [計画](ORDER.md)（`ORDER.md`）。本ファイルは**成果ごとの評価手順・期待値の出典・判定条件・結果の反映先**を定義する。
> 実行用の分解と状態・証拠の管理位置は [MILESTONES.md](docs/MILESTONES.md)。現在の着手項目は [GOAL.md](docs/GOAL.md)。閾値・受入条件はここで重複定義せず、発行元（各マイルストーンの Acceptance 行、CI ワークフロー、`package.json`）を参照する。
> 自律 run の実行規約・権限は `LOOP.md` が担い、本ファイルは変更しない。
> 所有者指示 OI-20261206-34（2026-12-06）により新設。事業目的・権限・予算は本評価では変更しない。

Updated: 2026-12-06

## 0. 評価の原則

- **証拠のない合格を記さない。** 合格・不合格・未確認は、下表の「必要な証拠」が揃ったときだけ判定する。揃わない場合は `未確認`（条件待ち）であり、不合格でも合格でもない。
- **未計測と実測ゼロを区別する。** 「計測していない」ことは「0 件だった」ことではない。件数・exit code は実行出力そのものを証拠とし、記憶や前回 run の報告で代用しない。
- **段階移行は証拠が揃った条件でのみ行う。** `planned → in_progress → verifying → achieved` の移行は、該当マイルストーンの Acceptance 行を満たし、Evidence 行に再現可能な証拠（コマンドと出力の要点）を残したときだけ行う。
- **評価は次の判断へ戻す。** 合格は次の実行（次のマイルストーン）へ、不合格は修正作業へ、未確認は観測作業または待ち条件（依存・環境・所有者判断）へ反映する。
- **結果と証拠の正本は [MILESTONES.md](docs/MILESTONES.md)。** ORDER には、その証拠に基づく優先順と再開条件を反映する。

## 1. 評価対象と評価手順

| 対象 | 評価手順（確認コマンド） | 期待値の出典 | 合格 | 不合格 | 未確認（必要な証拠） |
|---|---|---|---|---|---|
| 計画文書構造（ORDER.md / EVAL.md / docs/GOAL.md / docs/MILESTONES.md / REPO_METADATA.json） | TAS 計画保守（`repository_plan_care.py`）の `VERIFY_PLANNING` をリポジトリルートで実行し、GOAL の正本リンクと着手項目を確認する | Contracts の `repository-order-eval-care` と `goal-entry-point` | exit 0 かつ `planning structure verified; semantic acceptance remains separate` を出力 | exit 非0（欠落・参照不整合・形式違反） | スクリプト未実行、または実行環境が無く出力がない（必要証拠: 実行ログ） |
| メタデータ整形・原本ハッシュ | `python3 "$HOME/ai-hub_agent_proxy/scripts/repository_metadata_format.py" refresh REPO_METADATA.json` の後、同 `check REPO_METADATA.json` を実行する | 同指示本文「REPO_METADATA.json schema_version=1」、`repository-goal-metadata` 原則 | `check` が `metadata format and source hashes verified` を出力して exit 0 | `check` が format 不一致・source_hash 不一致で exit 非0 | スクリプト未実行（必要証拠: refresh/check の出力） |
| MS-001 検証ベースライン（`npm test` 緑化） | `npm ci --ignore-scripts` → `npm run db:generate` → `npm test -- --runInBand` をリポジトリルートで実行する | `docs/MILESTONES.md` の MS-001 Acceptance 行。テスト実行系の正本は `package.json` の `scripts.test`（`jest`）と `jest` 設定（`rootDir: src`、`testRegex: .*\.spec\.ts$`） | 全コマンドが exit 0 で、jest の出力に passed/failed 件数が含まれ failed 0 | いずれかが exit 非0、または jest の failed が 1 以上 | 実行していない（`node_modules` 未導入・`prisma generate` 未実行を含む）。必要証拠: 3 コマンドの出力とテスト件数 |
| MS-002 リポジトリパターン TODO 解消 | `grep -rn "TODO\|FIXME" src/domains/workflow-rules/services/step-query.service.ts` と `npm test` | `docs/MILESTONES.md` の MS-002 Acceptance 行 | 該当 TODO コメントが 0 件かつ `npm test` が exit 0（MS-001 と同等以上の合格件数） | TODO 残存、または `npm test` が exit 非0・合格件数減少 | 実行していない。必要証拠: grep 出力と `npm test` 出力 |
| MS-003 レガシー構想（ローカル RAG）の採否決定 | `ORDER.md` の該当節と `docs/MILESTONES.md` の MS-003 を読み、採否判断・根拠・反映先を確認する | `docs/MILESTONES.md` の MS-003 Acceptance 行。原文 `docs/files/final-open-source-plan.md`（改変しない） | ORDER.md に採否判断と根拠（実装証拠またはオーナー判断）が記載され、MILESTONES の参照が整合 | 判断が記載されていない／根拠が無く、MILESTONES と不整合 | 判断材料（実装証拠またはオーナー判断）が未取得。必要証拠: 根拠の出所 |
| 停止時評価の記録 | `ORDER.md` の現行計画と [MILESTONES.md](docs/MILESTONES.md) を読み、停止原因・差・未解決の依存・再開条件・計画判断が根拠つきか確認する | 所有者指示「停止したら長期計画を立て直す」（2026-10-26）、本指示の Stopped repository assessment | 5 要素がすべて根拠つきで記載され、停止原因が断定されていない（不明は `unknown`） | 要素欠落、または観測値を実行指示として扱った記載 | 調査未実施。必要証拠: リポジトリ内証拠（`git log`・grep 結果）と制御平面の観測値 |

## 2. 期待値の出典に関する注意（重複管理しない）

- **テスト件数・合格基準の正本**は `package.json` の `jest` 設定と各 spec ファイルであり、本ファイルは件数の固定値を定義しない。現行構成では `npm test` の探索範囲は `src/` 配下の `*.spec.ts`（2026-12-06 時点で 5 ファイル）であり、`test/` 配下（`jest-e2e.json` 用）は `npm test` の探索範囲外である。この構成が変わった場合は `package.json` を確認し、本節の記述を修正する。
- **CI 側の実行経路**は `.github/workflows/npm-publish.yml`（`npm ci` → `npm test`、`skip_tests` でなければ実行）であり、ローカル評価手順の参考とする。CI の変更は本ファイルではなくワークフロー側を正本とする。
- **依存導入時の注意**（`.npmrc` の `ignore-scripts=true` により `postinstall` の `prisma generate` が走らない）は環境事実であり、MS-001 の手順に含める。変更された場合は `.npmrc` を確認する。
- **サブプロジェクトの評価正本や試験・計測仕様**が別に置かれた場合は、その文書を参照する形に切り替え、本ファイルに閾値を複製しない。

## 3. 結果の反映（次の実行・修正・条件待ち）

| 判定 | 反映先 | 行動 |
|---|---|---|
| 合格 | `docs/MILESTONES.md` の Status / Evidence 行、`ORDER.md` の「次の一手」 | 証拠（コマンドと出力の要点）を残して段階を進め、次の優先項目へ。計画・受入条件・検証入口に実質的変更があれば ORDER.md / EVAL.md / GOAL.md / MILESTONES.md / REPO_METADATA.json を同一変更で更新する |
| 不合格 | `docs/MILESTONES.md` の Status（`blocked` または `in_progress`）と Evidence 行 | 原因を記載し、修正作業を次の約 30 分の具体作業として分解する。既存テストを壊したまま commit しない（`LOOP.md`） |
| 未確認 | `docs/MILESTONES.md` の Evidence 行（`pending` のまま）と `ORDER.md` の「依存」 | 観測作業（実行環境の用意、コマンド実行）または待ち条件（依存・環境・所有者判断）を明記する。証拠が揃うまで段階移行しない |
