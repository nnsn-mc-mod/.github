# .github

org `nnsn-mc-mod` の共通リポジトリ。org 全体で使う Issue テンプレートと、CI の reusable workflow を置く。

## 役割

- org 共通の Issue テンプレート（issue forms）を置く。
- CI の reusable workflow を置く（`.github/workflows/`）。

## Issue テンプレート

置き場所は `.github/ISSUE_TEMPLATE/`（default community health files の規則）。

| ファイル | 用途 | label |
|---|---|---|
| `feature.yml` | 機能追加・改善 | `feature` |
| `bug.yml` | 不具合 | `bug` |
| `design.yml` | 設計の相談 | `design` |
| `config.yml` | blank issue を許可（`blank_issues_enabled: true`） | なし |

`chore` 用のテンプレートはない。blank issue で作り、label `chore` を付ける。

feature の「区分」は自由入力。区分の定義は org 内の設計資料を参照。

## 必要な label

label はこのリポジトリでは作らない。Issue を作る各リポジトリで次を用意する（テンプレートの `labels` が存在しない label を指していると、付かない）。

- `feature`
- `bug`
- `design`
- `chore`（任意）

## 注意

各リポジトリに `.github/ISSUE_TEMPLATE/` を作らない。リポジトリ側に有効なテンプレートか `config.yml` が 1 つでもあると、共通テンプレートが丸ごと使われなくなる。
