---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成したアプリケーション、共通のバックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用しましょう。変更の計画、コードの作成、動作のテスト、pull request のレビュー、agent を使った作業管理を繰り返しながら進めます。

## シナリオ

あなたは、開発者をテーマにしたボードゲームのクラウドファンディングを提供する架空の企業 Tailspin Toys に、新しい開発者として参加します。チームのバックログは GitHub issue として登録されており、すぐに取り組めます。フィルタリングやページネーションなどの機能開発に加えて、アクセシビリティやコーディング標準の改善も含まれています。

## 環境を選択する

GitHub Copilot は、普段使っている環境で利用できます。自分の開発スタイルに合った環境を選択してください。各ワークショップは独自のセットアップから始まり、共通の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルで agent と協働します。Plan モードと Autopilot モード、instruction、skill、custom agent、Playwright MCP、Agent Merge、実用的な slash command を使います。

### [GitHub Copilot アプリ][app]

デスクトップ アプリで複数の agent セッションを並行して実行し、セッション モードを切り替え、canvas で共同作業し、GitHub issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub issue を非同期 agent に割り当て、作業を案内して進捗を監視し、作成された pull request をレビューします。

### [Visual Studio Code][vscode]

エディターを離れずに、Visual Studio Code と GitHub Codespaces で Copilot Chat の agent mode、MCP server、custom agent を使います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
