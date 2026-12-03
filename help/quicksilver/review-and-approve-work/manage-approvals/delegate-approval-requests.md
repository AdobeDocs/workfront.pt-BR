---
product-area: projects
navigation-topic: approvals
title: Delegar solicitação de aprovação
description: A delegação de solicitações de aprovação permite que você atribua outro usuário para aprovar suas solicitações por um período de tempo, por exemplo, se você estiver fora do escritório em férias.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 01b76dd5-98cb-4f0d-97ff-7e665f843a9c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NaHz1Kof1NTCYBST3qhAy-K8BQZKvqOoI1VCEyA2yXM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b2851ec8394a87b9ea4c73950c170bcb73aeb2e1
workflow-type: tm+mt
source-wordcount: '1499'
ht-degree: 2%
---
# Delegar solicitação de aprovação

{{highlighted-preview}}

Você pode delegar temporariamente o trabalho ao qual está atribuído enquanto estiver fora do escritório. Você pode delegar atribuições de tarefas e problemas ou pode delegar solicitações de aprovação. Este artigo descreve como delegar solicitações de aprovação. Para obter informações sobre delegação de atribuições de tarefas e problemas, consulte [Delegar tarefas e problemas](../../manage-work/delegate-work/how-to-delegate-work.md).

Você pode delegar os seguintes tipos de aprovações, independentemente de como a aprovação foi atribuída a você (seja atribuída diretamente a você, a uma equipe da qual você é membro ou à sua função de trabalho):

* Aprovações de projetos
* Aprovações de tarefas
* Aprovações de problemas
* <span class="preview">Aprovações de documentos</span>

Não é possível delegar aprovações de planilhas de horas, documentos ou provas. <span class="preview">No ambiente de Visualização, agora é possível delegar aprovações de documentos. </span>

>[!NOTE]
>
>Para garantir que não ocorram inconsistências com as datas que você agenda para que suas aprovações sejam delegadas, recomendamos que o fuso horário do seu perfil de usuário corresponda ao da sua agenda. Para obter mais informações, consulte os seguintes artigos:
>
>* [Criar um agendamento](../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md)
>* [Editar o perfil de um usuário](../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)
>

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><p>Pacote do Adobe Workfront</p></td> 
   <td> <p>Qualquer</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licença do Adobe Workfront</p></td> 
   <td>
   <p>Leve ou superior</p>
   <p>Revisar ou superior</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Entender o acesso do usuário a aprovações delegadas

Durante o período de aprovação designado, o usuário ao qual você delega uma solicitação de aprovação tem as seguintes habilidades:

* Pode aprovar ou rejeitar solicitações de aprovação existentes onde nenhuma decisão foi tomada
* Pode aprovar e rejeitar novas solicitações de aprovação recebidas durante um período especificado
* Recebe acesso de visualização a objetos que estão aguardando aprovação

  >[!NOTE]
  >
  >O administrador do Adobe Workfront pode impedir que os usuários acessem determinados tipos de objetos. Quando um usuário não tem acesso a um tipo de objeto e uma aprovação desse tipo é delegada ao usuário, ele não tem acesso de Visualização ao objeto. No entanto, o usuário ainda pode aprovar ou rejeitar solicitações de aprovação da página **Página inicial**, conforme descrito em [Aprovando trabalho](../../review-and-approve-work/manage-approvals/approving-work.md).\
  >Por exemplo, o usuário A pertence ao grupo A. O administrador do Workfront restringiu os direitos de acesso do Grupo A para que os usuários desse grupo não possam exibir tarefas no Workfront. Se uma solicitação de aprovação de tarefa for delegada ao Usuário A, o Usuário A não poderá exibir a tarefa à qual a aprovação está associada. No entanto, o usuário A pode aprovar ou rejeitar a solicitação de aprovação da página inicial.

  Para obter informações sobre como o administrador do Workfront pode restringir o acesso a tipos de objetos na Instalação, consulte [Criar ou modificar níveis de acesso personalizados](../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md). 

Depois que a delegação de aprovação é interrompida ou cancelada, o usuário designado como aprovador:

