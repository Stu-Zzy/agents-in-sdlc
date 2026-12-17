---
title: "レッスン 1 - GitHub Copilot CLI をインストールする"
description: "Codespace に Copilot CLI をインストールして認証し、使い方を確認して、登録済みのフィルタリング issue を見つけます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、ターミナルで動作する強力な agent 型コーディング アシスタントです。コードベースを探索し、コードを生成し、command を実行し、外部 tool とやり取りできます。すべてコマンド ラインから行えるため、タスクを任せたり、変更を依頼したりしながら、作業の流れを保てます。まず tool を install しましょう。すでに使い慣れている tool を利用できます。

このレッスンでは、次のことを行います。

- npm で GitHub Copilot CLI を install します。
- GitHub account で認証します。
- workshop repository を信頼して短い会話を試します。
- 組み込みの GitHub MCP server でフィルタリング issue を見つけます。

## シナリオ

チームは増え続けるバックログへの対応に AI agent を使い始めています。Copilot CLI を使うと、多くの開発者が普段使っているターミナルで作業できます。このレッスンでは CLI を install して認証し、ワークショップ全体で使えるようにします。

## Copilot CLI を install する

Copilot CLI は [npm][install-cli]、WinGet、Homebrew から install できます。GitHub Codespaces には Node.js があらかじめ install されているため、ここでは npm を使います。

1. Codespace に戻り、ターミナルを開きます。
2. Node.js が install され、必要な version を満たしていることを確認します。

   ```bash
   node --version
   ```

   version 24 以上が表示されます。

3. Copilot CLI を global に install します。

   ```bash
   npm install -g @github/copilot
   ```

4. install を確認します。

   ```bash
   copilot --version
   ```

   version 番号が表示されます。

## GitHub で認証する

Copilot CLI を初めて起動すると、GitHub account での認証が求められます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. 求められた場合は、device code の手順に従って認証し、Copilot CLI を許可します。
3. Copilot CLI に次の prompt が表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. 表示された path が Tailspin Toys repository であることを確認し、**Yes, and remember this folder for future sessions** を選択します。

> [!NOTE]
> Codespace では、GitHub session を通じてすでに認証されている場合があります。認証を求められずに Copilot CLI が起動すれば、そのまま続行できます。

## 使い方を確認する

通常の shell prompt では command が Codespace で直接実行されます。Copilot CLI の起動後は、自然言語を agent に送信し、slash command で会話を操作します。

1. `/model` を入力します。矢印キーで **Auto** を選択し、<kbd>Enter</kbd> を押して、もう一度 <kbd>Enter</kbd> を押して確定します。
2. `/help` を入力して、install 済み version で使える command を確認し、<kbd>Esc</kbd> を押して help 画面を閉じます。
3. 次の質問を Copilot に送り、動作を確認します。

   ```plaintext
   What are the key files in this project?
   ```

4. Copilot が答える前に repository を調べることを確認します。
5. `/mcp list` を入力し、組み込みの GitHub MCP server が利用できることを確認します。
6. Copilot にフィルタリング issue を見つけるよう依頼します。

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. 表示された URL を開き、issue を読みます。最初の小さな変更を完了した後に、この issue を使います。

> [!TIP]
> 通常の Copilot CLI session は、ターミナルで現在 checkout されている branch 上で動作し、自動的には worktree を作りません。変更を始める前に feature branch を作成します。

## Workshop 用 shortcut を使う

通常、Copilot CLI は許可済みの範囲外で tool を使う前に確認します。このワークショップでは `--yolo` を付けて再起動します。Codespace 内で承認 prompt を省略できるため、演習の内容に集中できます。

> [!CAUTION]
> `--yolo` は完全な自動権限（`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls`）を有効にします。Codespace や VM など、分離された環境でのみ使用し、日常の開発で既定値として alias に設定しないでください。詳しくは [Allowing and denying tool use][allow-all-warning] を参照してください。

後のレッスンで issue や pull request に対応するため、`--enable-all-github-mcp-tools` を付けると読み取り / 書き込み用の GitHub MCP tool が有効になります。Codespace はローカル コンピューターへのアクセスを制限しますが、認証済みの GitHub resource は実際のものです。公開やマージの前に変更を確認してください。

1. `/exit` で Copilot CLI を終了します。
2. repository root から次の command で再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. プロジェクトについて簡単な質問をして会話を確認し、`/exit` で終了します。

Copilot は会話を自動的に保存します。後のレッスンで instruction を更新したり agent を追加したりした後は、`copilot --resume` を実行すると同じ機能会話と branch に戻れます。

## まとめと次のステップ

おめでとうございます。このレッスンでは、次のことを行いました。

- npm で GitHub Copilot CLI を install しました。
- GitHub account で認証しました。
- workshop repository を信頼し、短い会話を試しました。
- 組み込みの GitHub MCP server でフィルタリング issue を見つけました。

次は[最初の小さな変更を始め][next-lesson]、Copilot CLI でゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot CLI を install する][install-cli]
- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI command reference][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
