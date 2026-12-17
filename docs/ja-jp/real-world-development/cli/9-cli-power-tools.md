---
title: "レッスン 9 - Copilot CLI の便利な slash command"
description: "コンテキストの管理、model の選択、session の共有、cloud agent への任意の委任に使う slash command を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI には、操作用の slash command が多数あります。高度な機能、内部情報、追加の設定を利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。このレッスンでは、ほかの便利な command を確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` で、Copilot が会話のコンテキストを管理する方法を確認します。
- `/model` で、利用できる model を確認します。
- `/share` で session を export または共有する方法を学びます。
- 並行作業、worktree、cloud agent への委任に使う任意の command を確認します。

## シナリオ

CLI の主要な workflow は完了しました。次は、コンテキストの管理、model の切り替え、session の共有、[Copilot cloud agent][about-cloud-agent] への任意の委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

大きく複雑なタスクに取り組むと、model の最大 context window に近づくことがあります。Copilot CLI は必要に応じて会話を自動 compact します。また、slash command でコンテキストを確認したり、手動で compact したりできます。

1. Codespace に戻り、Copilot CLI が起動していない場合は repository root から起動します。
2. 次の command を入力します。

   ```plaintext
   /context
   ```

3. model、現在の token 使用量、system instruction、tool、message、空き領域へのコンテキストの割り当てを確認します。
4. 次の command で会話を compact します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力し、結果を比較します。会話が短い場合は、大きな違いが見られないことがあります。

> [!NOTE]
> context window がいっぱいになると、Copilot CLI は自動的に compact します。タイミングを選びたい場合は `/compact` を使います。関係のないタスクに切り替える場合は、`/clear` または `/new` で新しい会話を開始します。

## Model を選択する

Model ごとに得意分野が異なり、開発者によって好みも異なります。Copilot CLI では、model を一覧表示して選択できます。

1. 次の command を入力します。

   ```plaintext
   /model
   ```

2. 利用可能な model と使用量に関する情報を確認します。
3. 現在の model を使い続けるか、別の model を選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## Session を共有する

チームで協力して学びを共有すると、AI tool の使い方を改善できます。`/share` は、session を Markdown または HTML file に export したり、共有可能な link を作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、インストール済み version の `/share` option を確認します。
2. session を共有する場合は、用途に合った出力先を選択します。たとえば `/share file` はローカルに Markdown file を作成します。
3. export した内容を送信または公開する前に確認します。Session export には prompt、応答、プロジェクトの詳細が含まれることがあります。

Link や gist の公開は任意です。チームが共有するつもりのない repository や会話の内容は公開しないでください。

## 任意: 作業を並行化または委任する

ワークショップの主要な作業は完了しました。Copilot CLI には、大きなタスクに役立つ次の command もあります。

- `/fleet` は、独立した小タスクを subagent に割り当て、並行して実行できます。
- `/worktree` は、別のタスク用に分離された Git worktree を作成できます。
- `/delegate` は、Copilot cloud agent にタスクを送り、非同期処理を依頼できます。完了後に pull request が作成される場合があります。

これらの command は追加の worktree やリモート作業を作る場合があるため、任意の内容です。試す場合は、範囲の明確な新しいタスクから始め、通常の workflow で結果をレビューしてください。非同期 agent 作業を詳しく知りたい場合は、[cloud agent workshop][cloud-workshop]に進みます。

## まとめと次のステップ

Copilot CLI の slash command を使うと、設定を変更したり、session を共有したり、内部で起きていることを確認したりできます。このレッスンでは、次のことを行いました。

- `/context` と `/compact` で、Copilot が会話のコンテキストを管理する方法を確認しました。
- `/model` で、利用できる model を調べました。
- `/share` で session を export または共有する方法を学びました。
- 並行作業、worktree、cloud agent への委任に使う任意の command を確認しました。

Copilot CLI には、ほかにも多くの slash command と機能があります。次は[ここまでの内容を振り返り][next-lesson]、学習を続ける方法を確認しましょう。

## リソース

- [Copilot CLI command reference][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
