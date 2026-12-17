---
title: "演習 4 - Custom agents"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフロー内の特定のタスクや領域に合わせて、専門的な AI assistant を作成できます。リポジトリの `.github/agents` folder 内の Markdown file で agent を定義し、指示、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を Copilot に与えます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、secure coding practice に従うセキュリティ agent、一貫した test pattern を保つテスト agent など、チームの専門知識を再利用できる agent として定義できます。

Custom agent は、プロジェクトの `.github/agents` folder またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には、少なくとも `name` と `description` を含む YAML frontmatter と、agent の動作、専門性、指示を記載する Markdown prompt が必要です。

### Custom agent と agent skill の比較

Custom agent と [agent skill][agent-skills-concept] はどちらも、主に Markdown file で定義し、AI に作業方法を伝えます。簡潔に言えば、**custom agent は作業者、skill はツール**です。

Custom agent には独自の context window があり、skill やほかの agent を組み合わせて作業を進められます。この演習では、アクセシビリティ custom agent がガイドラインに沿ってサイトをレビューし、更新します。その際、pull request ワークフロー用の skill や test を実行・管理する skill などを使う場合があります。

> [!NOTE]
> Custom agent の作り方に唯一の正解はありません。環境やシナリオに合わせてテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての人がクラウドファンディング プラットフォームを利用できるようにしたいと考えています。最近のフィードバックによると、現在のダーク テーマは文字と背景のコントラストが不十分で、読みにくいと感じる人がいます。デザイン チームは、利用者が切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なため、custom agent を使って機能をすばやく実装します。

この演習では、次のことを学びます。

- 既存のアクセシビリティ custom agent を確認します。
- Copilot Chat でアクセシビリティ agent を使い、ハイ コントラスト モードを実装します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに用意されています。内容を確認して、Copilot をどのように導くか理解しましょう。

codespace に戻り、ターミナルを開いて `main` からアクセシビリティ作業用の新しいブランチを作成します。演習 3 のフィルタリング PR とは分けて作業します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドが含まれる YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコード生成における中核的な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴や間違い。

## Copilot Chat で custom agent を使う

VS Code の Copilot Chat ビュー下部にある agent dropdown には、`.github/agents` で定義された custom agent が表示されます。custom agent を選択すると、その agent の指示と tool に基づいて chat session が進みます。

> [!TIP]
> **Copilot Chat を開く**
>
> 下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。mode と model は演習によって異なります。それぞれ必要な設定を案内します。

1. Chat ビューの agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat ビューで agent picker を選択する画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部の agent dropdown を選択します。初期状態では、現在の agent として **default** が表示されています。
3. 利用できる agent から **Accessibility agent** を選択します。
4. 次の prompt を送信して、アクセシビリティ agent に機能を追加してもらいます。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを調べ、変更を提案して適用する様子を確認します。各編集は、file path と差分とともに chat に表示されます。
6. 編集が適用されると、**Files changed** の表示が更新され、agent が変更した file を確認できます。

> [!NOTE]
> この作業には数分かかります。Copilot は Astro component、CSS、関連 test などを変更します。

次の演習で、進行中の作業をレビューし、追加の指示を出します。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents] を確認しました。Custom agent は、特定のタスクや領域に合わせた AI assistant です。チームの専門知識や標準を再利用可能な agent にまとめ、特定の作業を効率よく進めるよう Copilot を導けます。

この演習では、次のことを学びました。

- Custom agent の定義方法。
- Copilot Chat の agent mode で custom agent を使う方法。

次は[agent の作業を監視して方向を調整し][next-lesson]、変更をレビューしながら、同じ session にライト モードの toggle を追加します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の設定][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP server で機能をテストする][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
