---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI の mode、カスタマイズ、MCP tool、pull request 自動化を学びながら、Tailspin Toys の 2 つの変更を構築、検証、公開します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** は、ターミナルで GitHub Copilot をエージェント型のコーディング アシスタントとして利用できるようにします。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールに接続できます。すべてコマンド ラインから行えるため、グラフィカル エディターに切り替えずに作業の流れを保てます。

これらの演習では、Copilot CLI のインストールと認証から始め、ゲーム カードに星評価を追加します。次に、Plan と Autopilot mode を使ってフィルタリング機能を実装します。instruction、skill、Playwright MCP、QA custom agent を使って機能を改善・検証し、Agent Merge で pull request を処理します。最後に、便利な slash command を確認して学んだことを振り返ります。また、[GitHub Copilot CLI と Foundry を使う全 3 モジュールのオプション シリーズ][foundry]では、モデルを準備し、ホスト型 agent を構築してデプロイし、サイトに統合できます。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証する |
| [2. 星評価を追加する][ex2] | 最初の変更 | ゲーム カードに評価を表示し、最初の pull request を作成する |
| [3. Agent mode: Plan と Autopilot][ex3] | コード生成 | Plan と Autopilot mode でフィルタリング機能を実装する |
| [4. Custom instructions][ex4] | コンテキスト | instruction を更新して、生成コードに適用する |
| [5. Agent skill][ex5] | スキル | 既存の skill を使って品質 check を実行する |
| [6. Playwright MCP による検証][ex6] | 外部ツール | MCP server を使ってブラウザーで機能を確認する |
| [7. QA agent][ex7] | エージェント | 再利用可能な QA custom agent を作成して実行する |
| [8. 機能 PR の作成と merge][ex8] | Pull request | 機能全体をレビューし、Agent Merge を使う |
| [9. Copilot CLI の便利な機能][ex9] | CLI 機能 | コンテキスト、model、共有、任意の委任を確認する |
| [10. まとめと次のステップ][ex10] | まとめ | 重要な概念と次のステップを確認する |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づいた Backer Concierge を構築してデプロイし、Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランの GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナル / コマンド ライン操作の基本的な知識

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[foundry]: 8-foundry-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
