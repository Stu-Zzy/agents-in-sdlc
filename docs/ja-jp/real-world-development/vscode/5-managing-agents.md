---
title: "演習 5 - Agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agents][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、コードベースを調べ、変更を提案し、file を編集し、command を実行します。VS Code の Copilot Chat では、tool call と file 編集をリアルタイムで確認できます。差分を inline で確認し、個々の変更を採用または却下できます。エディターを離れずに、追加の prompt で作業を調整できます。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで監視します。
- 提案された file 編集をレビューして採用します。
- 進行中の session に追加の指示を出し、ハイ コントラスト モードとともにライト モードの toggle を追加します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ custom agent は、ハイ コントラスト モードを実装しています。作業中にデザイン チームから、既定のテーマが暗すぎると感じる人向けにライト モードの toggle もほしいと依頼がありました。新しい会話を始める代わりに、現在の session に追加の作業を依頼します。

## Copilot の進捗を監視する

Copilot Chat ビューには、agent が実行する各手順、調査した file、実行した command、提案した編集が表示されます。file 編集は差分と **Keep** / **Undo** の操作付きで chat に表示されます。

1. 演習 4 で使った Copilot Chat ビューに戻ります。
2. chat をスクロールして tool call を確認します。file の読み取り、編集、agent が実行を求める terminal command が表示されます。
3. file 編集が提案されたら、差分を確認します。
   - **Keep** を選択すると変更を採用します。
   - **Undo** を選択すると変更を元に戻し、agent に再度取り組ませます。
4. Chat の上部にある **Files changed** を開き、agent が変更した file 全体を確認することもできます。

> [!NOTE]
> terminal command の実行など、tool call の許可を求められた場合、agent は作業を一時停止して **Allow** を表示します。内容を確認し、許可してもよい command だけを承認してください。

5. agent がハイ コントラスト モードを実装し終えるまで待ちます。最後に、変更内容の概要が表示されます。

## Agent にライト モードを追加するよう指示する

ハイ コントラスト モードができたら、同じ会話でライト モードの toggle も追加します。会話を続けることで、agent は前の作業、変更した component、スタイルの方針、local storage の使い方などのコンテキストを保持します。

1. Copilot Chat の入力欄に、次の follow-up prompt を送信します。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. agent が変更内容を調べ、ライト モードの追加を提案する様子を確認します。
3. 新しい編集を確認し、必要に応じて **Keep** または **Undo** を選択します。
4. agent が意図しない方針に進んだ場合（たとえば好ましくない方法で toggle UI を再構成する場合）は、入力欄の隣にある **Stop** を選択し、意図を明確にする follow-up message を送信します。

> [!TIP]
> 実行中の session に指示を出すと、最初からやり直すより短時間で調整できます。たとえば「CSS を簡潔にして、selector の重複ではなく CSS variable を使う」「3 つ目の toggle を追加せず、既存の設定 panel にライト モードを組み込む」「両方の toggle にキーボード shortcut も追加する」と依頼できます。

## 変更内容をレビューする

変更を commit する前に、agent が編集した内容を確認します。

1. VS Code で **Source Control** ビューを開きます。
2. 変更された file の一覧を確認します。Astro component、style、関連 test などが更新されています。
3. 変更された file をいくつか開き、差分を確認します。ARIA 属性、キーボード操作、semantic HTML、local storage による設定の保存など、アクセシビリティのパターンを確認してください。
4. 問題がなければ **Source Control** パネルで変更を stage して commit します。次のレッスンで変更を公開します。

## まとめと次のステップ

Copilot Chat agent mode を使い、作業中の session を監視して調整しました。各 file の編集を確認し、採用または却下し、会話のコンテキストを維持したまま follow-up prompt で作業を広げました。

この演習では、次のことを学びました。

- Agent の作業をリアルタイムで監視する方法。
- 個々の file 編集を採用または却下する方法。
- 作業中の session に追加の指示を出す方法。

次の[レッスン][next-lesson]では、アクセシビリティ機能を pull request として公開し、ローカル custom agent が作成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の使用][agent-mode]

---

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