* Não tem mais acesso para aprovar trabalho para itens que exigem aprovação
* Continua a ter acesso de Visualização aos itens de trabalho\
  Os usuários que receberam acesso de visualização a objetos por meio de uma delegação de aprovação retêm esse acesso mesmo após a delegação de aprovação parar ou ser cancelada. Para remover o acesso de Visualização a quaisquer objetos aos quais o usuário tinha acesso durante o tempo em que as aprovações estavam sendo delegadas, você deve ir para o objeto e remover os direitos de acesso diretamente do objeto.

<div class="preview">

## Entender o acesso do usuário para aprovações de documentos delegados na Pré-visualização

Durante o período de delegação, o usuário ao qual você delegar poderá fazer o seguinte para suas aprovações de documentos:

* Tome decisões sobre solicitações de aprovação e revisão de documentos existentes atribuídas a você, incluindo solicitações sobre as quais você já tomou uma decisão.
* Tome decisões sobre novas solicitações de aprovação e revisão de documentos recebidas durante o período de delegação.
* Visualize os documentos que estão aguardando sua aprovação.
* Execute ações do widget Minhas aprovações, da página de detalhes do documento ou do painel de resumo.

Eles podem realizar apenas as ações disponíveis para a sua função:

* Se você for um aprovador, ele pode selecionar Aprovar, Aprovar com alterações ou Precisa trabalhar.
* Se você for um revisor, ele poderá selecionar Análise completa. Eles não podem tomar decisões de aprovação no documento.

As decisões que o usuário toma contam como suas decisões, de modo que as aprovações de documentos continuam em movimento enquanto você está fora. Ao retornar, você pode revisar suas decisões e alterar ou revogar qualquer uma delas, se necessário.

No fluxo de trabalho de aprovação, as decisões delegadas mostram ambos os nomes, para que você possa ver quem tomou cada decisão em seu nome.

Depois que a delegação for interrompida, o usuário ao qual você delegou não poderá mais tomar ou alterar decisões nas aprovações de documentos, incluindo revisões que já tenham aberto. Eles mantêm o acesso de Visualização aos documentos aos quais receberam acesso por meio da delegação. Para remover esse acesso, remova-o de cada documento.

>[!IMPORTANT]
>
>Isso não se aplica a aprovações de prova. Aprovações de provas não podem ser delegadas, e os usuários com aprovações de documentos delegadas não têm acesso a aprovações de provas.


</div>

## Delegar suas aprovações a outro usuário {#delegate-your-approvals-to-another-user}

Você pode delegar os seguintes tipos de aprovações, independentemente de como a aprovação foi atribuída a você (seja atribuída diretamente a você, a uma equipe da qual você é membro ou à sua função de trabalho):

* Aprovações de projetos
* Aprovações de tarefas
* Aprovações de problemas
* <span class="preview">Aprovações de documentos</span>

Não é possível delegar aprovações de planilhas de horas, documentos ou provas. <span class="preview">No ambiente de Visualização, agora é possível delegar aprovações de documentos.</span>

Considere o seguinte ao delegar aprovações:

* Quando você delega aprovações, todas as suas aprovações são delegadas. Você não pode delegar solicitações de aprovação individuais.
* Você pode delegar aprovações a apenas um usuário; não pode delegar aprovações a vários usuários ao mesmo tempo.\
  Todas as aprovações de todos os projetos, tarefas, problemas e <span class="preview">documentos</span> são delegadas ao usuário que você designar.
* No máximo 5 usuários podem delegar aprovações para o mesmo usuário ao mesmo tempo. Em outras palavras, um único usuário não pode ser designado como aprovador temporário para mais de 5 usuários ao mesmo tempo.
* A atividade relacionada às aprovações é exibida na guia Updates > System activity. O usuário que delega a aprovação e o usuário ao qual as aprovações estão sendo delegadas recebem uma notificação por email sobre a atividade de aprovação.


### Delegar aprovações da área Página inicial


Para delegar aprovações a outro usuário:

