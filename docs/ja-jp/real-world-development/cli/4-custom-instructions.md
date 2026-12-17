---
title: "レッスン 4 - Custom instructions で Copilot を導く"
description: "リポジトリ instruction を確認し、ドキュメント標準を追加して、フィルタリング機能に適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進める必要がある場合、そのガイダンスを Copilot が利用できるようにします。[Instruction file][instruction-files]には、求めるコードの構成方法などを記載できます。フィルタリング機能を実装したので、Copilot が使った instruction を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリ instruction とパス単位の instruction file が agent にどのように伝わるかを確認します。
- instruction file を更新し、コーディング標準を適用します。
- Instruction file がコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のようなものです。

- コメントはコードの内容を言い換えるのではなく、意図や分かりにくい判断を説明します。
- `db/` と `src/lib/` の exported function は、目的、引数、戻り値を TSDoc/JSDoc で文書化します。`db` の注入可能な引数がある場合はそれも説明します。
- 再利用可能な Astro component は `Props` の契約を文書化し、関連コードが変わったらコメントも更新します。
- 既存の format と lint のガイダンスを維持します。

Instruction file を使うことで、Copilot がこれらのプラクティスに沿ってタスクを進められるようにします。

## Instruction file

Custom instruction を使うと、コンテキストや好みを伝えて、Copilot がコーディング スタイルや要件を理解しやすくできます。コーディング規約、使用するライブラリ、追加したいコメントの種類などを指定できます。リポジトリ全体に適用する instruction のほか、特定の file 種別やタスクに適用する instruction も作成できます。

主な種類は次の 2 つです。

- `.github/copilot-instructions.md` は、リポジトリに対するすべてのリクエストに送信される単一の instruction file です。ほとんどのリクエストに適用するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、言語、file 種別、タスクに関するガイドラインを記載します。

> [!NOTE]
> ほかの instruction 形式への対応は環境によって異なります。利用前に [custom instructions support reference][custom-instructions-support]を確認してください。

## プロジェクトの custom instruction file を確認する

starter project にはいくつかの instruction file があらかじめ用意されています。変更の影響を確認するため、まず内容を見てみましょう。

1. Codespace に戻ります。
2. Codespaces editor で（terminal ではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの説明とコーディング ガイダンスを確認します。これらの指示は、この repository で Copilot と行うすべてのやり取りに適用されます。
4. `.github/instructions` folder を開きます。Astro file、Drizzle データ レイヤー、test などの instruction を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が対象 file を指定する glob pattern であることを確認します。
6. `.github/instructions/drizzle.instructions.md` にある、ほかの instruction file と project file への link を確認します。これにより、指示を小さな再利用可能な file に分け、Copilot に例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

starter project の instruction file を改善するため、`copilot-instructions.md` に TypeScript の TSDoc comment に関するルールを追加します。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の bullet として、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

file は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時に repository instruction を読み込みます。更新を保存したら、フィルタリングの会話を終了して再開し、機能のコンテキストを保ったまま新しい指示を読み込ませます。

1. フィルタリングの会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動的に保存します。
2. repository root の `game-filters-cli` branch で、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   一覧が表示された場合はフィルタリングの会話を選択し、`game-filters-cli` branch が checkout されていることを確認します。
3. Copilot に、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript file を確認します。新しい TSDoc comment が追加され、コードを正確に説明していることを確認してください。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリ instruction とパス単位の instruction file を確認しました。
- instruction file を更新してコーディング標準を適用しました。
- instruction file がコードに与える影響を確認しました。

次は [quality-checks skill をカスタマイズして実行し][next-lesson]、lint と test を一貫して実行します。

## リソース

- [Copilot CLI の custom instruction を追加する][instruction-files]
- [Custom instructions support][custom-instructions-support]
- [Custom instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
