---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーからフィルタリング機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部 service を扱い、Copilot が利用できる自動化機能を増やす必要があります。MCP server を使うと、Copilot CLI に組み込まれていない tool や service も利用できるようになります。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を理解します。
- 利用できない場合は Playwright MCP server を追加します。
- agent にブラウザーを操作させ、フィルタリング機能を確認します。

## シナリオ

Unit test と end-to-end test は重要ですが、UI の変更を検証するには、実際に UI を操作する必要があります。Copilot に利用者と同じように Web サイトを使わせ、変更が期待どおりに動作するか、さらに自動で確認できるようにします。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI agent が外部 tool や service と通信する方法を提供します。MCP を使うと、AI agent はリアルタイムに情報を取得し、利用者の代わりに操作を実行できます。

これらの tool や resource は、AI agent と外部 service をつなぐ MCP server を通じて利用します。各 server は、agent がアクセスできる別々の tool と resource のセットを提供します。

広く使われている MCP server の例を紹介します。

- **[GitHub MCP Server][github-mcp]**: GitHub repository、issue、pull request を管理する API を提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

ほかにもさまざまな MCP server があります。GitHub は、発見や貢献を促すため [MCP registry][mcp-registry] を公開しています。

> [!CAUTION]
> MCP server はプロジェクト内のほかの依存関係と同様に扱ってください。利用前に source code を確認し、公開元を検証して、セキュリティ上の影響を検討します。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は追加し、Copilot が利用者と同じように Web サイトを操作できるようにします。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、この手順を飛ばして次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次の command を入力し、MCP server の追加画面を開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. server type が **STDIO** であることを確認し、<kbd>Enter</kbd> を押してから <kbd>Tab</kbd> を押します。
5. **Command** の入力欄に次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP の画面を閉じます。

## Playwright で機能を確認するよう Copilot に依頼する

前の手順では、機能が期待どおりに動作することを手動で確認しました。今度は Copilot で利用できる Playwright MCP server を使います。

1. 次の prompt を使い、Playwright MCP server で機能を検証するよう Copilot に指示します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常は Copilot が MCP server を自動で判断するため、明示的に指定しなくてもかまいません。使う tool が分かっているときは、指定すると結果を安定させ、token の消費も減らせます。

2. Copilot がブラウザーで機能を確認する手順を実行する様子を見ます。
3. 結果を読み、すべてが期待どおりに動作することを確認します。

Copilot は server を起動し、Playwright で Web サイトを操作し、作業後に server を停止して結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP server を使い、実際のブラウザーで機能を確認しました。次のことを行いました。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を学びました。
- 必要に応じて Playwright MCP server を追加しました。
- agent にブラウザーを操作させ、フィルタリング機能を確認しました。

次は、skill と browser tool を組み合わせる [QA custom agent を作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
