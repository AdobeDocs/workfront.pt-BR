---
title: Visão Geral do Acesso ao Adobe Workfront Planning
description: Nem todos os usuários na organização têm o mesmo acesso e permissões para usar o Adobe Workfront Planning. Este artigo descreve o acesso e as permissões que os usuários podem ter para usar os recursos do Adobe Workfront Planning.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
exl-id: 99fac041-a235-4991-b826-d19944164bc9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/QuLxjUMlRgN0FvlDwR0JVQ-m-wV-z3C6sh30lJYRKfU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1294'
ht-degree: 2%
---
# Visão geral de acesso do Planejamento do Adobe Workfront

<!--do not use the snippet for IMPORTANT , as it links to this article-->



<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


>[!IMPORTANT]
>
>As informações neste artigo se referem ao Adobe Workfront Planning. O Workfront Planning é um produto independente ou um recurso adquirido adicionalmente do Adobe Workfront.
>
>
>Este artigo contém informações gerais sobre o Workfront Planning quando os clientes também compram um pacote do Workfront ou Workflow.
>
>Para obter a lista completa de artigos que contêm a documentação do Workfront Planning, consulte [Informações gerais e índice do artigo do Adobe Workfront Planning](/help/quicksilver/planning/planning-information.md).
>
>Para obter informações sobre o Workfront Planning como um produto independente, consulte [Introdução ao Adobe Workfront Planning como um produto independente](/help/quicksilver/planning/planning-sta/planning-sta-overview.md).

Este artigo descreve o acesso e as configurações necessárias para usar os recursos do Workfront Planning.

## Requisitos de acesso

<!--do not collapse the access requirements below - this is the main article about Access overview-->

<!--*********ensure that the link ^^^^^^^^below^^^^^^^^ to Workfront Pricing and Packaging now also includes information about Workfront Planning. If not, talk with Lauren S.***************-->

Você deve ter o seguinte acesso para usar o Workfront Planning:

<table style="table-layout:auto">
 <col>
 </col>
 <col>
 </col>
 <tbody>
   <tr>
   <tr>
   <td role="rowheader"><p>Pacote do Adobe Workfront</p></td>
   <td>
   <p>Qualquer pacote do Workfront ou Workflow
   com qualquer pacote do Workfront Planning</p>
   <p><b>Nota</b></p>
   <p>Para acesso a tipos de registro conectáveis:</p>
   <ul><li><p>Qualquer pacote do Workfront e um pacote do Planning</p></li>
   <li><p>Qualquer fluxo de trabalho e um pacote do Planning Prime e Ultimate</p></li></ul>

