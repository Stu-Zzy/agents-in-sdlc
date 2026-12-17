---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動 check を実行し、Playwright MCP でブラウザー上のフィルタリング動作を確認しました。次は、この機能を custom agent にまとめて、手順が明確な QA process を作成します。

このレッスンでは、次のことを行います。

- Custom agent と instruction、skill、MCP tool の連携を確認します。
- 再利用可能な quality assurance profile を作成して確認します。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューします。

## シナリオ

Tailspin Toys は pull request (PR) を作成する前に、要件、コード品質、自動 check、test coverage、ブラウザー上の動作を一貫して確認したいと考えています。Custom agent は QA process を調整し、再利用できる報告を作成します。

## Custom agent とは

Custom agent は、Markdown profile で定義する Copilot の専門的な設定です。profile には agent の目的、指示、使用できる tool を記述します。このワークショップでは `.github/agents/qa.agent.md` に QA role を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズには、それぞれ異なる役割があります。Repository instruction はチームの標準を説明し、`quality-checks` skill は繰り返し実行する check をまとめ、Playwright MCP はブラウザー tool を提供します。QA profile は、それらをどのように使って要件を評価し、結果を報告するかを Copilot に指示します。これらを置き換えたり、別の会話を始めたりする必要はありません。

## QA profile を作成する

機能 PR を作成する前に、再利用できる QA profile を Copilot に作成してもらいます。実行する check と守るべき境界を明記します。

1. Codespace に戻り、フィルタリングの会話が Interactive mode であることを確認します。
2. default agent に、次の custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Profile を確認する

新しい agent を使う前に、Copilot が意図した QA workflow と境界を設定したか確認します。profile が不完全だったり範囲が広すぎたりすると、確認だけのつもりでも機能の実装が変更される可能性があります。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須です。`name` は任意ですが、含めると agent の表示名が分かりやすくなります。
3. profile の指示を読み、QA が要件から始め、repository instruction に従い、`quality-checks` skill を実行し、Playwright MCP を使うことを確認します。
4. QA が根拠を示し、実装コードを変更する前に確認し、commit や pull request の作成を行わないことを確認します。
5. 必要な責務や境界が欠けている場合は、続行する前に default agent に修正を依頼します。

## Issue を QA する

Copilot CLI は会話の開始時に project agent を読み込みます。profile を作成した後、フィルタリングの会話を再開し、QA を選択します。これにより、issue と計画の内容をコンテキストとして使えます。

1. 次の prompt で agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成した直後は agent の一覧に表示されない場合がありますが、上の command で有効化できます。

2. 次の prompt を使って、QA agent に機能をレビューさせます。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業する様子を確認します。
4. 作業が終わったら、結果の報告を読みます。

## まとめと次のステップ

再利用可能な専門 role を workflow に追加し、その結果を確認しました。このレッスンでは、次のことを行いました。

- Custom agent と instruction、skill、MCP tool の連携を確認しました。
- 再利用可能な quality assurance profile を作成して確認しました。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューしました。

実装、skill の更新、QA profile、test、検証報告が揃いました。次は[すべてを機能 PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [Custom agent の設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
