# testing

## 種別と実行

| 種別 | 置き場所 | 実行 | 何を守るか |
| --- | --- | --- | --- |
| 単体：Go＋testify | tests/unit/ | bash scripts/test.sh unit | 入力制約・ALZ資産の契約 |
| 結合：Terraform検査 | infra/の各root | bash scripts/test.sh integration | fmt・validate（実際のplanはE2E・更新試験） |
| E2E：Terratest＋Azure API | tests/e2e/ | bash scripts/test.sh e2e | 実配置・Policy・権限・通信・再plan・削除 |
| 更新：Terratest＋Azure API | tests/e2e/ | bash scripts/test.sh upgrade | 新版の新規構築と旧版からの更新 |
| ドリフト：読み取り検査 | tests/drift/ | bash scripts/drift.sh | 実設定差異・管理外追加・観測失敗 |

## テスト駆動と骨抜き禁止

- 期待値は要件・承認した構成を出典にする。Terraform outputや取得した実値を、そのまま正解にしない
- 1件ずつ失敗を確認してから実装する。環境不備や認証失敗を、振る舞いのRedとして数えない
- 不要な制約をテストのために追加しない。アドレスの重複・包含や、必要な制御を検証する
- assert削除・skip・常時成功モック・Policy無効化で通さない。E2Eの内部応答はモックしない
- テスト名とassertから、何をしたらどうなるか読めること

## 実Azureの合格条件

- 全有効Deny/DenyAction/Modify/Append/DINE等をケース台帳と対応づける。必須ケース不足は失敗。Audit系は割当・パラメータを照合する
- 許可側の成功と、対象Policyによる拒否を対で確認する。権限不足や入力エラーを拒否の成功にしない
- DINEの新規配置・既存不適合の修復と、必要な権限・配置先の実値を確認する
- 独自Policyの追加PRには、その正常・違反・修復の該当ケースを含める
- 更新は同じ要件で現行版と候補版を比較する。未承認の削除・置換を通さず、再planと後始末まで確認する

## 試験環境と後始末

- 別テナントの固定fixtureを照合し、共有poolを排他する。実E2Eは直列化し、t.Parallel()を使わない
- 試験対象はinfra/probes/で作り、run固有の名前とstateを使う。固定のtenant・subscription・ID・backend・回線は削除しない
- 作成前にrunner外へstate key・所有記録を保存する。独立cleanupで回収・subscription退避・残存を確認し、失敗したpoolは隔離する
- 固定sleepではなく期限付きで待つ。最新commitの全必須試験と後始末の成功をPRのマージ条件にする

## ドリフト検査の試験

- 専用試験環境で設定変更・Policy例外追加・管理外追加・権限喪失を起こし、差異または監視異常として検出できることを確認する
- 通常planの終了コードだけで正常にしない。resource_driftと実設定・台帳も照合する
- 検査結果の期限超過とjob未実行を、検査jobの外側からも監視する。ドリフト検査で自動applyしない