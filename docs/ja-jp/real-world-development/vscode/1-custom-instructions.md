---
title: "演習 1 - Custom instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、その情報を利用できるようにします。Copilot に特定のコンテキストを伝える方法はいくつかあります。その中でも重要なのが、コード生成の指針となる [instruction file][instruction-files] です。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位で適用される instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- *現在の* instruction を使って、フィルタリング用の最初のデータ スライス（publishers helper）を生成します。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加します。
- 同じ prompt を再実行し、生成コードが新しい標準を取り入れる様子を確認します。
- 次の演習で Copilot が最新の指示を使えるよう、instruction の更新とフィルタリングの最初の実装を `main` に commit します。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は非決定的です。この演習の目的は、instruction の更新後に振る舞いがどう変化するかを見ることであり、出力を 1 文字ずつ一致させることではありません。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のようなものです。

- データ レイヤーには必ず unit test を用意します。
- UI はダーク モードにし、モダンな印象にします。
- コードのドキュメントには TSDoc の doc comment を使います。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使うと、Copilot にこれらのプラクティスに沿って作業するための情報を渡せます。

### Custom instructions

Custom instruction を使うと、コンテキストや好みを伝えて、Copilot がコーディング スタイルや要件を理解しやすくできます。コーディング規約、使用するライブラリ、追加したいコメントの種類などを指定できます。リポジトリ全体に適用する instruction のほか、特定のファイル種別に適用するタスク単位のコンテキストも作成できます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の instruction file です。使用する技術スタック、開発対象の概要、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語、UI component の作成、unit test の追加などに関するガイドラインを記載できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は [AGENTS.md や CLAUDE.md][custom-instructions-support] など、ほかの標準に基づく instruction file もサポートしています。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成方法を詳しく説明することは、このワークショップの範囲外です。サンプル プロジェクトには、代表的な方法が含まれています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、開発対象、プロジェクト構成、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに関する具体的な指示に使います。
- 自然な言葉で明確に書き、望ましいコードと望ましくないコードの例を示します。

Instruction file の作り方や AI の使い方に唯一の正解はありません。実際に試し、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file のセットを用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの instruction file があります。
>
> Copilot に instruction file を生成してもらうこともできます。各環境で手順は異なります（たとえば、VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。該当するレッスンで手順を説明します。
>
> template や出発点を探している場合は、instruction file、custom agent などのリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

このリポジトリに含まれる instruction file を読みます。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** に関するガイダンスも確認してください。これらの指示は Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro file、Drizzle データ レイヤー、test などに関する instruction file があることを確認してください。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドには、指示の適用対象を決める glob パターンが設定されています。この例では、`**/*.test.ts` に一致する TypeScript の test file が対象です。
5. このプロジェクトの unit test 作成に特化した指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。`unit-tests.instructions.md` など、ほかの instruction file やプロジェクト内の file へのリンクを確認します。これにより、大きな instruction を小さな再利用可能な単位に分け、Copilot が従う例を示せます。ここに記載されたパスは、リポジトリのルートではなく instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、現在のコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ここでは変更用のブランチを作成し、ベスト プラクティスに従います。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドでブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## Instruction の更新前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。mode と model は演習によって異なります。それぞれ必要な設定を案内します。

Custom instruction の影響を確認するため、まず現在の instruction file の状態で prompt を送ります。後で instruction を更新し、同じ prompt を再送信して違いを見ます。

1. 前の演習で開いた editor tab を閉じ、Copilot に渡すコンテキストを整理します。
2. `src/lib/publishers.ts` を開き、helper を配置する場所を Copilot に知らせます。
3. Chat ビューの agent dropdown で **Agent** を選択し、Copilot が file を変更できるようにします。

   ![Chat ビューで agent picker を選択する画面](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。helper と test など、複数の file が変更されることがあります。
6. 提案された helper が型付き関数で、最初の引数に `db` client を受け取り、publisher の型付き配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc の doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。重要なのは、instruction 更新後に一貫性が向上することです。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` にプロジェクト全体の情報を記載して、コード提案の質を高めます。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング標準は記載されていますが、コード内ドキュメントのルールがありません。
3. 既存の標準の直下に、次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> Instruction file はリポジトリ全体への指示として `.github/copilot-instructions.md` に配置するか、言語や file 種別、タスクに応じて `*.instructions.md` として作成できます。ここで追加した doc comment のようなプロジェクト全体の標準は、リポジトリ レベルの file に記載します。

## Prompt を再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を開き、Copilot が対象 file に注目するようにします。
3. 先ほどと**同じ prompt** を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc の doc comment があることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで、Copilot に新しいプロジェクト標準を伝え、次の演習で使う実際のコードに適用できました。

## Instruction とブランチを commit して push する

Instruction file もほかの file と同様に source control で管理します。変更をリポジトリに反映しましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. `git status` を実行し、instruction の変更と helper が存在することを確認します。

   ```bash
   git status
   ```

3. instruction の更新と helper の作成で Copilot が変更した file を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の変更（例: test）が表示された場合は、それらの file も追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## Pull request を作成してマージする

ブランチを push したら、Copilot に関連するバックログ issue を探させ、issue を閉じる pull request (PR) を作成し、マージを依頼します。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼する最初の演習です。template では GitHub のツールがあらかじめ接続されています。Copilot が初めて使うとき、VS Code で GitHub へのサインインが求められることがあります。案内に従って許可してください。接続の仕組み（Model Context Protocol）は後の演習で扱います。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する issue を探し、現在のブランチから PR を作成して、instruction の更新と今後のフィルタリング作業向け publishers helper の土台の両方を説明するよう Copilot に依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. GitHub の操作を許可するよう Copilot から求められた場合は、要求内容を確認して適切に **Allow** を選択します。
5. PR が作成されたら、次の prompt でマージし、ローカル ブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作と shell command の実行を許可するよう Copilot から求められた場合は、内容を確認して適切に許可します。

これで、GitHub Copilot の支援を受けて pull request を作成し、マージできました。

## まとめと次のステップ

この演習では、Copilot が instruction file からどのようにコンテキストを取得するかを確認し、Copilot Chat in VS Code を使って次のことを行いました。

- 既存の instruction に基づいてコード生成 prompt を送り、Copilot の提案を確認しました。
- `.github/copilot-instructions.md` に新しいリポジトリ標準を追加しました。
- 同じ prompt を再送信し、提案されたコードが新しい標準を取り入れることを確認しました。
- instruction の更新と helper の土台を `main` に commit し、次の演習で使えるようにしました。

次は [agent mode][next-lesson] で instruction を利用し、複数の file を変更して新しい機能を追加します。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [Custom instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot の custom instruction をよりよく書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Instruction file などを集めた Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
