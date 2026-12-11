---
product-area: agile-and-teams
navigation-topic: work-in-an-agile-environment
title: Gerenciar o backlog Agile
description: Tarefas e problemas podem ser atribuídos a uma equipe Agile e adicionados ao backlog dessa equipe como histórias, dependendo da metodologia Agile que a equipe está usando.
author: Courtney
feature: Agile
exl-id: 59660840-7ab8-482e-8b43-96b4a1ecc538
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/JjHAd2LRZNEfB-tWKHrMvT5DOroHf1jDJmLPPj-4-6M'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: be65ef36-43e4-48e1-a062-caa3778e15be
    internal-label: Agile
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 4%
---
# Gerencie a lista de pendências ágil

Os itens de trabalho a seguir podem ser atribuídos a uma equipe do Agile e adicionados ao backlog dessa equipe como histórias, dependendo da metodologia do Agile que a equipe está usando:

* **[!UICONTROL Equipes Agile de Scrum]:** tarefas e problemas podem ser atribuídos à equipe Agile e adicionados à lista de pendências.
* **[!UICONTROL Equipes Agile do Kanban]:** as tarefas podem ser atribuídas à equipe Agile e adicionadas à lista de pendências. Os usuários podem exibir a lista de pendências diretamente do storyboard Agile, conforme descrito em [[!UICONTROL Adicionar a lista de pendências] ao quadro Kanban](../../agile/use-kanban-in-an-agile-team/view-the-backlog-on-the-kanban-board.md). A equipe usa essa lista de pendências para priorizar e gerenciar sua fila de trabalho.

Tarefas ou problemas podem ser atribuídos à equipe (e subsequentemente adicionados à lista de pendências da equipe) de qualquer lugar no [!DNL Adobe Workfront]. Por exemplo, uma única equipe pode receber atribuições de trabalho de vários projetos.

>[!NOTE]
>
>Se você adicionar várias equipes a um item de backlog, a tarefa ou problema será exibido somente no backlog da equipe principal. A equipe principal é a equipe atribuída pela primeira vez.

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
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
   <td role="rowheader">Permissões de objeto</td> 
   <td>Gerenciar acesso ao projeto em que a história se encontra </td> 
  </tr> 
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Criar e gerenciar histórias no backlog

