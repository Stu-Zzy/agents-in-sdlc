---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instructions][previous-lesson] |
|:--|

多くの組織では、解決されていないセキュリティ issue、更新が必要なレガシー コード、時間がなく後回しになった機能リクエストなど、技術的負債に直面しています。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできる draft PR を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次のことを学びます。

- コード生成環境をカスタマイズする方法。
- 操作を安全に行う方法。
- scope を明確にした issue の重要性。
- issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には、解消したい技術的負債があります。最初のサイトを開発した委託先が、ドキュメントを十分に作成していません。まず、アプリケーションのすべての exported function に TSDoc の doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのゲームを表示し、閲覧を続けられるようにします。まだ仕上げた実装は必要なく、UX の受け入れテストに使える状態が目標です。この作業は現在のブロッカーですが、優先度の高い issue がほかにあります。

このような作業は後回しになりがちです。Copilot cloud agent に任せれば、別の作業を進めながら非同期で処理できます。後で戻って、作成された変更をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者のようにバックグラウンドでタスクを実行できます。たとえば、[GitHub issue を Copilot に割り当て][assign-issue]ます。割り当てられると、Copilot は作業の進捗を追跡する draft pull request を作成し、環境をセットアップしてタスクに取り組みます。作業中も完了後もセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## Scope が明確な指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。簡単そうに見える操作にも複雑さがあります。[Copilot cloud agent に依頼するタスクの scope を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整しましょう。生成 AI を利用しても、ソフトウェア開発の基本は変わりません。

## このリポジトリの custom instructions

前の演習では、custom instruction と、それが Copilot を導く方法を確認しました。まだ確認していない場合は、ここで `.github/copilot-instructions.md` を見てください。Copilot cloud agent に作業を割り当てる前に、このリポジトリの instruction file を読み取り専用で確認しておくと、後でその影響を確認しやすくなります。

GitHub Web UI または起動済みの codespace で、次の file を開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment に関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — frontmatter の `applyTo` が、指示を `**/*.test.ts` に適用することを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てます。生成された PR では、これらの instruction file に由来する TSDoc、TypeScript 規約、コメント ヘッダーを確認してください。後の演習で PR をレビューするときにも取り上げます。

## Copilot cloud agent の開発環境をセットアップする

コードを作成する際は、通常、適切な環境と初期セットアップが必要です。SWE のように作業する Copilot にタスクを割り当てる場合も同様です。

Cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用の setup workflow][setup-workflow]を作成し、作業開始前に実行できます。必要な開発ツールや依存関係を使えるようにするための仕組みです。このラボでは、手順を簡潔にするため、必要な環境が事前に設定されています。単一の Astro アプリ用に Node.js、プロジェクトの依存関係、end-to-end test 用ブラウザー、migrate および seed 済みの SQLite database がセットアップされます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順* に必要な最小限の権限を設定します。Copilot の操作には専用 token が付与されます。
    permissions:
      # 依存関係を install するなど、セットアップ手順で repository を clone する場合は `contents: read` 権限が必要です。手順で clone しない場合、完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app のセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # build と test でデータを利用できるように、ローカル SQLite database を migrate して seed します。
      - name: Set up the database
        run: npm run db:setup
```

この file は一般的な GitHub workflow と同じ形式ですが、いくつか確認しておきたい点があります。

- `copilot-setup-steps` という job が 1 つあります。Copilot が PR の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` trigger により、リポジトリの **Actions** タブから手動で実行できます。Copilot の実行を待たずに workflow をテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり、まったく不足していたりするプロジェクトは少なくありません。このような技術的負債は放置されやすく、生産性を下げ、コードの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成を支援できるため、この作業を cloud agent に割り当てます。後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側にある **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 作成された PR を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。PR が一覧にない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が todo list を作成していることを確認できます。

> [!NOTE]
> Copilot が todo list を作成するまで数分かかる場合があります。前述の workflow を使って環境を準備し、プロジェクトを分析して、作業方法を検討しています。

13. todo list と、Copilot が実行するタスクを確認します。
14. PR の timeline を下にスクロールし、Copilot が issue の作業を開始したことを確認します。
15. **View session** ボタンを選択します。

  ![Copilot session を表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が見えるように、ブラウザーを更新する必要がある場合があります。

16. 実行中の session を確認します。Copilot がコードを調査して状態を把握し、計画を立て、コードを作成する様子を確認できます。

この作業には数分かかります。Copilot cloud agent の主な目的は、非同期でタスクを行い、開発者が別の作業に集中できるようにすることです。この利点を活かすため、別のタスクも cloud agent に割り当て、その間にアプリケーションの機能を追加します。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分担できることです。デザイン チーム向けに関連ゲームの表示を追加する作業を agent に任せ、別のタスクを進めましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択します。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を始めたことを示す 👀 が issue の最初のコメントに表示されます。

![Copilot が issue に取り組んでいることを示す目の emoji](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組み始めました。Copilot cloud agent は SWE と同じように作業するため、完了後にレビューすればよく、常に監視する必要はありません。次は custom agent を作成して使う方法を確認します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使って、issue を非同期で処理する方法を確認しました。技術的負債の解消、新しい機能の作成、別の framework への code 移行などを Copilot に任せられます。

この演習では、次のことを学びました。

- コード生成環境をカスタマイズする方法。
- 操作を安全に行う方法。
- scope を明確にした issue の重要性。
- issue を Copilot に割り当てる方法。

Cloud agent がバックグラウンドで作業している間に、custom agent の作成と使用を確認します。[Copilot cloud agent は MCP server も使用できます][cloud-agent-mcp]。前のモジュールで扱った custom instruction も利用します。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow に関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agents →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
