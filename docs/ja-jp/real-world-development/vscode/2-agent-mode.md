---
title: "演習 2 - Copilot agent mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さなアプリケーションの更新でも、複数の file の変更や test の実行が必要になることがあります。開発者は必要な file を探し、変更し、test を実行して、問題があれば原因を調べて修正します。この作業を繰り返すこともあります。

Copilot Agent Mode は、このような作業をより自律的に進めるための機能です。

Agent Mode は IDE 内でプロジェクト構成を調べ、必要な file を特定し、複数の file を変更し、test などのタスクを実行します。問題が見つかった場合は、自動的に修正を試みます。Agent Mode を使ってサイトに機能を追加しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は用途が異なります。Agent mode は IDE 内で作業し、すばやいフィードバックや対話に適しています。Cloud agent はチームの一員のように非同期で作業し、issue と pull request を介してやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連 file を見つけ、複数の file を連携して変更する方法。
- GitHub Copilot Agent Mode で UI とデータ レイヤーを横断して機能を実装する方法。
- 生成された変更と test をレビューし、コードベースにマージする前に確認する方法。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと publisher で絞り込めるようにします。前の演習では publishers helper を追加しました。今回は Copilot Agent Mode を使って、残りのデータ レイヤー、UI、test を実装します。

## Tailspin Toys の Web サイトを起動する

変更を加える前に、Tailspin Toys の Web サイトを開いて現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。単一の Astro アプリで、ページは build 時に静的 HTML として生成されます。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite database を直接参照します。別の backend API や client-side UI framework はありません。再利用可能なデータアクセス helper は `src/lib/` に置き、操作性は標準 DOM API を使った小さな Astro `<script>` で追加します。

### Web サイトを起動する

1. 前の演習で変更したブランチから `main` に戻っていることを確認します。
2. Codespace で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server が起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう求めるダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルの `http://localhost:4321` を <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択し、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web server を公開する Codespace のプライベート トンネルです。

### Web サイトを確認する

サイトを起動したら、機能を確認します。主なページは次のとおりです。

- **ホーム ページ**: タイトル、画像、説明とともにボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、publisher、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。mode と model は演習によって異なります。それぞれ必要な設定を案内します。

Web サイトの初期実装は動作しますが、新しい機能を追加します。template からプロジェクトを作成した際に issue のバックログも用意されました。Copilot に一覧を表示してもらいましょう。

1. Chat ビューの agent dropdown で **Agent** を選択します。Agent は複数の file を調べて変更を計画・実装し、ターミナル command や tool を実行できます。

   ![Chat ビューで agent picker を選択する画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能な model の一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ここで紹介する model を推奨しているわけではありません。このワークショップ作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。提案をある程度そろえ、演習を進めやすくするためです。ただし、LLM は確率的に動作するため、手順に記載したものと異なる提案が表示されることがあります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な動作により、Copilot が異なる MCP command を使う場合がありますが、タスクは同様に完了できます。

3. 次の prompt を送信して、GitHub issue のバックログを表示します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. issue 一覧を取得するため、**Continue** を選択します。
5. Copilot が作成した一覧と優先順位を確認します。

Copilot が利用者にとって役立つと思われる順に issue を並べたことを確認してください。

## Instruction file を確認する

コード生成を agent に依頼する前に、作業のコンテキストを与える instruction file を確認します。この演習では、Web サイトへの機能追加方法を説明する [user interface (UI)][ui-instructions] file を使います。

1. codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能を追加する際の全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - component 設計、testability、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle などの file 種別に対応する instruction file へのリンク。

> [!TIP]
> Instruction file から、ほかの instruction file やプロジェクト file を参照できます。参照先へのパスは instruction file からの相対パスです。指示を再利用しやすい単位に分け、例や template を示せます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルタリング機能を実装する

フィルタリングの実装には、少なくとも次の 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) に残りのフィルタリング ロジックを追加します。
- フィルタリング動作の test を追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

マージ前に test を実行して成功させる必要があります。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、UI instruction file を追加します。

   ![UI instruction file を選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューで **Agent** が選択されていることを確認します。

   ![Chat ビューで agent picker を選択する画面](../../../_images/shared-chat-mode-selector.png)

4. model が **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次の prompt を送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、関連 file を見つけてから、データ レイヤー、UI、test を更新し、test を実行する様子を確認します。

   ![Copilot がプロジェクトの file を調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、file の編集、test の実行などを行うため、処理には数分かかることがあります。作業中に **Keep** と **Undo** が表示される場合があります。すべての変更が完了してから、変更ごとに採用するか元に戻すかを選べます。処理中に選択する必要はありません。

7. Copilot から求められたら、**Continue** を選択して test を実行します。

   ![Copilot Chat で test の実行許可を求める画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に pause したり、test が一時的に失敗したりすることがあります。Copilot はコード生成と test を繰り返し、エラーがない状態を目指します。

   ![Copilot Agent Mode の Chat session](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys に機能を追加する方法を確認しました。次のことを学びました。

- Copilot Agent Mode で UI とデータ レイヤーに機能を実装する方法。
- Copilot Agent Mode がプロジェクトを調べ、関連 file を見つけて変更を連携する方法。
- コードベースにマージする前に、生成された変更と test をレビューする方法。

次は [Playwright MCP server で機能をテストし][next-lesson]、pull request を作成します。

### 追加演習 — ページ分割を実装する

ゲームの一覧が増えるとページ分割が必要になります。この演習で学んだ方法を使って、Copilot にページ分割の実装を依頼してください。次の点を検討します。

- 既存の instruction file を使うなど、現在のベスト プラクティスに従います。
- page size を利用者が選べるようにするか、固定値にするかを決めます。
- 希望する実装に必要な情報を prompt で Copilot に伝えます。
- Copilot に追加変更やコンテキストを伝え、反復する場合があります。これは通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
