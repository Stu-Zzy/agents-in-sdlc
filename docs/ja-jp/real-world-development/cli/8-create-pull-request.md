---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング機能、instruction、skill 更新、QA profile、test をレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、quality assurance (QA) profile、test は、同じ branch に保存されています。まとめてレビューし、pull request を作成しましょう。星評価の PR は手動でマージしましたが、今回は **Agent Merge** に手順を任せます。

> [!NOTE]
> 通常は機能、instruction、skill、QA agent を複数の PR に分けます。このワークショップでは手順を簡潔にするため、フィルタリングと quality workflow 全体を 1 つの会話と branch で進め、1 つの PR にまとめます。

このレッスンでは、次のことを行います。

- Agent Merge と、merge lifecycle を自動化する方法を学びます。
- 機能全体の変更と検証結果を確認します。
- フィルタリングの PR を作成します。
- レビュー後に限って Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルタリングの作業を通じて、Copilot で機能の計画、実装、検証を行いました。Tailspin Toys は、merge の承認権限を開発者が保持したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、pull request を完了するために必要な残りの作業を自動化します。有効にすると、Copilot は PR を妨げている問題（失敗した continuous integration (CI) check の修正、review comment への対応、必要な場合の rebase など）に取り組みます。その後、repository が許可していれば GitHub の auto-merge を有効にします。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその手順を任せられますが、有効にする前に変更をレビューし、準備ができていることを確認してください。

## Agent Merge で PR を管理する

コードの作成が終わったら、まとめてレビューし、PR を作成して、残りの手順を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力して agent dialog を開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` command で新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の continuous integration を監視します。すべて成功すると、merge を実行します。
7. Copilot が `PR #14 was squash-merged successfully.` のようなメッセージを表示したことを確認します。

> [!IMPORTANT]
> Agent Merge は、必要な承認、branch protection、merge queue、repository の設定、権限を回避しません。処理がブロックされた場合は、報告された理由を確認します。repository の設定で許可されている場合は、レビュー済みの PR を手動でマージしてください。

## まとめと次のステップ

コードの生成、テスト、検証、pull request の処理など、開発プロセスの一部を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、merge lifecycle を自動化する方法を学びました。
- 機能全体の変更と検証結果を確認しました。
- フィルタリングの PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR のマージを確認しました。

次は、コンテキスト、model、session の共有、任意の cloud agent への委任に使える [Copilot CLI の slash command][next-lesson]を確認します。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI command reference][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
