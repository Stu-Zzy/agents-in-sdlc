---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI の workflow、2 つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

一連の Tailspin Toys の開発 workflow で GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI を install し、プロジェクトを確認して、登録済みのフィルタリング issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初の pull request (PR) を手動でマージしました。
- フィルタリング issue から始め、Plan mode で方針を決め、Autopilot mode で実装し、Interactive mode でレビューしました。
- Custom instruction で agent を導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを確認しました。
- Quality assurance (QA) custom agent を作成して選択し、要件、coverage、skill の結果、ブラウザーでの根拠を評価しました。
- フィルタリングの変更全体をレビューし、Agent Merge による PR の処理を許可しました。
- コンテキスト、model、session の共有、cloud agent への任意の委任に使う slash command を確認しました。

## 公開した変更

このワークショップでは、更新済みの `main` からそれぞれ別の branch を使い、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価状態をゲーム カードに表示します。
2. **フィルタリングと quality workflow:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` の報告形式をカスタマイズし、QA profile と関連 test を追加します。

フィルタリングの計画から PR 作成まで、同じ会話と branch を使いました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめています。

## 検証方法の違い

自動 test、ブラウザーでの手動確認、MCP 経由の Copilot によるブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` skill は unit test、lint、type check を実行し、カスタマイズした形式で結果を報告しました。QA agent は要件と test coverage をレビューし、その結果を確認しました。

追加する test は、実際の不足を補うものである必要があります。coverage に不足がなく、QA 実行で新しい test が不要という結果になる場合もあります。merge を許可する前に、コードと根拠を確認してください。変更後は、影響を受ける根拠を再確認します。

## ベスト プラクティス

Copilot に与えるコンテキストと tool は、作業結果に影響します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA profile の作成、MCP server の設定を行いました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整します。Instruction は標準を設定し、skill は繰り返し実行する作業を記述し、custom agent は専門 role を定義し、MCP server は外部 tool に接続します。Agent の要約だけでなく、実際の変更と tool の結果を確認してください。

タスクに合った **mode と model** を選びます。実装前に方針を考えるには **Plan**、小さな変更を対話しながら進めるには **Interactive**、範囲を明確にした作業には **Autopilot** を使います。定型的な編集には高速な model、複雑な作業には高性能な model を選択します。

基盤と同じくらいコンテキストも重要です。*何を*作るのか、*なぜ*必要なのか、*どのように*進めたいのかを明確に説明すると、出力に大きな違いが生まれます。

## さらに試す

主要な workflow は完了しました。Copilot CLI には、次のような機能もあります。

- `/review` で code review agent に変更を分析してもらいます。
- `/rubber-duck` で問題を話し合い、別の視点を得ます。
- `/fleet` で独立した小タスクを並行して進めます。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを委任します。

## 次のステップ

どの tool も、使い続けることが上達への近道です。本番コード、趣味のコード、何年も考えていたけれどまだ作っていない小さなアプリなどで活用してください。チームと学びを共有し、チームからも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張したい場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境で Copilot を使う方法については、[VS Code ワークショップ][vscode]、[GitHub Copilot アプリ ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI command reference][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
