---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "Copilot CLI でゲーム カードを変更し、転送されたブラウザーで確認して、最初の pull request をマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールし、会話を試しました。次は、プロジェクトに最初の変更を加えます。小さな変更から始めましょう。各ゲームのデータには星評価がありますが、ホーム ページのゲーム カードにはまだ表示されていません。agent に表示を依頼し、変更をレビューして、最初の pull request としてマージします。

このレッスンでは、次のことを行います。

- 機能ブランチで Copilot の会話を開始します。
- agent に小さな変更を依頼します。
- `/diff` で変更をレビューします。
- アプリを起動し、転送されたブラウザーで変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価を設定できます。評価はゲーム詳細ページには表示されていますが、ホーム ページのゲーム カードにはタイトル、カテゴリ、publisher、説明しか表示されていません。最初の練習として、各カードに既存の評価を表示させます。小さく完結した変更なので、最初の session に適しています。

## 会話の構成

**会話**では、Copilot CLI を使ってタスクに取り組みます。Copilot アプリとは異なり、通常の CLI 会話では、専用の worktree を作らず、ターミナルで現在 checkout されている repository と Git branch を使います。保存した会話に後から戻ることもできます。file と branch は通常の Git 状態としてディスク上にあります。

会話では、prompt と agent の応答、file を調べて編集する tool の操作、`/diff` で確認できる変更の 3 つを確認できます。

## 会話を開始して変更を依頼する

新しい会話を始めて機能を実装します。

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. Copilot CLI が起動していない場合は、次の command を実行します。

   ```bash
   copilot --yolo
   ```

4. slash command `/new` を入力し、<kbd>Enter</kbd> を押して新しい session を開始します。
5. 次の prompt を使って変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot がプロジェクトを確認し、ゲーム詳細を表示する file を探して必要なコードを作成します。Copilot CLI を使って新しい機能を追加できました。

## 差分をレビューする

小さな変更でも、AI が生成したものはマージ前にレビューします。Copilot CLI 内で変更を確認しましょう。

1. `/diff` を入力し、変更されたすべての file を確認します。
2. 評価がある場合は数値、`starRating` が `null` の場合は `No rating yet` と表示されることを確認します。
3. どちらの状態も test で確認されていることを確認します。
4. Copilot が実行した check の結果をレビューし、失敗があれば修正を依頼します。
5. レビューが終わったら <kbd>Esc</kbd> を押して diff 画面を閉じます。

> [!NOTE]
> Copilot を含む生成 AI tool は決定的ではないため、実装の詳細は異なる場合があります。完全に同じコードを期待するのではなく、動作を確認してください。

## 変更を確認する

コードを読むだけで動作すると判断せず、Codespaces で転送されたブラウザーを使って Web サイトを確認します。

1. Copilot に次の prompt を送り、アプリを起動します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces で port `4321` が利用可能になったら **Open in Browser** を選択します。
3. ゲーム カードに 5 段階評価が表示されることを確認します。
4. Copilot に戻り、起動した server を停止するよう依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の pull request を作成してマージする

機能ができたので、プロジェクトに変更をマージする pull request (PR) を作成します。

1. default agent に、変更を commit するよう依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は PR 作成時に既存の commit を push し、PR URL を表示します。
3. Copilot CLI が表示した URL を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して PR を開きます。
4. 変更された file と check をレビューします。
5. 問題がなければ **Merge pull request** を選択し、マージを確定します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

GitHub Copilot CLI を使って最初の変更を公開しました。具体的には、次のことを行いました。

- 機能ブランチで Copilot の会話を始めました。
- ゲーム カードに小さな変更を加えるよう agent に依頼しました。
- `/diff` で変更をレビューしました。
- アプリを起動し、転送されたブラウザーで星評価を確認しました。
- 最初の pull request を作成してマージしました。

次は[フィルタリング issue から始め、Plan と Autopilot mode を使って][next-lesson]より大きな機能を作成します。

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI command reference][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
