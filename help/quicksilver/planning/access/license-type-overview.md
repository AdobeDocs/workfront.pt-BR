---
title: Visão Geral Do Tipo De Licença Ao Usar O Adobe Workfront Planning
description: Seu acesso ao Adobe Workfront Planning depende do tipo de licença, além das permissões para objetos. Nem todos os usuários na organização têm o mesmo acesso e permissões para usar o Adobe Workfront Planning. Este artigo descreve os níveis de acesso que os usuários podem ter ao Adobe Workfront Planning.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 10dee6f9-06ff-435a-81a4-2125642fab59
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2V2i9ZZOyQ6gShXK-QUKDeCZCxcrbYwb8-mn-9kQbc8'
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
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '958'
ht-degree: 1%
---
# Visão geral dos tipos de licença ao usar o Planejamento do Adobe Workfront

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

<!--{{planning-important-intro}}-->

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

O tipo de licença do Adobe Workfront Workflow funciona em conjunto com o tipo de licença do Adobe Workfront Planning e com permissões do Planning para conceder o seguinte acesso:

* Exibir, contribuir ou gerenciar espaços de trabalho, tipos de registro e registros.
* Exibir ou gerenciar exibições.

Para obter informações sobre permissões para objetos no Workfront Planning, consulte [Visão geral das permissões de compartilhamento no Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md).

Para obter informações sobre o acesso ao Workfront Planning, consulte [Visão geral do acesso ao Adobe Planning](/help/quicksilver/planning/access/access-overview.md).

## O relacionamento entre os tipos de licença do Workflow e do Planning

Os níveis de acesso dos usuários podem ser associados aos seguintes tipos de licença:

* Tipo de licença de fluxo de trabalho
* Tipo de licença do Planning

