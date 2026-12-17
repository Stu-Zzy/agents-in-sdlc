---
title: "演習 4 - Agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習で、Copilot cloud agent にユーザー体験の改善や機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、進行中のタスクを監視できることも重要です。

GitHub.com の [agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。mission control から、open pull request があるすべての agent タスクを確認し、作業の内容を調べたり、実行中のセッションに追加の指示を出したりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加の機能を依頼します。

## シナリオ

ハイ コントラスト モードの実装を agent に依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルを更新し、切り替え機能を追加しているところなので、ハイ コントラストとライト モードをどちらも実装するよう agent に伝えます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインのタスクリストを確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。たとえば、コードの checkout、作業環境の作成、MCP server のセットアップ、割り当てられたタスクの実行などです。

> [!NOTE]
> 表示される具体的な手順は、作業の状態や Copilot が選んだ方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。ここから PR と変更ファイルを確認できます。

## Cloud agent に追加の指示を出す

実行中のタスクを確認できたので、ハイ コントラスト モードにライト モードも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。表示されるタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、agent が作業を開始するまで数分待ちます。作業開始後は、セッションにメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中のセッションに指示するダイアログを強調表示した agents ページ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が指示を受け取り、作業に取り込むことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。現在のステップが終わると、新しい依頼も作業に含めます。

処理には数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページを使って、GitHub Copilot cloud agent のタスクを監視し、案内する方法を確認しました。mission control では、進行中および完了したタスクを追跡し、作業内容をレビューして、進行中のタスクの方向を変更できます。

このレッスンでは、次のことを学びました。

- mission control と agents ページで cloud agent のタスクを監視する方法。
- 実行中のセッションに追加の機能を依頼する方法。

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成した pull request を反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
