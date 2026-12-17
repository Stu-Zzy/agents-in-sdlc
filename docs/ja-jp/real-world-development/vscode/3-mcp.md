---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agents →][next-lesson]

Agent mode でフィルタリング機能を実装しました。pull request を作成する前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP server が Copilot に tool を追加する仕組みを学びます。
- Playwright MCP server を workspace に追加します。
- ブラウザーでフィルタリング機能を手動テストするよう Copilot に依頼します。
- ブランチを公開し、フィルタリング作業の pull request を作成します。

## Model Context Protocol (MCP) とは

Agent mode は、エディターの外にあるものを利用できると、さらに強力になります。Model Context Protocol (MCP) は Copilot が外部 tool やサービスとやり取りするための標準的な方法です。

![agent mode の内部構成と、コンテキスト、LLM、MCP server や VS Code 拡張機能が提供する tool との連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI agent は外部の tool やサービスとリアルタイムにやり取りできます。resource を使って最新情報にアクセスしたり、tool を使って代わりに操作を実行したりできます。

これらの tool や resource は、AI agent と外部の tool やサービスをつなぐ MCP server を通じて利用します。MCP server は、既存 API や NPM package のようなローカル tool と agent の通信を管理します。各 server は、AI agent が利用できる異なる tool と resource のセットを提供します。

よく使われている MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub repository を管理する API を提供します。新しい repository の作成、既存 repository の更新、issue や pull request の管理などを agent が実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。Web page の移動、フォームへの入力、button の選択などを agent が実行できます。

ほかにもさまざまな tool や resource を提供する MCP server があります。GitHub は、エコシステム内の発見や貢献を促すため [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> セキュリティの観点から、MCP server はプロジェクト内のほかの依存関係と同様に扱ってください。利用前に source code を注意深く確認し、公開元を検証して、セキュリティ上の影響を検討します。信頼できる MCP server のみを使い、機密 resource や操作へのアクセスを許可する際は慎重に判断してください。

## MCP の設定を確認する

`.vscode/mcp.json` file で、この VS Code workspace で利用できる MCP server を設定します。

1. codespace で `.vscode/mcp.json` を開きます。
2. 次のように、`github` server がすでに設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

`github` entry はプロジェクト template に含まれているため、前の演習で Copilot が issue のバックログを読み取れました。これは[リモート GitHub MCP server][remote-github-mcp-server]を使います。ローカルに install する必要はなく、VS Code が HTTP 経由で接続し、Copilot が初めて tool を使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に、2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できるブラウザーを提供します。

1. `.vscode/mcp.json` で `github` と並んで `playwright` entry を追加し、file を次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. file を保存します。

リモートの `github` server とは異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は画面にウィンドウを表示せずにブラウザーを起動します。デスクトップ画面がない codespace では、この設定が必要です。

> [!NOTE]
> Tailspin Toys では end-to-end test に Playwright を使っているため、必要なブラウザーはすでに install されていることが多いです。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行してから再試行します。

## Server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。Copilot が server の tool を初めて使うときに VS Code が起動し、信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` entry の上に表示される **Start** 操作を選択し、server を起動して設定を確認します。
2. VS Code から server を信頼するか確認されたら、設定を確認して信頼するよう選択します。

手動で起動する必要はありません。次の手順で Copilot が tool を初めて使うときに、VS Code が server を起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] により、Copilot は実際のブラウザーを操作できます。自分でアプリを操作しなくても、agent が page を開き、移動し、filter を適用して結果を読み取り、観察内容をまとめます。会話を離れずに機能を確認できます。

Playwright MCP server は screenshot ではなく、page の [accessibility tree][playwright-mcp-server] を使います。agent は button、link、list item など、構造化され label が付いた要素を支援技術と同様に扱います。そのため、機能テストを簡単に行いながら、アクセシビリティの基本も確認できます。

server を接続し、アプリが起動している状態で、Copilot に次の prompt を送信してフィルタリング機能を確認します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を通じてブラウザーを起動し、各手順を実行して結果を報告します。issue の受け入れ条件と照らし合わせて報告を読み、問題があれば質問したり、pull request を作成する前にコード修正を依頼したりします。

> [!NOTE]
> このテストには、`http://localhost:4321` で実行中のアプリが必要です。dev server を停止している場合は、prompt を送信する前に再起動します。Copilot が Playwright MCP server を初めて使用するとき、ブラウザーのダウンロードが必要になる場合があります。ブラウザーが見つからないという報告があれば、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/

## ブランチを公開して pull request を作成する

機能が動作することを確認できたら、チームでレビューするため pull request (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを選択し、commit message を生成します。

   ![変更内容を表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに push します。

## Pull request を作成する

GitHub.com や GitHub CLI から PR を作成することもできます。今回は Copilot に関連する issue を見つけ、PR を作成してもらいます。

1. Copilot Chat パネルを開き、**New Chat** を選択して新しい session を始めます。
2. GitHub tool を使えるよう、agent dropdown で **Agent** が選択されていることを確認します。
3. 次の prompt を送り、PR を作成します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を集めたり操作を実行したりする際に **Continue** を選択します。GitHub tool を初めて使う場合、GitHub への認証を求められることがあります。画面の指示に従ってください。
5. Copilot が issue を検索し、該当するものを見つけて PR を作成することを確認します。
6. Copilot が作成した link を選択し、pull request をレビューします。ただし、まだ**マージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP server が Copilot に tool を追加する仕組みを学びました。
- Playwright MCP server を workspace に追加しました。
- ブラウザーでフィルタリング機能を手動テストするために Copilot を使いました。
- ブランチを公開し、フィルタリング作業の pull request を作成しました。

MCP server を使って機能を**テスト**しました。Copilot を拡張する方法は MCP だけではありません。次は[custom agent を作成し][next-lesson]、アクセシビリティ確認などの作業を効率化します。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
