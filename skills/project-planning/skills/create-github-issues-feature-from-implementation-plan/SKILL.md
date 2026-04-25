---
name: create-github-issues-feature-from-implementation-plan
description: '実装計画のフェーズからGitHub Issuesを作成する。feature_request.ymlまたはchore_request.ymlテンプレートを使用する。'
---

# 実装計画からGitHub Issueを作成する

`${file}` にある実装計画からGitHub Issuesを作成する。

## プロセス

1. 計画ファイルを分析してフェーズを特定する
2. `search_issues` を使って既存のIssueを確認する
3. `create_issue` または `update_issue` を使って各フェーズのIssueを作成・更新する
4. `feature_request.yml` または `chore_request.yml` テンプレートを使用する（テンプレートがない場合はデフォルトにフォールバック）

## 要件

- 実装フェーズごとに1つのIssueを作成する
- 明確で構造化されたタイトルと説明を記述する
- 計画で要求される変更のみを含める
- 作成前に既存Issueと照合して重複を防ぐ

## Issue内容

- **タイトル**: 実装計画のフェーズ名
- **説明**: フェーズの詳細、要件、コンテキスト
- **ラベル**: Issueタイプに応じたラベル（feature/chore）

## 補足

GitHub移行後の利用を想定。事前に以下を準備する:
- GitHubリポジトリのURLまたはオーナー/リポジトリ名
- Issue作成権限を持つGitHubアクセストークン
- `feature_request.yml` / `chore_request.yml` テンプレート（`.github/ISSUE_TEMPLATE/` に配置）