1. Clique no **[!UICONTROL Menu Principal]** ![Ícone do Menu Principal](assets/main-menu-icon.png) no canto superior direito e clique em **[!UICONTROL Página Inicial]**.
1. (Condicional) Clique em **Personalizar** para adicionar o widget **Minhas aprovações**.
1. Vá para o widget Minhas aprovações e clique em **Delegar minhas aprovações**.

   >[!NOTE]
   >
   >Os administradores do Workfront podem desativar delegações de aprovação na área de configuração. Se as delegações de aprovação estiverem desativadas, você não verá o botão Delegar aprovações.

   ![Delegar aprovações na página inicial](assets/delegate-approvals-home.png)

1. Especifique as seguintes informações na seção Delegar minhas aprovações:

   * **Nome**: comece a digitar o nome do usuário ao qual deseja delegar aprovações e clique no nome quando ele aparecer no menu suspenso.
   * **Data de início**: o Select exibe a data para as aprovações começarem a ser encaminhadas. O encaminhamento começa às 12h na data selecionada.\
     A Data inicial deve ser a data atual ou uma data futura.
   * **Data final**: siga um destes procedimentos:
     * Select a data para as aprovações pararem de ser encaminhadas. O encaminhamento termina às 23h59 na data selecionada.
     * **Não há data de término** para configurar o Workfront para delegar aprovações indefinidamente.

1. Clique em **Salvar**.

### Delegar aprovações do seu perfil de usuário

1. Clique no ícone **Menu principal** > **seu nome** > **Folga** no painel esquerdo.
1. Clique em **Delegar aprovações**.

   >[!NOTE]
   >
   >Os administradores do Workfront podem desativar delegações de aprovação na área de configuração. Se as delegações de aprovação estiverem desativadas, você não verá o botão Delegar aprovações.

1. Especifique as seguintes informações na seção Delegar minhas aprovações:

   * **Nome**: comece a digitar o nome do usuário ao qual deseja delegar aprovações e clique no nome quando ele aparecer no menu suspenso.
   * **Data de início**: o Select exibe a data para as aprovações começarem a ser encaminhadas. O encaminhamento começa às 12h na data selecionada.\
     A Data inicial deve ser a data atual ou uma data futura.
   * **Data final**: siga um destes procedimentos:
     * Select a data para as aprovações pararem de ser encaminhadas. O encaminhamento termina às 23h59 na data selecionada.
     * **Não há data de término** para configurar o Workfront para delegar aprovações indefinidamente.

## Atualizar ou interromper uma delegação de aprovações {#update-or-stop-an-approval-delegation}

1. Clique no **[!UICONTROL Menu Principal]** ![Ícone do Menu Principal](assets/main-menu-icon.png) no canto superior direito e clique em **[!UICONTROL Página Inicial]**.
1. (Condicional) Clique em **Personalizar** para adicionar o widget **Minhas aprovações**.

1. Vá para o widget Minhas aprovações e clique em **Editar delegação**.
   ![Editar delegações](assets/edit-delegations.png)
<!--
   Or

   If your system or group administrator enabled task and issue delegation, click **Edit delegation**, then click **Delegate approvals**.
   -->

1. (Condicional) Siga um destes procedimentos:

   * Para atualizar a delegação de aprovação existente: Altere as informações exibidas e clique em **Salvar**.

   * Para interromper a delegação existente: clique em **Parar delegação** e em **Parar delegação** para confirmar.

## Exibir aprovações delegadas {#view-delegated-approvals}

Você pode exibir somente os seguintes tipos de delegações de aprovação no widget Minhas aprovações:

* Aprovações de projetos
* Aprovações de tarefas
* Aprovações de problemas
* <span class="preview">Aprovações de documentos</span>

Para exibir aprovações delegadas:

1. Clique no **[!UICONTROL Menu Principal]** ![Ícone do Menu Principal](assets/main-menu-icon.png) no canto superior direito e clique em **[!UICONTROL Página Inicial]**.
1. (Condicional) Clique em **Personalizar** para adicionar o widget **Minhas aprovações**.
1. No widget **Minhas aprovações**, clique no menu suspenso **Filtro** e clique em **Aprovações delegadas**.\
   Todas as aprovações delegadas a você são exibidas na lista. <span class="preview">Aprovações de documentos delegados mostram o nome do usuário que os delegou a você.</span>
