# Azure Platform Landing Zone

CAFに沿った共通基盤を東日本に構築する。管理グループ・Policy・RBAC・監視と、Firewall・DNS・Bastion・ExpressRouteを含むHub-Spokeを対象とする。

作業前に `docs/requirements/platform-landing-zone.md` を読み、目的と受け入れ条件を確認する。

## 技術スタック

- Terraform 1.12以降と公式AVM。AzureはEA契約
- GitHub Actions + Bash。Azure認証はUAMIへのOIDCフェデレーション
- 単体はGo＋testify、結合はTerraformの構成検証、実AzureのE2E・更新試験はGo＋Terratest
- Go 1.23以降、Terratest `v0.48.2`、testify `v1.10.0`を参照版とする

## ディレクトリ構成

- `infra/bootstrap/` — 常設のID・backend等。試験の削除対象から分離
- `infra/platform/` — 共通基盤を構成するTerraform root
- `infra/probes/storage-policy/` — Policy試験で作成・削除するTerraform root
- `lib/` — ALZ形式の独自ライブラリ。標準への追加・差分を管理
- `environments/production/`・`environments/e2e/` — 入力の`platform.tfvars.json`と`backend.hcl`
- `tests/unit/`・`tests/e2e/`・`tests/drift/` — 入力契約・実動作・ドリフトの検証
- `scripts/` — テストや検査を呼ぶ実行入口
- `.github/workflows/test.yml`・`drift.yml` — PR検証・定期検査、`renovate.json` — 依存更新PR
- `docs/requirements/`・`docs/plans/`・`docs/rules/` — 要件・設計計画・開発ルール

## 主要コマンド

- `bash scripts/test.sh unit` / `integration` / `e2e` / `upgrade` — 種別ごとのテスト
- `bash scripts/drift.sh` — 適用済みの版・入力による読み取り検査
- `terraform fmt -check -recursive infra` — フォーマット検査

## 開発ルールの適用

対象に一致するルールを作業前に読む。複数一致した場合はすべて適用する。

| 対象 | 必ず読むルール |
| --- | --- |
| `infra/**`、`lib/**`、`environments/**`、`scripts/**`、`.github/workflows/**`、`renovate.json` | `docs/rules/architecture.md` |
| `tests/**`、テストの追加・変更 | `docs/rules/testing.md` |
| PR作成前・レビュー時 | `docs/rules/review.md` |

ルールと要件が矛盾したら、推測で進めず矛盾を報告する。