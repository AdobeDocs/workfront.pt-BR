---
product-area: projects
navigation-topic: manage-tasks
title: Copiar e Duplicar Tarefas
description: Você pode copiar uma tarefa de um projeto para outro ou duplicar uma tarefa dentro do mesmo projeto.
author: Alina
feature: Work Management
exl-id: daf89062-cf58-4c39-83ff-727d969a9630
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/4woD6-qOZKqPQvGDYALAku7uX3-wD90jxj58zAjc2N0
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1937'
ht-degree: 2%
---
# Copiar e duplicar tarefas

Você pode copiar uma tarefa de um projeto para outro ou duplicar uma tarefa dentro do mesmo projeto.

É possível copiar ou duplicar uma ou várias tarefas ou tarefas pai de cada vez.

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront</td> 
   <td> <p>Qualquer</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licença do Adobe Workfront</td> 
   <td> <p>Padrão</p> 
   <p>Trabalho ou maior</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurações de nível de acesso</td> 
   <td> <p>Editar acesso a tarefas e projetos</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Permissões de objeto</td> 
   <td> <p>Gerenciar permissões para uma tarefa</p> <p>Contribute ou tem permissões mais altas para o projeto</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

Para obter mais informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Current license: Standard</p> 
   Or
   <p>Legacy license: Work or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to Tasks and Projects</p> <p><b>NOTE</b>
   
   If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information on how a Workfront administrator can modify your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a task</p> <p>Contribute or higher permissions to the project</p> 
   <p>For information on requesting additional access, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Considerações para copiar tarefas

Considere o seguinte ao copiar uma tarefa:

* Ao copiar uma tarefa de um projeto para outro, as datas da tarefa podem ser recalculadas. O recálculo levará em consideração o cronograma que o novo projeto usa e as informações de Cronograma de início do projeto.
* Formulários personalizados são copiados com a tarefa. As informações nos campos personalizados são transferidas para as tarefas copiadas somente quando você seleciona copiar Dados Personalizados ao copiar a tarefa.
* Você tem a chance de optar por copiar alguns itens associados à tarefa para a tarefa copiada durante o processo de cópia. No entanto, por padrão, os seguintes objetos não são transferidos para a tarefa copiada:
  * Problemas
  * Horas registradas
  * Comentários do usuário <!--not sure about this, enable only if requested by users and verified by Product: System activity comments transfer to the new task if they relate to information that you specifically select to be copied. For example, if you select to copy Expenses to the new task, system comments that identify adding expenses to the task will transfer to the copied task. -->
* Os seguintes itens são movidos para a tarefa copiada por padrão:

  * As etapas são transferidas para a tarefa copiada e removidas da tarefa original.
  * As subtarefas são transferidas para a nova tarefa.

* É possível copiar uma tarefa de cada vez ou várias tarefas de cada vez ao editar tarefas em uma lista.