<p>Para acesso a tipos de registros globais:</p>
   <ul><li><p>Qualquer pacote Workfront e um pacote Planning Plus</p></li>
   <li><p>Qualquer pacote de Fluxo de Trabalho e um pacote do Planning Prime e Ultimate</p></li></ul> </td></tr>
   <!--
   <tr>
   <td role="rowheader"><p>Adobe Workfront platform</p></td>
   <td>
   <p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p>
   <p><b>IMPORTANT</b></p>
   <p>Only users added to the Adobe Identity Management System (IMS) can be granted permissions and added to Planning fields.</p>
   <p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p>
   </td>
   </tr>
   -->
   <tr>
   <td role="rowheader"><p>Licença do Adobe Workfront</p></td>
   <td>
   <ul><li><p>Qualquer Workflow e qualquer licença do Planning, para exibir informações do Workfront Planning</p></li>
   <li><p>Um Padrão de Workflow e um Padrão de Planejamento, para criar espaços de trabalho e views</p></li></ul>
    </td>
   </tr>
   <tr>
   <td role="rowheader"><p>Configurações de nível de acesso</p></td>
   <td> <p>Qualquer Fluxo de Trabalho e qualquer Tipo de Licença do Planning no nível de acesso</p>  
   </td>
   </tr>
   <tr>
   <td role="rowheader"><p>Permissões de objeto</p></td>
   <td>
   <ul>
   <li><p>Visualize ou aumente as permissões para espaços de trabalho, tipos de registro e visualizações que você não criou para acessá-los e seus objetos.</p></li>
   <li><p>Contribute ou tenha permissões mais altas para espaços de trabalho e tipos de registro que você não criou para editá-los e criar, editar ou excluir tipos de registro.</p></li>
   <li><p>Gerencie permissões para registros para editá-las, compartilhá-las ou excluí-las.</p>
   <li><p>Permissões do Contribute ou superior para exibições que você não criou, para editá-las, excluí-las e compartilhá-las</p>
   </li>
    <li><p>Os administradores do Planning podem gerenciar espaços de trabalho que não criaram. </p></li>
    <li><p>Os administradores do Planning não podem acessar as exibições que não criaram. </p></li></ul>
   <p>Para obter informações sobre o compartilhamento de permissões para objetos do Workfront Planning, consulte  
   <a href="/help/quicksilver/planning/access/sharing-permissions-overview.md">Visão geral das permissões de compartilhamento no Adobe Workfront Planning</a> 
   </td>
   </tr>
   <tr>
   <td role="rowheader"><p>Modelo de layout</p></td>
   <td> 
   <p>No ambiente de produção:</p>
   <ul><li>Os usuários e administradores do Workflow Standard têm as áreas do Planning habilitadas por padrão</li>
   <li><p> Os usuários com uma licença de Workflow Light ou Colaborador devem receber um modelo de layout que inclui a opção Planejamento no Menu Principal e no painel esquerdo de projetos, portfólios e programas</li></ul>

<div class="preview">

<p>No ambiente de Pré-visualização:</p>
   <ul><li>Os usuários e administradores do Planning Standard têm as áreas do Planning habilitadas por padrão</li>
   <li><p> Os usuários com uma licença do Planning Light ou Colaborador devem receber um modelo de layout que inclua a opção Planejamento no Menu Principal e no painel esquerdo de projetos, portfólios e programas</li></ul>

</div>
   </td>
  </tr>
 </tbody>
</table>

Para obter mais informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).


## Níveis de acesso e licenças do Workfront Planning

Você pode atribuir uma licença de Administrador do Planning a um usuário quando adicioná-lo ao Adobe Admin Console como Administrador.