* [Reordenar histórias](#reorder-stories)
* [[!UICONTROL Analisar] histórias](#break-down-stories)
* [Editar histórias](#edit-stories)

### Reordenar histórias {#reorder-stories}

Você pode reordenar matérias na lista de backlog usando o método arrastar e soltar.

1. Acesse o backlog Agile, onde deseja reordenar as histórias.
1. No menu suspenso **[!UICONTROL Exibir]**, selecione o modo de exibição **[!UICONTROL Lista de Pendências]** ou um modo de exibição personalizado que contenha a coluna **[!UICONTROL Ordem]**.

   >[!NOTE]
   >
   >Se uma tarefa ou problema tiver uma equipe Agile atribuída e o projeto não estiver em um status que corresponda a Atual, eles não serão exibidos no backlog. No entanto, elas ainda afetam a contagem de backlog na coluna Ordem.

1. Select uma ou mais histórias e arraste-as para a ordem em que deseja que elas apareçam no backlog.
   ![Arrastar e soltar itens do backlog](assets/agile-backlog-drag-and-drop.png)

### Analisar histórias {#break-down-stories}

Como as histórias em um backlog variam de tamanho, os usuários podem dividi-las em tamanhos executáveis para uma iteração. Detalhar uma matéria cria subtarefas na tarefa que a matéria representa e substitui a tarefa original no backlog. Você pode ter uma tarefa pai ou suas subtarefas atribuídas a uma equipe Ágil, mas não pode ter ambos atribuídos a uma equipe simultaneamente.

>[!NOTE]
>
>Considere as seguintes limitações ao detalhar histórias:
>
>* Somente as histórias que representam tarefas podem ser analisadas. Você não pode analisar histórias que representam problemas.
>* Histórias podem ser detalhadas somente se estiverem associadas a um projeto.


Para detalhar uma história:

1. Vá para o backlog que contém a história que você deseja detalhar.
1. Select a história que você deseja detalhar e clique em **[!UICONTROL Analisar história]**.
A caixa de diálogo [!UICONTROL Analisar história] é exibida.
   ![Caixa de diálogo Analisar História](assets/backlog-breakdown-dialog.png)

1. Especifique um nome e uma estimativa para a matéria e selecione se a matéria está pronta.
1. Clique em **[!UICONTROL Adicionar história]** para criar outra história a partir da história original.
1. Clique em **[!UICONTROL Salvar]**.

### Editar histórias {#edit-stories}

Você pode editar histórias diretamente nas guias [!UICONTROL Histórias] ou [!UICONTROL Problemas] do Backlog, da mesma forma que edita qualquer tarefa ou problema de um projeto em massa, conforme descrito em [Editar tarefas em massa](../../manage-work/tasks/manage-tasks/edit-tasks.md#edit-tasks-in-bulk) em [Editar tarefas](../../manage-work/tasks/manage-tasks/edit-tasks.md) e [Editar problemas](../../manage-work/issues/manage-issues/edit-issues.md).

## Criar novas histórias no backlog {#create-new-stories-on-the-backlog}

Você pode criar novas histórias no backlog, criando a história diretamente do backlog, ou atribuindo uma tarefa ou problema existente a uma equipe Agile.

* [Criar uma história no backlog](#create-a-story-from-the-backlog)
* [Atribuir uma tarefa ou problema a uma equipe Agile](#assign-a-task-or-issue-to-an-agile-team)

### Criar uma história no backlog {#create-a-story-from-the-backlog}

Ao criar uma história no backlog, ela é criada como uma tarefa ou um problema em um projeto.

Para criar uma história no backlog:

1. Clique no ícone **[!UICONTROL Menu Principal]** ![Menu Principal](/help/_includes/assets/main-menu-icon.png) no canto superior direito do Adobe Workfront ou (se disponível) clique no ícone **[!UICONTROL Menu Principal]** ![Menu Principal](/help/_includes/assets/main-menu-icon-left-nav.png) no canto superior esquerdo e clique em **[!UICONTROL Equipes]**.

1. (Opcional) Clique no ícone **[!UICONTROL Equipe do Switch]** ![Ícone Equipe do Switch](assets/switch-team-icon.png), em seguida, selecione uma nova equipe do Scrum no menu suspenso ou procure uma equipe na barra de pesquisa e selecione-a quando ela aparecer.

1. **[!UICONTROL Lista de pendências]** do Select a partir do painel esquerdo.
1. Desempenhe uma das ações a seguir, dependendo se você deseja criar uma tarefa ou um problema:

   * **Para criar uma tarefa:** Clique em **[!UICONTROL Histórias]**.

   * **Para criar um problema:** Clique em **[!UICONTROL Problemas]**.

1. Clique em **[!UICONTROL Nova História]** ou **[!UICONTROL Novo Problema]**.

1. Especifique as seguintes informações:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader"><strong>[!UICONTROL Nome da História]</strong></td>
      <td> Digite um nome para a história.</td>
     </tr>
     <tr>
      <td role="rowheader"><strong>[!UICONTROL Description]</strong></td>
      <td>(Opcional) Digite uma descrição para a matéria.</td>
     </tr>
     <tr>
      <td role="rowheader"><strong>[!UICONTROL Ready]</strong></td>
      <td> Select se a matéria está pronta para ser adicionada a uma iteração. Esta configuração é apenas informativa. As histórias podem ser adicionadas a uma iteração independentemente do status dessa configuração.</td>
     </tr>
     <tr>
      <td role="rowheader"><strong>[!UICONTROL Estimativa]</strong></td>
      <td>Especifique uma estimativa de ponto ou hora para a história. As estimativas afetam o gráfico de burndown. O gráfico de burndown para uma iteração é preciso somente se cada história contiver uma estimativa precisa. (Se você fornecer uma estimativa de ponto, já deve ter designado nas configurações do grupo quantas horas cada ponto representa.)</td>
     </tr>
     <tr>
      <td role="rowheader"><strong>[!UICONTROL Projeto Pai]</strong></td>
      <td>Comece digitando o nome do projeto em que esta matéria será criada e clique no nome quando ele aparecer na lista suspensa.<br>O status do projeto deve ser definido como [!UICONTROL Atual]. Se o status do projeto for algo diferente de [!UICONTROL Atual], ele não será exibido no menu suspenso.</td>
     </tr>
     <tr>
      <td role="rowheader"><strong>[!UICONTROL Parent Task]</strong></td>
      <td>(Opcional) Comece digitando o nome da tarefa pai à qual essa matéria está subordinada e clique no nome quando ele aparecer na lista suspensa.</td>
     </tr>
     <tr>
      <td role="rowheader"><strong>[!UICONTROL Custom Forms]</strong></td>
      <td> (Opcional) Select quaisquer formulários personalizados que você deseja adicionar a esta matéria.</td>
     </tr>
    </tbody>
   </table>

1. Clique em **[!UICONTROL Salvar história]**.

### Atribuir uma tarefa ou problema a uma equipe Agile {#assign-a-task-or-issue-to-an-agile-team}

Você pode atribuir uma tarefa ou um problema a uma Equipe Agile. Depois de atribuída, a tarefa ou problema aparece como uma nova história no backlog da equipe.

Para atribuir uma tarefa ou um problema a uma Equipe Agile:

1. Vá para o projeto que contém a tarefa que você deseja atribuir.
1. Select a tarefa ou problema na lista.
1. Clique em **[!UICONTROL Edit]**.
1. Clique em **[!UICONTROL Atribuições]**.
1. (Opcional) Exclua todos os atribuídos existentes.
1. Clique em **[!UICONTROL Adicionar responsável]**.
1. Comece digitando o nome da equipe Agile que você deseja atribuir à tarefa ou problema e clique no nome da equipe quando ela aparecer na lista suspensa.
1. Clique em **[!UICONTROL Salvar alterações]**.
A tarefa ou problema agora está disponível no backlog da equipe.

## Mover histórias para dentro ou para fora do backlog

* [Mover histórias do backlog para uma iteração ou quadro](#move-stories-from-the-backlog-to-an-iteration-or--board)
* [Mover as histórias existentes para o backlog](#move-existing-stories-to-the-backlog)
* [Exportar histórias do backlog](#export-stories-from-the-backlog)

### Mover histórias do backlog para uma iteração ou quadro

1. Acesse o backlog da equipe Agile.
1. Select as histórias que você deseja mover para uma iteração ou quadro Kanban e clique em **[!UICONTROL Mais]** > **[!UICONTROL Mover para]**.
Se você mover a história para um quadro [!UICONTROL Kanban], o quadro [!UICONTROL Mover história para o Kanban] será exibido.
Se você mover a matéria para uma iteração, a caixa de diálogo [!UICONTROL Mover a História para uma Iteração] será exibida.
   ![Caixa de diálogo Mover História](assets/agile-backlog-addtoiteration.png)

1. Siga um destes procedimentos:

   * **Para equipes de Scrum:** no campo **[!UICONTROL Iteração do Select]**, selecione a iteração para onde deseja mover as histórias.

   * **Para equipes Kanban:** no campo **[!UICONTROL Select Kanban Board]**, selecione o quadro da equipe [!UICONTROL Kanban]. (As equipes Kanban podem ter apenas um quadro [!UICONTROL Kanban].)

1. Clique em **[!UICONTROL Mover história]**.

### Mover as histórias existentes para o backlog {#move-existing-stories-to-the-backlog}

Se você decidir que sua equipe ainda não está pronta para trabalhar em uma história, poderá mover a história para o backlog.

Para obter mais informações, consulte [Mover uma história do Agile](../../agile/work-in-an-agile-environment/move-an-agile-story.md).

### Exportar histórias do backlog {#export-stories-from-the-backlog}

É possível exportar uma ou mais histórias (incluindo tarefas e problemas) diretamente do backlog.

Você exporta histórias do backlog da mesma forma que exporta outros dados no [!DNL Workfront], conforme descrito em [Exportar dados](../../reports-and-dashboards/reports/creating-and-managing-reports/export-data.md).
