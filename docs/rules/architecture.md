# architecture

## 構造

infra/
  bootstrap/                    # 常設のID・backend等
  platform/                     # 共通基盤のroot
    governance.tf               # 管理グループ・Policy・RBAC
    network.tf                  # 共通ネットワーク
    monitoring.tf               # 監視・ログ基盤
    policy_exemptions.tf         # 理由・責任者・期限付き例外
    providers.tf                # 接続先・provider設定
    versions.tf                 # Terraform・providerの制約
    variables.tf                # 入力と検証
    outputs.tf                  # 外部へ渡す最小限の値
  probes/storage-policy/        # 試験対象のroot
lib/
  policy_definitions/            # 独自Policy
  policy_set_definitions/        # Initiative
  policy_assignments/            # 割当
  archetype_definitions/         # 独自の適用セット
  archetype_overrides/           # ALZ標準への追加・除去差分
  architecture_definitions/      # 管理グループと適用セットの対応
  role_definitions/              # 独自ロールが必要な場合
environments/                  # production/e2eの入力・backend設定
tests/                         # unit/e2e/drift
scripts/                       # 実行・観測・回収の入口
.github/workflows/              # test.yml・drift.yml
renovate.json                  # 依存更新PR

## 1ファイル1責務

- そのファイルの担当を一文で言えること。1リソース1ファイルにはしない
- 定義や独自処理が増えたら、責務に沿って分ける。単純な設定値の受け渡しだけのモジュールは作らない
- 入力の制約はvariables.tf、計算は必要な構成内のlocalsに置く
- リソースの管理はTerraform、Bashは実行・待機・観測・回収に限定する

## 所有範囲と依存関係

- bootstrap・platform・probesをライフサイクルに応じた別root・別stateで管理する
- platform内のファイル分割ではstateは分かれない。環境ごと・試験runごとにbackendと入力を分ける
- 同じリソースを複数stateで管理しない。属性ごとにTerraform/Policyの所有範囲を決め、競合させない。Policy生成物と固定fixtureも所有者を記録する
- AVMの公開入出力を使い、内部リソースへ直接依存しない。ALZはplan時に確定するIDと対応する_dependencies入力で接続し、module全体へdepends_onを付けない

## ALZライブラリ

- 標準の参照版を固定し、libには独自資産と差分だけを置く。通常の追加で同名上書きや標準の全コピーをしない
- フォルダ名は分類用。ALZが識別に使うファイル名末尾とスキーマを守る（例：*.alz_policy_definition.json、*.alz_policy_assignment.json、*.alz_archetype_override.yaml）
- 1定義・1割当・1archetypeを1ファイルにする。必要な種類のディレクトリだけ作る
- 定義→割当→archetype/override→architectureを接続する。overrideは新しい名前をarchitectureから参照する
- 例外リソースはpolicy_exemptions.tfで管理し、対象・理由・責任者・期限を明示する

## 依存更新とドリフト

- providerは各rootの.terraform.lock.hcl、AVMはmoduleのversion、ALZ Libraryは参照版を固定する。lockファイルだけではmoduleは固定されない
- 更新PRで新版の新規構築と旧版からの更新を検証し、削除・置換・state移行をレビューする。期待値は更新版へ自動追従させない
- ドリフトは本番に適用済みのcommit・入力・固定版で定期planを行い、JSONのresource_driftも確認する
- 実効Policy・例外・RBAC・管理外リソースも照合する。対象・周期・期限を定め、失敗・未実行・古い結果を正常扱いしない
- 検査は読み取り専用。apply・stateへの差分受け入れ・期待値変更は、別のレビューされた変更として行う