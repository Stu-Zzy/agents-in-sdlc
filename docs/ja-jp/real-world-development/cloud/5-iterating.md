---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot と協力してユーザー体験の改善や機能追加に取り組みました。コードにドキュメントを追加し、関連ゲーム機能を作成し、ハイ コントラストとライト モードを含むアクセシビリティ機能を実装するよう Copilot に依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、改善しましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チーム全体にレビューを依頼する前に、GitHub Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認しましょう。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期で、監視されていない状態でもタスクを実行します。そのため、安全性を保つために次の制約があります。

- Copilot はリポジトリへの読み取りアクセス権を持ち、書き込みは作業用ブランチに限られます。
- Cloud agent は GitHub Actions 内で動作し、作業用の独立した一時環境を作成します。
- GitHub Actions workflow の実行には、人による承認が必要です。
- MCP server などの[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が作成した最初の pull request (PR) を確認します。リポジトリのコードにドキュメントを追加する変更です。github.com の標準的な PR 画面を使います。

> [!NOTE]
> PR に、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。Copilot は外部 MCP server などの外部リソースへのアクセスが既定で制限されているため、これは**想定どおり**です。必要であれば、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com で自分のリポジトリを開きます。
2. **Pull Requests** を選択します。
3. **Add missing documentation** など、ドキュメント追加に関する PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が付いています。作業が完了するまで待ちます。数分かかることがあるため、その間にこれまでの内容を振り返ってください。

4. PR の準備ができたら **Files changed** タブを選択し、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc の doc comment など、新たに追加されたドキュメントを確認します。変更内容は状況によって異なります。演習 2 で確認した custom instruction file に由来する TSDoc、TypeScript 規約、コメント ヘッダーを確認してください。
6. 内容を確認したら **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示があるか確認します。
8. 承認待ちの workflow があれば、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションで workflow が開始されます。単一の Astro アプリのプロジェクト チェックが成功することを確認します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR で Copilot とやり取りする方法は一方向ではありません。チーム メンバーと同じように PR のコメントやコードの inline comment で Copilot にメンションできます。Copilot はコメントを確認し、対応するセッションを開始します。結果は予測できないため、必ず同じ結果になる指示はありません。たとえば、次の変更を依頼できます。

- 各コード ファイルの先頭に、役割を短く説明するコメント ヘッダーを追加する。
- TypeScript と Astro file に TSDoc の doc comment を追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上記の例などを参考に、**@copilot** を付けたコメントで変更を依頼します。
2. **View Session** を選択し、Copilot が作業する様子を確認します。Copilot は変更用に新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、新しい commit が PR に追加されます。
5. **Files changed** タブを選択し、変更をレビューします。

納得できるまで反復して構いません。内容に問題がなければ、draft PR をレビュー可能な状態にして `main` ブランチにマージします。

![PR をレビュー可能な状態にする画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue について、Copilot が作成した PR を確認します。

1. github.com でリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、関連ゲームに関する PR を開きます。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. workflow の承認待ちを示す表示があるか確認します。
7. 承認待ちの workflow があれば **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR の checks セクションに workflow が追加されます。すべて成功することを確認します。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。`<branch-name>` を Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot は関連ゲーム機能を実装しました。たとえば、表示する関連ゲームの数を変更したり、TSDoc やコメント ヘッダーを追加したりするよう、PR の **Conversation** タブから `@copilot` に依頼できます。関連ゲームの issue は custom instruction を更新する**前**に割り当てたため、指示の追加も依頼できます。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用 custom agent で実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で mission control から追加依頼したライト モードの両方が含まれます。

1. github.com でリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、ハイ コントラスト モードに関する PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が表示されます。作業完了まで数分待ちます。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 次の点に注意して実装を確認します。
   - 表示モードを切り替える UI component。
   - 利用者の設定を保存する local storage の使用。
   - ハイ コントラスト モードとライト モードの CSS またはスタイルの変更。
   - ARIA label やキーボード操作などのアクセシビリティ属性。
   - モード切り替えを管理する JavaScript/TypeScript code。
6. 内容を確認したら **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示があるか確認します。
8. 承認待ちの workflow があれば、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションで workflow が成功することを確認します。
10. **任意:** Copilot が作成したブランチに Codespace で切り替え、アクセシビリティ機能を手動でテストできます。`<branch-name>` をブランチ名に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリを起動し、ハイ コントラストとライト モードの切り替えが動作し、ページを再読み込みしても設定が維持されることを確認します。

アクセシビリティ custom agent が、アクセシビリティのベスト プラクティスに沿って機能を実装するよう Copilot を導いたことが分かります。改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — さらにタスクを委任する

Cloud agent は、実際のバックログ項目を割り当てて別の作業に取り組めるときに力を発揮します。いくつか issue を作成して Copilot に割り当ててみましょう。たとえば次のような作業があります。

- ゲーム詳細ページに backer の問い合わせフォームを作る。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。ここまでに、次のことを行いました。

- **リポジトリの custom instruction file を確認**し、cloud agent の出力に反映される内容を学びました。
- **issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期の作業を確認しました。
- **アクセシビリティ用 custom agent を作成して利用**し、ハイ コントラストとライト モードを追加しました。
- **Copilot agents ページを mission control として使い**、セッションを監視して作業中に方向を調整しました。
- **cloud agent の pull request をレビューして反復**し、`@copilot` に変更を依頼し、workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスはこれで完了です。Copilot agent の機能をさらに確認する場合は、ほかのハーネスにも取り組めます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot mode、agent skill、QA agent、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルから変更をレビューします。

自分のリポジトリでは、次の作業も試せます。

- リファクタリングや test coverage の issue を cloud agent に割り当てます。
- 別の分野に特化した custom agent を作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow に関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
