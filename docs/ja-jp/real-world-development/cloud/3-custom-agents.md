---
title: "演習 3 - Custom agents"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフロー内の特定のタスクや領域に合わせて、専門的な AI assistant を作成できます。リポジトリの `.github/agents` フォルダーにある Markdown file で agent を定義し、特定の種類の作業に役立つ指示、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を Copilot に与えます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、secure coding practice に従うセキュリティ agent、一貫した test pattern を保つテスト agent など、チームの専門知識を再利用できる agent として定義できます。

Custom agent は、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には、少なくとも `name` と `description` を含む YAML frontmatter と、agent の動作、専門性、指示を記載する Markdown prompt が必要です。

### Custom agent と agent skill の比較

Custom agent と [agent skill][agent-skills-concept] はどちらも、主に Markdown file で定義し、AI に作業方法を伝えます。簡潔に言えば、**custom agent は作業者、skill はツール**です。

Custom agent には独自の context window があり、skill やほかの agent を組み合わせて作業を進められます。この演習では、アクセシビリティ custom agent がガイドラインに沿ってサイトをレビューし、更新します。その際、pull request ワークフロー用の skill や、test を実行・管理する skill などを呼び出すことがあります。

> [!NOTE]
> Custom agent の作り方に唯一の正解はありません。AI のほかの使い方と同様に、環境やシナリオに合わせてテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての人がクラウドファンディング プラットフォームを利用できるようにしたいと考えています。最近のフィードバックによると、現在のダーク テーマは文字と背景のコントラストが不十分で、読みにくいと感じる人がいます。デザイン チームは、利用者が切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なため、custom agent を使って機能をすばやく実装します。

この演習では、次のことを学びます。

- Custom agent の定義方法。
- Custom agent にタスクを割り当てる方法。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに用意されています。Copilot を導く方法を理解するため、内容を確認しましょう。

1. codespace に戻り、`.github/agents/accessibility.md` を開きます。
2. `name` フィールドと `description` フィールドを持つ YAML frontmatter を確認します。

> [!CAUTION]
> Custom agent には、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコード生成における中核的な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴や間違い。

## Issue を作成して割り当てる

Mission control は、環境内の agent を管理する場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加の指示を出せます。まず、ハイ コントラスト モードの作成を Copilot に依頼します。

1. リポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。
9. 一覧から **Accessibility agent** を選択します。

    ![Custom agent とアクセシビリティが強調表示された cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents] を確認しました。Custom agent は、特定のタスクや領域に合わせた AI assistant です。チームの専門知識や標準を再利用可能な agent にまとめ、特定の作業を効率よく進めるよう Copilot を導けます。

この演習では、次のことを学びました。

- Custom agent の定義方法。
- Custom agent にタスクを割り当てる方法。

Copilot がハイ コントラスト モードを実装している間に、[mission control から agent セッションを監視し、方向を調整します][next-lesson]。

## リソース

- [Custom agent について][custom-agents]
- [Organization で custom agent を使う準備][org-custom-agents]
- [Enterprise で custom agent を使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
