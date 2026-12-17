---
title: Gerenciar a Instância do Adobe Workfront Planning como um Produto Independente
description: Este artigo descreve como você pode gerenciar as preferências e as informações do cliente para o Adobe Workfront Planning quando sua organização comprou o é como um produto independente.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '731'
ht-degree: 2%
---

# Gerencie sua instância do Adobe Workfront Planning como um produto independente

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>As informações neste artigo se referem ao Adobe Workfront Planning, quando adquirido como um produto independente. Consulte este artigo quando sua empresa comprou um pacote somente do Adobe Workfront Planning e não comprou um pacote do Workfront Workflow.
>
>Para obter informações sobre o Adobe Workfront Planning quando adquirido junto com um pacote do Workfront, consulte [Introdução ao Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

Como Administrador do Workfront Planning, você pode gerenciar sua instância do Adobe Workfront Planning.

Além de fazer logon como outros usuários, você pode definir as seguintes configurações para o Workfront Planning:

* [Trimestres personalizados ou <span class="preview">Datas e eventos</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [Informação de Cliente](#configure-customer-info)
* [Preferências](#configure-your-systems-preferences)
* Equipes

  Para obter informações, consulte [Gerenciar equipes no Adobe Workfront Planning como um produto independente](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).
* Usuários

  Para obter informações, consulte [Gerenciar usuários no Adobe Workfront Planning como um produto independente](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md).

A configuração do Workfront Planning como um produto independente é semelhante à definição de algumas das configurações no Adobe Workfront. No entanto, há limitações para quais informações estão disponíveis no Workfront Planning.

## Requisitos de acesso

+++ Expanda para exibir os requisitos de acesso para a funcionalidade neste artigo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Pacote de planejamento do Adobe Workfront</p></td> 
   <td> 
<p>Qualquer Workfront Planning como um pacote independente</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Licença do Adobe Workfront</p></td> 
   <td><p>Administrador de planejamento</p>
   </td> 
  </tr>

</tbody> 
</table>

Para obter mais informações sobre o acesso necessário ao Workfront como um pacote independente, consulte [Acesso necessário ao Adobe Workfront Planning como um produto independente](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).
+++    

## Fazer logon como outro usuário

Como Administrador do Planning, você pode fazer logon como outro usuário para solucionar problemas para ele. Fazer logon como outro usuário no Workfront Planning é semelhante a fazer logon como outro usuário no Workfront.

Para efetuar login como outro usuário:

1. Faça logon como Administrador do sistema no Workfront Planning.
1. Clique no ícone **Menu Principal** ![Menu Principal](assets/main-menu-shell.png).
1. Clique Em **Fazer Logon Como**.

Para obter mais informações, consulte [Fazer logon como outro usuário](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md).


## Configurar datas e eventos

Você pode configurar trimestres personalizados, semanas personalizadas, <span class="preview"> feriados e eventos personalizados para seu sistema. Em seguida, eles se tornam disponíveis nas visualizações da linha do tempo dos registros. </span>

Para configurar trimestres, semanas, feriados e eventos personalizados:

1. Faça logon como Administrador do sistema no Workfront Planning.
1. Clique no ícone **Menu Principal** ![Menu Principal](assets/main-menu-shell.png).
1. Clique em **Datas e eventos** e escolha uma das seguintes opções:

   * **Trimestres personalizados**: convém criar trimestres personalizados se os trimestres de sua organização forem baseados em critérios específicos diferentes das datas do calendário (como dias úteis ou dias de compras).

     Você pode configurar até 100 trimestres para sua instância do Workfront Planning. Você pode usar esses trimestres personalizados na exibição de linha do tempo.

     A configuração de trimestres personalizados no Workfront Planning é semelhante à configuração de trimestres personalizados no Workfront.

   <div class="preview">

   * **Feriados regionais**: você pode adicionar feriados ao calendário de sua organização.
   * **Eventos personalizados**: você pode adicionar eventos exclusivos a sua organização, o que pode afetar a disponibilidade da equipe.

     Para obter mais informações, consulte [Configurar trimestres personalizados para o Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## Configurar informações do cliente

Como parte da configuração do produto Adobe Workfront Planning, você pode gerenciar detalhes sobre sua organização na seção Informações do cliente da Configuração.

Configurar a seção Informações do Cliente no Workfront Planning é semelhante à configuração no Workfront.

1. Faça logon como Administrador do sistema no Workfront Planning.
1. Clique no ícone **Menu Principal** ![Menu Principal](assets/main-menu-shell.png).
1. Clique em **Sistema** e em **Informações do cliente**.

   Para obter mais informações, consulte [Configurar informações básicas do sistema](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md).


## Configurar as preferências do sistema

Como Administrador do Planning, você pode configurar preferências para seu sistema Workfront Planning.

As alterações feitas na área Preferências do sistema da Configuração afetam todos os usuários no sistema e sua experiência no Workfront Planning.

Recomendamos que você configure suas preferências de sistema durante o Workfront Planning como uma implementação de produto independente e só ocasionalmente as revise depois disso.

A configuração das preferências do sistema do Workfront Planning é semelhante à configuração delas no Workfront.

1. Faça logon como Administrador do sistema no Workfront Planning.
1. Clique no ícone **Menu Principal** ![Menu Principal](assets/main-menu-shell.png).
1. Clique em **Sistema** e em **Preferências**.

   Para obter mais informações, consulte [Configurar preferências do sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

