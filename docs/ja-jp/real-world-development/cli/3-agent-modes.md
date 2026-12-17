---
title: "レッスン 3 - Agent mode: Plan と Autopilot"
description: "Plan で方針を決め、Autopilot で issue からフィルタリングを実装し、Interactive mode で結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

前のレッスンでは、小さな機能をプロジェクトに追加しました。大きな変更には、より確実なプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに沿って動作します。このレッスンでは、issue から新機能を作成し、コードが正しいこと、機能が期待どおりに動作することを確認して、プロジェクトにマージするまでの agent 主導の開発を始めます。

> [!NOTE]
> この機能の作業中は、同じ会話とブランチを使います。通常は file の種類ごとにブランチや PR を分けますが、ここでは主な概念に集中するため手順を簡略化しています。

このレッスンでは、次のことを行います。

- GitHub issue から Copilot の会話を始めます。
- Plan mode で要件を決めます。
- Autopilot mode で新機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

機能の作業を続けながら、リポジトリ instruction の更新、既存 `quality-checks` skill のカスタマイズ、MCP による検証、QA agent の作成、機能 PR の作成を行います。

## シナリオ

Tailspin Toys のカタログは拡大しており、訪問者はカテゴリや publisher でゲームを絞り込みたいと考えています。バックログの issue には機能が記載されていますが、カテゴリを組み合わせる方法など、実装前に決めておきたい詳細があります。Plan mode で方針を決めてから、範囲を明確にして Autopilot に実装を許可します。

## 背景

AI coding agent を開発フローに加えても、基本は変わりません。むしろ、より重要になります。一般的な開発フローは次のようなものです。

1. 必要な作業を説明する issue から始めます。
2. 実装計画を立てます。
3. コードを作成してレビューします。
4. test を実行して検証します。
5. 新機能を手動で検証します。
6. pull request (PR) を作成します。
7. コードレビューと continuous integration が成功したら、コードをマージします。

> [!NOTE]
> 手順の詳細はチームや組織によって異なりますが、ほとんどの場合はこの流れを基にしています。

この標準的な進め方に従うことで、AI が生成したコードが要件を満たし、手作業で書いたコードと同じレビューと検証を受けるようにできます。

## 会話 mode

**会話 mode** は、agent にどれだけの自律性を与えるかを決めます。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押すと mode を切り替えられます。

- **Interactive**: agent と一緒に作業します。agent は変更を提案し、次の操作に進む前に入力を待ちます。
- **Plan**: agent が最初に計画を作成します。project file の編集は行いません。
- **Autopilot**: agent が自律的にコードを書き、test を実行し、タスクが完了するまで反復します。

まず Plan mode で計画を確認し、次に Autopilot で実装します。

## Issue から開始する

フィルタリング作業を始める前に、Codespace と repository の状態を確認します。

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、作業用 branch を作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** という issue を選択します。
9. <kbd>C</kbd> を押して issue を prompt に追加し、**Session** タブに戻ります。

Prompt の先頭に `#7` (または同様の番号) が追加されます。`#` を使うと、GitHub issue や pull request (PR) をコンテキストに含められます。

## フィルタリング機能を計画する

計画を立てることで、機能の実装方法やタスクの進め方を Copilot に任せる前に定義できます。複雑な作業では、時間をかけて計画することをお勧めします。Plan mode に切り替え、Copilot に計画を作成させましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan mode に切り替えます。prompt の下に **Plan** と表示されていることを確認します。
2. 先ほど追加した issue の参照の後に、次の prompt を入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調べ、最適な方法を検討して計画を作ります。

3. フィルタリング機能の動作について質問されたら、自分の希望に基づいて回答します。唯一の正解はありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 計画を上下にスクロールして確認します。
6. 自分の決定と合わない箇所は、修正を依頼します。

## Autopilot を承認する

計画を確認したら、実装を始めます。Autopilot を使うと、Copilot はタスクが完了したと判断するまで反復できます。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済み version で同様の選択肢を選択します。
2. prompt の下に **Autopilot** と表示されていることを確認します。
3. Copilot が計画に沿って反復し、コードを生成して test を実行する様子を確認します。

> [!NOTE]
> 承認すると、すぐに実装が始まる場合があります。必ず計画を先に確認してください。依存関係が不足している、または port が競合していると報告された場合は、check 完了とみなす前に環境の問題を解決します。

## 実装をレビューして検証する

生成されたコードは、ほかのコードと同様にマージ前にレビューします。変更内容を確認し、サイトを起動して動作を確認しましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive mode に切り替えます。mode 表示に **Plan** または **Autopilot** がないことを確認します。
2. `/diff` を入力し、フィルタリングの実装と test を確認します。
3. issue と計画時に決めた内容に照らし合わせます。
4. レビューを終えたら <kbd>Esc</kbd> を押して diff view を閉じます。
5. project check の結果を確認し、失敗があれば Copilot に解決を依頼します。

## 新しい機能を試す

コードが問題なさそうでも、実際に動くか確認しましょう。前のレッスンと同様にアプリを起動し、Codespaces の port 転送を使ってサイトを開きます。

1. Copilot に次の prompt を送り、アプリを起動します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces で port `4321` が利用可能になったら **Open in Browser** を選択します。
3. 計画時に決めたカテゴリ、publisher、その組み合わせで絞り込みます。
4. reset と結果がない場合の動作が issue と決定内容に合っていることを確認します。
5. Codespace に戻り、Copilot に起動した dev server の停止を依頼します。

## まとめと次のステップ

異なる会話 mode を使って機能を作成し、レビューしました。このレッスンでは次のことを行いました。

- GitHub issue から Copilot の新しい会話を始めました。
- Plan mode で要件を決めました。
- Autopilot mode で機能を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで機能を手動検証しました。

次は、コード生成がドキュメント化されたプラクティスに従うよう、[custom instructions を使います][next-lesson]。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI command reference][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