* Quando sua organização usa o armazenamento herdado do Workfront e o armazenamento em nuvem do Adobe, você pode copiar tarefas entre projetos que usam o mesmo modelo de armazenamento. Você também pode copiar tarefas de um projeto de armazenamento herdado do Workfront para um projeto de armazenamento em nuvem do Adobe. Não é possível copiar tarefas de um projeto de armazenamento na nuvem do Adobe para um projeto de armazenamento Workfront herdado.

  Para obter mais informações, consulte [Portabilidade de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) em [O que há de diferente no armazenamento na nuvem da Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* Ao copiar uma tarefa de um projeto de armazenamento herdado do Workfront para um projeto de armazenamento em nuvem do Adobe:

  * As subtarefas estão incluídas na cópia.
  * Documentos, pastas de arquivos, provas e aprovações de trabalho não são copiados.
  * Comentários e anexos de documentos em comentários não são copiados.

  O Workfront renomeia automaticamente a tarefa copiada e suas subtarefas se os nomes não seguirem as regras de nomenclatura do Adobe Cloud Storage.

  Para obter mais informações, consulte [Regras de nomenclatura de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) em [O que há de diferente no armazenamento na nuvem do Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Copiar tarefas em uma lista {#copy-tasks-in-a-list}

1. Vá para o projeto que contém a(s) tarefa(s) que deseja copiar.

   Ou

   Ir para um relatório de tarefa.

1. (Condicional) Clique em **Tarefas** no painel esquerdo, se você tiver aberto o projeto que contém as tarefas.
1. Clique no ícone **Modo do Plano** ![Modo da lista ou no ícone do modo de salvamento](assets/qs-list-mode-or-save-mode-icon-small.png) e verifique se a opção **Salvamento automático** está habilitada.

   ![Ícone de salvamento automático ligado e realçado](assets/autosave-icon-on-highlighted-350x202.png)

   >[!IMPORTANT]
   >
   >Você pode copiar tarefas em uma lista somente quando salva automaticamente suas alterações. Para obter informações sobre como salvar opções ao editar tarefas, consulte [Editar tarefas em uma lista](../../../manage-work/tasks/manage-tasks/edit-tasks-in-a-list.md).

1. Select a(s) tarefa(s) que deseja copiar e siga um destes procedimentos:

   * Clique no **Mais menu** na parte superior da lista de tarefas e clique em **Copiar para**.
   * Clique com o botão direito do mouse nas tarefas selecionadas e clique em **Copiar para**.
   * Ao selecionar uma tarefa, clique no ícone ![Mais **do menu** Mais na lista de tarefas](assets/more-icon-task-list.png) ao lado do nome da tarefa na lista e clique em **Copiar para**.

   ![Copiar tarefa na lista](assets/copy-task-in-list-nwe-350x131.png)

1. Continue copiando a tarefa, conforme descrito na seção [Copiar uma tarefa no nível da tarefa](#copy-a-task-at-the-task-level), começando com a Etapa 4.

   <!--
      (NOTE: is this still accurate?!)
   -->

## Copiar uma tarefa no nível da tarefa {#copy-a-task-at-the-task-level}

Além de copiar tarefas em uma lista de tarefas, você também pode copiar uma tarefa depois de abri-la.

1. Encontre uma tarefa em seu sistema Workfront procurando por ela.
1. Clique no nome da tarefa para abri-la.
1. Clique no menu suspenso **Mais** ![Mais menus](assets/qs-more-menu.png) ao lado do nome da tarefa e clique em **Copiar para**.

   ![Opção Copiar Tarefa para no nível da tarefa](assets/taskcopy-to-at-the-task-level-nwe-350x200.png)

   A caixa Copiar Tarefa é exibida.

1. (Opcional) Atualize o **Nome da tarefa**.

   >[!TIP]
   >
   >Este campo fica esmaecido e não é editável ao selecionar para copiar várias tarefas em uma lista. Você pode passar o mouse sobre o campo Nome da tarefa e uma lista de todas as tarefas selecionadas é exibida.
   >
   >![Caixa Copiar tarefa em várias tarefas](assets/copy-task-multiple-tasks-box-with-list-of-task-names-nwe-350x130.png)

1. Digite o nome do **Projeto de destino** para o qual você deseja copiar a tarefa no campo **Projeto de destino do Select**.

   >[!TIP]
   >
   >* O nome do projeto diferencia maiúsculas de minúsculas.
   >* Você também pode começar a digitar o número de referência ou inserir a ID do projeto. Isso pode ajudá-lo a distinguir entre projetos com nomes idênticos.
   >* Somente 100 projetos são exibidos na lista.

   O nome do projeto atual é exibido por padrão. Se quiser copiar a tarefa dentro do mesmo projeto, deixe esse campo inalterado.

1. (Condicional) Clique em **solicitar acesso** para solicitar acesso ao projeto, caso não tenha acesso ao projeto selecionado.
1. (Condicional) Continue a copiar a tarefa para o projeto de destino selecionado sem solicitar acesso se tiver acesso para adicionar tarefas a uma das tarefas no projeto de destino.

   ![Copiar acesso de solicitação de tarefa do projeto](assets/copy-task-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Mensagens semelhantes serão exibidas se o projeto selecionado estiver com aprovação pendente, concluído ou inativo, quando o administrador do Workfront impedir a adição de tarefas a esses projetos. Para obter mais informações, consulte [Configurar preferências de projeto do sistema](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. Clique em **Opções** no painel esquerdo e desmarque os atributos de tarefa que você não deseja copiar com a tarefa. Todas as opções são selecionadas por padrão.

   >[!TIP]
   >
   >Selecionar e desmarcar **Select all** desmarca todas as opções.

   Desmarque as opções a seguir para não transferi-las para a tarefa copiada. A tabela a seguir descreve o que acontece quando as opções são desmarcadas:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Dt Restr</td> 
      <td> <p>A restrição da tarefa é definida como O Mais Breve Possível ou O Mais Tarde Possível com base na configuração do Modo de Cronograma do projeto.</p> <p> Quando selecionada, a restrição atual da tarefa é transferida para a tarefa copiada. </p> <p>Nota: Ao mover ou copiar uma tarefa com restrições específicas de data para outro projeto e as datas de restrição da tarefa estiverem fora das datas do novo projeto, a Restrição de Tarefa será alterada para O Mais Breve Possível ou o Mais Tarde Possível ou as datas de Início Planejado ou de Conclusão Planejada dos projetos serão ajustadas. Alguns exemplos de restrições específicas de data são: Deve iniciar em, Deve terminar em, Não iniciar antes de, Não iniciar depois de, etc. Para obter informações sobre restrições de tarefa e como restrições de tarefa ou datas de projeto podem ser afetadas, consulte <a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">Visão geral de Restrição de Tarefa</a> e procure uma restrição específica.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Atribuições</td> 
      <td> <p>Todas as atribuições são removidas da tarefa. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Processo de aprovação</td> 
      <td><p>Todos os processos de aprovação são removidos da tarefa.</p>
      <p>Quando você copia uma tarefa de um projeto de armazenamento herdado do Workfront para um projeto de armazenamento em nuvem do Adobe, essa opção é desmarcada e indisponível.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Progresso</td> 
      <td>O status da tarefa é New. Caso contrário, a tarefa copiada manterá o status da tarefa existente.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Informações financeiras</td> 
      <td>As informações financeiras da tarefa são removidas.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Todos os predecessores</td> 
      <td> <p>Isso significa que as dependências não serão transferidas para as tarefas copiadas. </p> <p>Quando selecionados, os predecessores dentro do grupo de tarefas copiadas são preservados, outros são excluídos.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Documentos</td> 
      <td> <p>Os documentos anexados à tarefa não são transferidos para a tarefa copiada. Isso inclui versões, provas e documentos vinculados.</p> <p>Isso não inclui aprovações de documentos. Aprovações de documentos nunca podem ser copiadas quando uma tarefa é copiada.</p>
      <p>Quando você copia uma tarefa de um projeto de armazenamento herdado do Workfront para um projeto de armazenamento em nuvem do Adobe, essa opção é desmarcada e indisponível.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Notificações de Lembrete</td> 
      <td>Os lembretes de tarefa não são transferidos para a tarefa copiada. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Despesas</td> 
      <td>As despesas registradas na tarefa não são transferidas para a tarefa copiada. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Permissões</td> 
      <td>O Workfront remove os nomes de todas as entidades exibidas na lista Compartilhamento da tarefa. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Dados personalizados</td> 
      <td> <p>Os valores dos campos personalizados são apagados e os formulários personalizados são transferidos para a tarefa copiada. </p> <p>Quando selecionados, os formulários e os valores dos campos personalizados são transferidos para a tarefa copiada. </p> </td> 
     </tr> 
    </tbody> 
   </table>

1. (Opcional) Clique em **Pai do Select** no painel esquerdo e selecione a tarefa no projeto de destino em que você deseja se tornar o pai da tarefa copiada.

   >[!TIP]
   >
   >Ao selecionar para copiar várias tarefas em uma lista, todas as tarefas selecionadas se tornarão as filhas da tarefa pai selecionada.

   O Select é um pai executando um dos procedimentos a seguir:

   * Na lista de tarefas, selecione um dos pais no plano de projeto.
   * Clique no ícone de pesquisa ![Ícone de pesquisa](assets/search-icon.png) e procure uma tarefa pai por nome.

   A tarefa é exibida na lista.

   ![Tarefa pai do Select ao mover uma tarefa com funcionalidade de pesquisa &#x200B;](assets/select-parent-when-moving-tasks-with-search-functionality-nwe-350x110.png)

1. Clique no botão de opção para o pai depois de encontrá-lo.

   Se você não selecionar uma tarefa pai, as tarefas serão copiadas como tarefas principais em vez de subtarefas e serão colocadas no final da lista de tarefas no projeto de destino.

1. Clique em **Copiar tarefa**

   Ou

   Clique em **Copiar tarefas** ao selecionar várias tarefas em uma lista.
   As tarefas copiadas agora estão no projeto especificado e são subtarefas da tarefa pai selecionada ou as últimas tarefas do projeto.

## Tarefas duplicadas

Você pode duplicar rapidamente uma tarefa em uma lista de tarefas, se precisar de uma tarefa idêntica no mesmo projeto.

* [Considerações sobre tarefas duplicadas](#considerations-for-duplicating-tasks)
* [Tarefas duplicadas](#duplicate-tasks)

### Considerações para duplicação de tarefas {#considerations-for-duplicating-tasks}

* Você pode duplicar uma tarefa em uma lista de tarefas somente quando a lista é classificada pelo número da tarefa.
* A nova tarefa terá o mesmo nome da tarefa original.
* Não é possível selecionar quais informações estão duplicadas para a nova tarefa. Quase todas as informações da tarefa original serão transferidas para a tarefa duplicada, incluindo o relacionamento principal, por padrão.
* Os itens a seguir não são transferidos para a nova tarefa:

  * Horas registradas
  * Notas
  * Problemas
  * Somente as predecessoras que estão no mesmo grupo de tarefas copiadas também são copiadas com suas tarefas sucessoras.

    **EXEMPLO**

    Por exemplo, se você copiar a Tarefa 2 e sua antecessora, a Tarefa 1, ao mesmo tempo, terá uma cópia da Tarefa 2 e uma cópia da Tarefa 1. A cópia da Tarefa 1 será a predecessora da cópia da Tarefa 2. Mas se você copiar apenas a Tarefa 2 sem copiar seu antecessor, sua cópia não terá antecessor.

* Quando você duplica uma tarefa pai, todas as tarefas filho também são duplicadas, mesmo quando as tarefas filho não estão selecionadas.
* É possível duplicar uma ou várias tarefas ao mesmo tempo.

  No entanto, não é possível duplicar várias tarefas que não são sequenciais ao mesmo tempo.

* Os marcos são movidos para a nova tarefa e removidos da tarefa original.

### Tarefas duplicadas

1. Vá para o projeto que contém a(s) tarefa(s) que deseja duplicar.
1. Clique em **Tarefas** no painel esquerdo.
1. Siga um destes procedimentos:

   * (Condicional) Clique no ícone **Modo de Plano** ícone ![Modo de lista ou ícone pequeno do modo de salvamento](assets/qs-list-mode-or-save-mode-icon-small.png) e verifique se a opção **Salvamento automático** está habilitada, selecione as tarefas que deseja duplicar e clique no menu **Mais** ![Mais menu](assets/qs-more-menu-29x11.png) > **Duplicar**.

     ![Tarefas duplicadas no item de menu de lista](assets/duplicate-tasks-in-list-nwe-350x196.png)

   * (Condicional) Clique no ícone **Modo de Plano** ícone ![Modo de lista ou ícone pequeno do modo de salvamento](assets/qs-list-mode-or-save-mode-icon-small.png) > **Salvamento manual** > **Padrão** ou **Planejamento de Linha do Tempo** e faça o seguinte:

     1. Select a(s) tarefa(s) que deseja duplicar e clique em **Duplicar**.
     1. (Opcional) Clique em **Desfazer** para reverter suas alterações e não duplicar as tarefas.
     1. (Opcional e condicional) Clique em **Refazer** se você já clicou em **Desfazer** para manter as alterações e duplicar as tarefas.

     1. Clique em **Salvar** para salvar as alterações.

        As tarefas são duplicadas e adicionadas ao mesmo projeto que as tarefas originais.