Para obter informações, consulte [Gerenciar usuários na Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

Não é possível modificar o nível de acesso Administrador do Planning no Workfront Planning.

Você pode atribuir os seguintes tipos de licença ao configurar níveis de acesso no Workfront:

* Tipos de licença de fluxo de trabalho
* Tipos de licença do Planning

Os usuários devem ter ambos os tipos de licença atribuídos ao seu nível de acesso para acessar o Workfront Planning.

Você pode atribuir as seguintes licenças do Planning a um Nível de Acesso:

* **Planning Standard**: conceda aos usuários esse acesso se eles precisarem criar e gerenciar todos os objetos do Planning, sem serem administradores.
* **Colaborador do Planning**: conceda aos usuários esse acesso se eles precisarem contribuir com registros, mas não precisarem criar objetos do Planning.

  >[!TIP]
  >
  >O tipo de licença do Colaborador do Planning não estará disponível se sua organização tiver comprado números desiguais de licenças do Workflow e do Planning.


* **Nenhum**: ao atribuir este tipo de licença do Planning, você está removendo especificamente todo o acesso do Planning aos usuários atribuídos a este nível de acesso.

  >[!IMPORTANT]
  >
  >* As licenças do Planning e do Fluxo de trabalho funcionam juntas para conceder aos usuários acesso ao Workfront.
  >
  >* Você pode conceder a um usuário diferentes níveis de acesso entre o Workflow e o Planning, mas a licença do Workflow não pode ser inferior à licença do Planning, se sua empresa adquiriu quantidades correspondentes de licenças do Workflow e do Planning.
  >
  >* Por exemplo, se a organização tiver comprado quantidades correspondentes de licenças do Planning e do Workflow, você poderá conceder ao usuário uma licença do Workflow Standard e uma licença do Planning Contributor, mas não poderá conceder a ele uma licença do Workflow Contributor e uma licença do Planning Standard.
  >
  >* O tipo de licença do Workflow não pode ficar em branco se o usuário precisar acessar o Workflow ou o Planning.

Para obter mais informações, consulte [Visão geral do tipo de licença ao usar o Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).

## Configurar nível de acesso

Para obter informações sobre como configurar o acesso no Workfront, consulte [Criar e modificar níveis de acesso personalizados](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

## Atribuir licenças a usuários

Você pode atribuir licenças a usuários ao atribuir a eles um Nível de acesso ao editá-los ou criá-los.

Para obter informações, consulte [Editar perfil de usuário](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).

## Conceder permissões

Você pode conceder permissões às seguintes entidades no Workfront Planning:

* Espaços de trabalho
* Tipos de registro
* Exibições
* Registros

Para obter mais informações, consulte [Visão geral das permissões de compartilhamento no Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md).

O tipo de licença do Adobe Workfront funciona com o tipo de licença do Workfront Planning e com as permissões do Planning para que você tenha acesso a exibir, contribuir ou gerenciar objetos do Workfront Planning.

Para obter informações sobre como os tipos de licença afetam os níveis de permissão para objetos do Workfront Planning, consulte [Visão geral do tipo de licença ao usar o Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).

## Compartilhar a área do Planning usando um modelo de layout

<!--First, contact your account manager to obtain access to the current Workfront Planning program.-->

Existem os seguintes cenários:

* No ambiente de produção:

  * Os usuários com uma licença do Workflow Standard ou do Administrador do Sistema têm as áreas do Planning habilitadas por padrão nas seguintes áreas:

    * Menu principal
    * Painel esquerdo de projetos, portfólios ou programas

  * Para todos os outros usuários licenciados do Workflow, o administrador do Workfront pode adicionar a opção Planning às seguintes áreas, modificando e atribuindo você a um modelo de layout:

    * Menu principal
    * Página de destino
    * Painel esquerdo para projetos, portfólios e programas
    * Pins

<div class="preview">

* No ambiente de Pré-visualização, sua licença do Workflow não determina seu acesso ao Planning. Em vez disso, os usuários a seguir podem ter o seguinte acesso ao Planning, dependendo de sua licença do Planning e de seus modelos de layout atribuídos:

  * O acesso de todos os usuários ao Planning é determinado pelo modelo de layout atribuído. Se houver áreas do Planning incluídas no modelo de layout atribuído, eles acessarão o Planning, independentemente da licença do Planning.
  * Se os usuários não tiverem um modelo de layout atribuído, o Workfront determinará quem tem acesso às áreas do Planning com base na licença do Planning:

    * Os usuários com uma licença do Planning Standard ou do Administrador do Sistema têm as áreas do Planning habilitadas por padrão nas seguintes áreas:

      * Menu principal
      * Painel esquerdo de projetos, portfólios ou programas

    * Todos os outros usuários licenciados pelo Planning não têm acesso ao Planning por padrão. Eles precisarão ser atribuídos a um modelo de layout que inclui acesso às seguintes áreas:

      * Menu principal
      * Página de destino
      * Painel esquerdo para projetos, portfólios e programas
      * Pins


</div>

Para adicionar ou remover áreas do Workfront Planning dos usuários da sua instância do Workfront:

1. Faça logon no **Workfront** como administrador do Workfront.

1. Vá para **Menu principal** > **Configuração** > **Interface** > **Modelos de layout** e abra ou crie um modelo de layout.

   Para obter informações sobre como personalizar um modelo de layout, consulte [Criar e gerenciar modelos de layout](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).

1. Atribua o modelo de layout aos usuários que você deseja que tenham acesso ao Workfront Planning.

   Para obter informações, consulte [Atribuir usuários a um modelo de layout](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md).

   Todos os usuários atribuídos ao modelo agora podem acessar o Workfront Planning no Menu Principal.

   Os usuários podem começar a criar espaços de trabalho, tipos de registros, registros e campos.


