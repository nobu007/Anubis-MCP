# Anubis-MCP — 長期計画（全体計画）

<!-- BEGIN: GENERATED -->

計画確認日: 2026-12-26。基準: `753d7b3db819b73fcd5aa9064c5445eb97351211`（main）。
文書の役割: 本ファイルが全体計画（長期）の正本。短期計画は [ORDER.md](../ORDER.md)、実行用の分解と状態・証拠は [MILESTONES.md](MILESTONES.md)、現在の着手項目は [GOAL.md](GOAL.md)、成果ごとの評価手順・判定条件は [EVAL.md](../EVAL.md)。目的・非目標・保護条件の正本は [PURPOSE.md](../PURPOSE.md)。

## 目的と変更してはいけない条件

- 目的・利用者が得る成果・成功条件・責務境界は [PURPOSE.md](../PURPOSE.md)「目的と変更してはいけない条件」が正本であり、本計画はそれを変更しない。
- 保護制約: 既存 MCP tool 名・入力互換性、Prisma schema/migration と利用者 DB の保全、Node.js `>=18`、npm `>=8`。破壊的 DB 操作、秘密の読み出し、リリース・deploy・外部送信は別途明示的に許可されない限り行わない。
- 実行規約・権限・予算は `LOOP.md` と各 Task Packet が担う。本計画は権限・予算・driver 管理面を変更しない。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|PLAN-001|none（Task Packet に事業参照なし）|none|none|none|`package.json`, `prisma/`, `src/**/*.spec.ts`|検証ベースライン（`npm test` 緑）の維持 → [MS-001](MILESTONES.md#ms-001-検証ベースラインの確立npm-test-緑化)|
|PLAN-002|none（同上）|none|none|none|`src/domains/workflow-rules/services/step-query.service.ts`, 同 `repositories/`, 同 `*.spec.ts`|step-query のリポジトリパターン TODO 解消 → WP-001・WP-002|
|PLAN-003|none（同上）|none|none|none|`ORDER.md`, `docs/MILESTONES.md`, `docs/files/final-open-source-plan.md`（原文は改変しない）|レガシー構想（ローカル RAG）の採否決定 → MS-003|
|PLAN-004|none（同上）|none|none|none|`src/domains/*/mcp-operations/`, `package.json`|MCP 利用者受入境界の確定（conditional）→ WP-003|

事業参照（business_id / goal_id@revision / business_activity_id）と Task/Receipt Ref は今回の Task Packet に提供されていない。ID を推測・発行せず、リポの既存目的（[PURPOSE.md](../PURPOSE.md)）から作業を続ける。

計画キー: repository ID `Anubis-MCP` + Plan ID。HEAD・日付・説明文・Work 状態はキーに含めず、Work ID の変更理由にしない。
当該計画を再評価する条件: 上流 ID・revision・承認状態の変化、所有者による目的・制約変更、受入完了または失敗、計画スコープ内の新証拠、共通契約変更、リンク欠落・重複の検出。計画キーと受入証拠が有効でスコープ内に差分がなければ全体を再分析しない。

## 全体構造と現在地

経路・責務ごとの実装/受入/運転の状態と証拠（2026-10-24 観測）は [PURPOSE.md](../PURPOSE.md)「全体構造と現在地」が正本。本計画で更新した事実だけを次に記す。

|実際の経路/責務|コード・契約|実装/受入/運転の状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|Workflow progress 照会|`src/domains/workflow-rules/services/step-query.service.ts`|`getRoleStepStatistics` は全数値を 0 に固定し、`getStepExecutionHistory` は常に空配列を返す仮実装。repository 側は `findByStepId` と `getProgressSummary` が実装済み。|main `753d7b3` のコード確認（2026-12-26）|2 メソッドが repository 未接続（TODO 4 件、451–473 行付近）。|
|検証ベースライン|`package.json` の Jest 設定（`rootDir: src`）|`npm ci --ignore-scripts` → `npm run db:generate` → `npm test -- --runInBand` が exit 0（5 suites、25 tests）。`d95cb99..753d7b3` で `src/`・`prisma/`・`package.json` の差分なし。|2026-12-06 の隔離チェックアウト実行（[MS-001](MILESTONES.md#ms-001-検証ベースラインの確立npm-test-緑化) Evidence）|MCP E2E（`test/`）は `npm test` の探索範囲外。|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|維持/変更/後回し/終了|理由・影響先|
|---|---|---|---|
|ORDER.md が長期計画の内容的正本|全体計画は `docs/GOAL_LONG_TERM.md`、ORDER.md は短期計画|変更|長期部分（到達点・現状との差・依存・出口条件）を本ファイルへ移行した。ORDER.md は Plan ID・順序・制約・次の一手を持ち、本ファイルへ相対リンクする。長期節の旧パスは ORDER.md から参照でたどれる。|
|`docs/MILESTONES.md` に 2 系統の MS ID が併存（PR branch 側 MS-001/002 と main 側 MS-001/002/003）|同じ `step-query.service.ts` の TODO 解消が main 側 MS-002 と PR branch 側 MS-001（WP-001・WP-002）に対応|維持|ID は変更せず、[MILESTONES.md](MILESTONES.md) の対応表で明示する。GOAL・DOT は Work ID（WP-001）を指す。|
|レガシー構想（ローカル RAG）の採否が未決|実装証拠のない提案文書|後回し|PLAN-003（MS-003）で証拠つきに判断する。原文は改変しない。|
|ダッシュボード作業を新たに起票する|PR #56 `websocket-live-dashboard` の最新有効性は未確認|後回し|重複実装を避ける。実行時に PR と最新 main を再確認する。|

古い成功・失敗は候補/条件の記録として保持し、現在の仕様・実績へ付け替えない。

## 到達状態から逆算した段階

|段階|Plan ID|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|---|
|1. Workflow progress の真実性|PLAN-002|role/step の進捗照会が保存済み記録に一致する。|status 別の期待値を持つ unit test と対象 Jest suite の成功。|2 つの placeholder。|WP-001・WP-002 の事前AC と配達 gate を満たす。|
|2. 検証ベースラインの維持|PLAN-001|`npm test` 緑が再現可能に保たれる。|MS-001 の Evidence（achieved）。|なし。|達成済み。変更時は同一手順で再確認する。|
|3. MCP 利用者受入|PLAN-004|実際の MCP client が主要 workflow を開始・進行・照会できる。|公開 tool schema、成功/失敗応答、永続化を一連で確認した独立 acceptance。|対象 client・実行環境・権限が未特定。|段階 1 完了後、acceptance 範囲と権限が確定する（WP-003）。|
|4. 計画整理|PLAN-003|レガシー構想の採否が証拠つきで決まる。|ORDER.md の判断と根拠、MILESTONES の参照整合。|判断材料（実装証拠またはオーナー判断）未取得。|MS-003 の Acceptance を満たす。|
|5. 配布・更新信頼性|なし（未計画）|新規導入・既存利用者の更新がデータを保全し、配布物を再現できる。|clean install と既存 DB 更新の結果、配布 workflow/run 記録。|実環境の DB 更新・公開 run は未実施。|段階 3 の利用者経路と release 条件が確定してから必要部分だけを計画する。|

現在の実行波は [MILESTONES.md](MILESTONES.md) の WP-001 → WP-002 に約30分単位で定義する。約30分は標準作業枠であり、外部待ち・修正・暦時間の保証ではない。遠い段階の実装詳細は入力と必要性が確定した時に分割する。

<!-- END: GENERATED -->
<!-- BEGIN: HUMAN -->
<!-- END: HUMAN -->