Para obter informações, consulte [Criar e modificar níveis de acesso personalizados](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

O tipo de licenças do Planning disponíveis para atribuir usuários é diferente, dependendo do pacote do Workfront adquirido pela sua organização.

<!--

This list also exists here: \help\quicksilver\planning\planning-sta\planning-sta-overview.md
-->

Sua organização pode comprar o Workfront Planning de várias maneiras:

* Junto com um pacote de fluxo de trabalho do Workfront, com números iguais de licenças para fluxo de trabalho e planejamento. Os usuários recebem acesso à funcionalidade completa para o Adobe Workfront Workflow e o Planning.
* Junto com um pacote de fluxo de trabalho do Workfront, com números diferentes de licenças para o fluxo de trabalho e o planejamento. Os usuários recebem acesso à funcionalidade completa do Adobe Workfront Workflow e acesso limitado ao Workfront Planning.
* O Workfront Planning por si só, como um produto independente. Os usuários não recebem acesso aos recursos do Workfront Workflow e têm acesso total aos recursos do Workfront Planning. Para obter informações, consulte [Introdução ao Adobe Workfront Planning como um produto independente](/help/quicksilver/planning/planning-sta/planning-sta-overview.md).

A tabela abaixo descreve a relação entre o Workflow e os tipos de licença do Planning e os recursos dos usuários com base nessas licenças:

| Pacote do Workfront | Tipos de Licença do Planning | Tipos de licença de fluxo de trabalho | Recursos de licenciamento |
| --- | --- | --- | --- |
| Planejamento e Fluxo de Trabalho - Número igual de licenças | Padrão, Colaborador, Sem Acesso | Padrão, Claro, Colaborador | - Os tipos de licença do Planning e do Fluxo de Trabalho são configurações separadas nos níveis de acesso<br>- O tipo de licença do Planning permite as opções Padrão, Colaborador e em branco<br>- O tipo de licença do Planning pode ser deixado em branco em qualquer nível de acesso - os usuários com esse nível de acesso não têm acesso ao Planning<br>- O tipo de licença do fluxo de trabalho não pode ser deixado em branco<br>- O Planning Standard com a combinação de licenças do Colaborador do Fluxo de Trabalho não é permitido<br>- O Planning Standard pode ser selecionado somente com licenças do Workflow Light e Standard |
| Planejamento e fluxo de trabalho - Número desigual de licenças | Padrão, Sem Acesso | Padrão, Claro, Colaborador | - Os tipos de licença do Planning e do Fluxo de Trabalho são configurações separadas nos níveis de acesso<br>- O tipo de licença do Planning permite somente as opções Padrão ou Sem Acesso<br> - O Planning Standard pode ser selecionado com qualquer tipo de licença do Fluxo de Trabalho<br> - O tipo de licença do Planning pode ser Nenhum - Os usuários com esse nível de acesso não terão acesso aos dados do Planning em absoluto<br>- O tipo de licença do fluxo de trabalho não pode ser deixado em branco em nenhum nível de acesso<br>- Os usuários com a licença do Planning Standard podem exibir objetos do Fluxo de Trabalho conectados no Planning, mas não podem se conectar ou desconectar |

Para obter mais informações sobre licenciamento no Workfront Planning, consulte [Visão geral do acesso ao Adobe Workfront Planning](/help/quicksilver/planning/access/access-overview.md).

<!--
not sure if we need this anymore, this is before STA launched:

| Adobe Workfront license type                                   | Highest permissions allowed in Adobe Workfront Planning                                                                                                                                             |
|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Standard                     | <p>Users can manage workspaces, record types, records, and views. They can create, edit, or delete workspaces, record types, records, fields, and views.</p><br><p>System administrators have Manage permissions to all workspaces, including the ones they did not create.</p>                                                                                                                     |
| Light or Contributor  | <p>Users can view the workspaces shared with them, as well as the record types, records, and fields of those workspaces.</p> <br> <p>Users can view the views shared with them, but they cannot create their own. </p><br> <p>Users cannot create, edit, or delete workspaces, record types, records, or fields.</p>|
-->

<!--
Old: 
*Workfront Planning is not available for legacy Workfront licenses. 
For more information, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
-->


## Tipos de licença e permissões para espaços de trabalho e tipos de registro

Conceder permissões de usuário a um espaço de trabalho também concede a eles permissões para tipos de registro, registros e campos.

Você deve conceder aos usuários permissões separadas para exibições, além daquelas que eles têm para espaços de trabalho, para acessar e gerenciar exibições.

Considere o seguinte ao trabalhar com permissões de tipo de registro:

* Os usuários herdam automaticamente permissões de tipo de registro de espaços de trabalho.
* Quando um usuário tem Permissões de gerenciamento em um espaço de trabalho, ele não pode ter um acesso menor a um tipo de registro.
* Os usuários não podem ter mais permissões para um tipo de registro do que têm para o espaço de trabalho ao qual o tipo de registro pertence.
* Remover as permissões dos usuários para um tipo de registro não remove o acesso de Exibição para todos os tipos de registros no espaço de trabalho, pois isso não remove as permissões deles para o espaço de trabalho.

Somente os usuários com uma licença do Planning Standard podem ter permissões de Contribute ou Gerenciar para espaços de trabalho e tipos de registro. As permissões do Contribute e do Manage para espaços de trabalho e tipos de registros também são transferidas para registros e campos, por padrão.

Os administradores podem exibir todos os espaços de trabalho no sistema, inclusive aqueles que não criaram.

<!--
Lilit asked for this to be removed as there is no Planning Admin license/ access for combos: 
>[!TIP]
>
>Planning Administrator access is automatically assigned to users that you create as Administrators in the Adobe Admin Console. 
>
>For information, see [Manage users in the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

Users with all other license types can have View permissions to workspaces and record types  shared with them, as well as to their records and fields. 
-->

>[!INFO]
>
>**EXEMPLO:**
>
>Colaboradores do Planning ou Fluxo de Trabalho Os usuários do Light não podem contribuir para espaços de trabalho e seus objetos, nem gerenciá-los.
>
>Há uma indicação na caixa de compartilhamento de que os usuários não podem receber permissões para contribuir ou gerenciar um espaço de trabalho quando possuem uma licença de nível inferior, pois esses níveis de permissões estão esmaecidos.
>
>![Permissões esmaecidas para o usuário colaborador no espaço de trabalho](assets/permissions-grayed-out-for-contributor-user-on-workspace.png)


## Tipos de licença e permissões para exibições

Somente usuários com uma licença do Planning Standard podem ter permissões de gerenciamento para exibições.

Os administradores não podem acessar as exibições que não criaram. Eles devem ser compartilhados com eles.

Os usuários com todos os outros tipos de licença podem ter permissões de Exibição para exibições compartilhadas com eles.

>[!INFO]
>
>**EXEMPLO:**
>
>Os usuários do Planning Contributors ou do Workflow Light-license não podem gerenciar exibições. Eles podem aplicar filtros, classificações ou agrupamentos temporários a visualizações que podem acessar.
>
>Há uma indicação na caixa de compartilhamento de que os usuários não podem receber permissões para gerenciar uma exibição quando têm uma licença de nível inferior, pois esses níveis de permissão estão esmaecidos.
>
>![Permissões esmaecidas para usuário light no compartilhamento de exibição](assets/permissions-grayed-out-for-light-user.png)
