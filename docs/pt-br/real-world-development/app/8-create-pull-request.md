---
title: "Lição 8: Crie e mescle o PR da funcionalidade"
description: "Revise em conjunto a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora, revise tudo em conjunto e abra um pull request. Você mesmo mesclou o PR das avaliações por estrelas; desta vez, usará o **Agent Merge** para gerenciar o processo.

> [!NOTE]
> Normalmente, dividiríamos a funcionalidade, as atualizações das instruções, a atualização da skill e o agente de QA em alguns PRs separados. Para simplificar o workshop, mantivemos todo o fluxo de trabalho de filtragem e qualidade em uma sessão e branch, e incluiremos todo esse trabalho neste PR.

Nesta lição, você:

- aprenderá o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem.
- inspecionará o PR completo da funcionalidade e as evidências de verificação.
- autorizará o Agent Merge somente depois da revisão e confirmará que o PR foi mesclado.

## Cenário

Durante o fluxo de trabalho da filtragem, você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora, a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização para mesclar sob o controle de quem desenvolve.

## Conheça o Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir um pull request no aplicativo GitHub Copilot. Quando você o habilita, a sessão do aplicativo lê o pull request e resolve o que estiver bloqueando a conclusão: corrige falhas nas verificações de integração contínua (CI), responde a comentários de revisão e faz rebase quando necessário. Depois, mescla o PR assim que o GitHub permite. O Agent Merge funciona em segundo plano, continua após reinicializações do aplicativo e é desativado quando o pull request é mesclado.

Até agora, você mesmo selecionou **Merge pull request**. O Agent Merge pode assumir essa responsabilidade, mas ainda é necessária sua autorização explícita para editar o código e mesclar. Revise as ações permitidas e o trabalho antes de conceder permissão para a mesclagem.

## Use o Agent Merge para gerenciar o PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo do PR.

1. Use o seletor de agentes para selecionar **Default agent**.
2. Selecione o menu suspenso ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Selecionar a opção no menu suspenso, por si só, não inicia o processo.

O Agent Merge iniciará o fluxo de trabalho. Ele:

- criará o pull request com título e descrição.
- se você iniciou a sessão por uma issue, fará referência à issue relacionada no corpo da descrição.
- fará rebase ou tratará possíveis conflitos de mesclagem com a branch de destino.
- acompanhará o processo de CI para garantir que todas as verificações sejam aprovadas.
- monitorará o PR em busca de comentários de outras pessoas desenvolvedoras ou da revisão de código do Copilot e fará atualizações para resolvê-los.
- poderá mesclar automaticamente o PR quando todas as etapas forem concluídas com sucesso.

Vamos permitir que o Agent Merge também mescle o PR depois que tudo for aprovado.

5. Revise o diff do PR e as evidências de verificação antes de conceder permissão para mesclar.
6. Selecione o menu suspenso ao lado de **Agent Merge**.
7. Confirme se há uma marca ao lado de **Merge pull request**.
8. Autorize explicitamente o agente a mesclar:

    ```plaintext
    Mescle o PR quando todas as verificações e aprovações obrigatórias forem concluídas com sucesso. Não ignore as proteções do repositório.
    ```

9. Acompanhe o progresso e resolva os bloqueios relatados. Antes de continuar, confirme que o status do PR é **Merged**; ter habilitado a permissão de mesclagem ou ter um agente em execução não confirma que a mesclagem foi concluída.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem as permissões ausentes. Resolva esses bloqueios antes de continuar.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento: geração de código, testes e validação e, agora, o processo do pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem.
- inspecionou o PR completo da funcionalidade e as evidências de verificação.
- autorizou o Agent Merge somente depois da revisão e confirmou que o PR foi mesclado.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma maneira mais completa de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
