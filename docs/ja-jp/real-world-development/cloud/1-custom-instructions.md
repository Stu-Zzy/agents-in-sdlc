---
title: "演習 1 - Custom instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、その情報を利用できるようにします。[Instruction file][instruction-files]を使うと、Copilot に「何を」するかだけでなく、「どのように」進めるかも伝えられます。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位で適用される instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後の prompt を比較しません。Copilot cloud agent は GitHub issue を非同期で処理するため、影響をリアルタイムで並べて示すのは難しいためです。このハーネスの後半で cloud agent が作成する pull request をレビューするときに、instruction file の影響を確認できます。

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

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の instruction file です。使用する技術スタック、開発対象の概要、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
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
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどに関する instruction file があることを確認してください。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドには、instruction の適用対象を決める glob パターン（リポジトリのルートからの相対パス）が設定されています。この例では、`**/*.test.ts` に一致する TypeScript の test file が対象です。
5. このプロジェクトの unit test 作成に特化した指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。`unit-tests.instructions.md` などのほかの instruction file や、プロジェクト内の既存ファイルへのリンクがあります。大きな指示を再利用しやすい単位に分け、Copilot が従う例を示せます。ここに記載されたパスは、リポジトリのルートではなく instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、現在のコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

ここで行う編集は、TSDoc の doc comment とファイル レベルのコメント ヘッダーを追加する、プロジェクト全体のルールです。後の演習で issue を割り当てるとき、cloud agent がこのルールを読み取ります。

編集の前に、作業用のブランチを作成します。cloud agent は issue の対象ブランチから instruction を読み取りますが、変更を整理して commit するためにブランチを使います。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。コーディング標準を明記して、コード提案の質を高めましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング標準は記載されていますが、コード内ドキュメントのルールがありません。
3. 既存の標準の直下に、次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc の doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> Instruction file は、リポジトリ全体への指示として `.github/copilot-instructions.md` に配置するか、言語やファイル種別、タスクに応じて `*.instructions.md` として作成できます。ここで追加した doc comment のようなプロジェクト全体の標準は、リポジトリ レベルのファイルに記載します。

## Instruction の更新を commit、push、merge する

Cloud agent は、issue の対象ブランチから instruction file を読み取ります。次の演習では cloud agent が `main` からブランチを作成するため、追加した instruction を `main` に反映してください。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に pull request を作成し、マージします。これで次の演習で cloud agent が instruction を読み取れるようになります。

> [!TIP]
> このワークショップでは、`main` に直接作業して commit してもかまいません。ブランチを使う手順は、実際のプロジェクトでの進め方に合わせたものです。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がどのようにコンテキストを取得するかを確認し、リポジトリ全体に適用する標準を追加しました。残りのハーネスで cloud agent が作成する pull request をレビューすると、この標準がどのように使われるかを確認できます。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [Custom instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot の custom instruction をよりよく書くための 5 つのヒント][copilot-instructions-five-tips]
- [Instruction file などを集めた Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
