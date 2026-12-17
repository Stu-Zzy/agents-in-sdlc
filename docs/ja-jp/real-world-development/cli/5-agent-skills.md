---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、報告形式をカスタマイズしてフィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、手動でコードを確認したり、instruction file を使って標準に従わせたりする作業があります。では、test、lint、ほかの continuous integration (CI) の作業はどうでしょうか。

このような作業には **agent skill** が適しています。Skill を使うと、こうした操作を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果の報告形式をカスタマイズします。
- Skill を再読み込みして実行します。

## シナリオ

Tailspin Toys は unit test、lint、type check に `quality-checks` skill を使っています。チームは、結果を読みやすくするため、報告形式を改善したいと考えています。

## Instruction、script、resource

Agent skill は、再利用可能なタスクの指示、実行可能な script、補助 resource をまとめておき、agent が必要に応じて読み込む仕組みです。Skill は、skill 名の folder と、その中の `SKILL.md` file で構成されます。Markdown file には、skill の名前と説明を定義する frontmatter、skill の概要、呼び出すべき状況についてのガイダンスを記載します。folder に script やほかの resource を含むサブ folder を追加することもできます。

> [!NOTE]
> Skill に追加の folder や file は必須ではありません。Tailspin Toys の `quality-checks` skill は既存の project command を使うため、`SKILL.md` だけで構成されています。

Skill は、チームで共有・再利用するためにプロジェクトの `.github/skills` folder に置くことも、ユーザーの skill folder `~/.copilot/skills` に置くこともできます。

## Skill を確認する

Tailspin Toys のチームが unit test、lint、type check の実行用に作成した `quality-checks` skill を確認します。

1. Codespace に戻り、Codespaces editor で `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。説明により、Copilot は skill を呼び出すタイミングを判断できます。
3. 指示を読み、test と lint の手順をどのように案内しているか確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Skill は Copilot CLI から直接、または自然言語で呼び出せます。skill に 3 種類の check を実行するよう依頼します。

1. Interactive mode のフィルタリング会話に戻ります。
2. 次の prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示される報告を確認します。

## 報告をカスタマイズする

実行した内容、成功したかどうか、tool が報告した内容をまとめた、より明確な報告に改善します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションを file の末尾に追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. file は自動的に保存されます。

## 更新した skill を実行する

変更した skill は、会話を再起動せずに Copilot CLI へ再読み込みできます。更新後の動作を確認しましょう。

1. 次の command を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと同じ prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後の報告を確認し、最初の結果と比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- unit test、lint、type check 用の `quality-checks` skill を確認しました。
- 結果の報告形式をカスタマイズしました。
- Skill を再読み込みして実行しました。

この変更はフィルタリング機能の PR に含まれます。次は [Playwright MCP server][next-lesson] を使って Copilot にサイトを操作させます。

## Skill の例

次の community example は参考資料であり、追加の課題ではありません。

- [Agent Skills specification][skill-spec]
- [コントリビューション workflow: `make-repo-contribution`][contribution-example]
- [要件文書: `prd`][prd-example]
- [図と export script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
