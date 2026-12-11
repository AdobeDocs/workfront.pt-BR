---
title: Visão Geral das Permissões de Compartilhamento no Adobe Workfront Planning
description: Nem todos os usuários na organização têm o mesmo acesso e permissões para usar o Adobe Workfront Planning. Este artigo descreve as informações gerais sobre compartilhamento ou remoção de permissões de um espaço de trabalho ou exibição do Adobe Workfront Planning.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 698036a6-b3b4-44a9-91ee-63fdb6a646a1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/eF7kBTsursbrsXr8Lo6ql6U5JBLQDvi6nw4JDpRxClw'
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
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1587'
ht-degree: 5%
---
<!--over time, this article should look like this one does: https://eperienceleague.adobe.com/docs/workfront/using/basics/grant-request-object-permissions/sharing-permissions-on-objects-overview.html?lang=en-->

<!--remove the Prod and Preview references when we release to Prod-->

# Visão geral das permissões de compartilhamento no Planejamento do Adobe Workfront


<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Você pode compartilhar ou remover permissões de um espaço de trabalho, tipo de registro ou exibição do Adobe Workfront Planning.

Também é possível compartilhar formulários de solicitação do Planning. Para obter informações, consulte [Criar e gerenciar um formulário de solicitação no Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

Este artigo descreve os níveis de permissão para espaços de trabalho do Workfront Planning, tipos de registro, registros, campos e exibições.

## Objetos que você pode compartilhar no Adobe Workfront Planning

Você pode compartilhar manualmente alguns objetos do Workfront Planning, enquanto outros objetos herdam essas permissões de outros objetos.

Você pode compartilhar manualmente os seguintes objetos no Workfront Planning:

* Espaços de trabalho

  * Você pode compartilhar espaços de trabalho dentro de sua organização com usuários, grupos, equipes, empresas e funções de trabalho.
  * Quando você compartilha um espaço de trabalho, todos os tipos de registro, registros e campos associados aos espaços de trabalho também são compartilhados.
  * Quando você compartilha um espaço de trabalho, as exibições não são compartilhadas. As exibições são compartilhadas separadamente.

  Para obter mais informações, consulte [Compartilhar espaços de trabalho](/help/quicksilver/planning/access/share-workspaces.md)

* Tipos de registro

  * Você pode compartilhar tipos de registros dentro da organização com usuários, grupos, equipes, empresas e funções de trabalho.
  * O nível de permissões concedidas para o espaço de trabalho é exibido como Permissões herdadas para o tipo de registro.
  * Não é possível compartilhar um tipo de registro com um nível de permissão superior ao do usuário no espaço de trabalho.

  Para obter mais informações, consulte [Compartilhar tipos de registros](/help/quicksilver/planning/access/share-record-types.md).

* Registros

  * Você pode compartilhar registros com pessoas dentro da organização, com usuários, grupos, equipes, empresas e funções de trabalho.
  * Por padrão, os usuários herdam permissões do espaço de trabalho e do tipo de registro.
  * Não é possível compartilhar um registro com um nível de permissão superior ou inferior ao que o usuário tem no tipo de registro.

  Para obter mais informações, consulte [Compartilhar registros](/help/quicksilver/planning/access/share-records.md).

* Campos

  * Você pode compartilhar campos dentro da organização com usuários, grupos, equipes, empresas e funções de trabalho.
  * O acesso a um campo vem da combinação das seguintes configurações:

    * **Permissões herdadas**: por padrão, um campo herda o mesmo acesso que alguém tem no tipo de registro. Você pode desativar as Permissões herdadas e conceder aos usuários um acesso ao campo menor do que eles têm para o tipo de registro.
    * O **Todos com acesso ao tipo de registro podem exibir** ou **Somente pessoas convidadas podem acessar a seleção**. Você pode permitir que qualquer pessoa com permissões para o espaço de trabalho exiba o campo ou conceder permissões somente a entidades individuais.

  Para obter mais informações, consulte [Compartilhar campos](/help/quicksilver/planning/access/share-fields.md).

* Exibições

  * Você deve fornecer aos usuários, incluindo Administradores do sistema, permissões para acessar exibições separadamente de suas permissões para acessar espaços de trabalho.
  * Quando você compartilha uma exibição, todos os elementos da exibição são compartilhados, incluindo filtros, agrupamento, classificação ou Configurações.
  * Quando você compartilha uma exibição, os registros visíveis na exibição não são compartilhados. Os registros devem ser compartilhados por espaços de trabalho de compartilhamento.
  * Você pode compartilhar uma visualização publicamente, com pessoas de fora da organização, ao gerar um link público para uma visualização. As pessoas que acessam a página de registro de um link público podem exibir todos os registros e seus campos, incluindo registros e campos conectados.

  Para obter mais informações, consulte [Compartilhar modos de exibição](/help/quicksilver/planning/access/share-views.md).


## Considerações sobre o compartilhamento de objetos no Adobe Workfront Planning

* Seu tipo de licença do Adobe Workfront funciona em conjunto com suas permissões do Workfront Planning para fornecer acesso a exibir, contribuir ou gerenciar espaços de trabalho e seus objetos.

  Para obter informações sobre como os tipos de licença afetam os níveis de permissão do Workfront Planning, consulte [Visão geral do tipo de licença ao usar o Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).
* Os administradores do sistema podem gerenciar todos os espaços de trabalho no sistema, inclusive aqueles que não criaram.
* Outros usuários, incluindo Administradores do sistema, só podem acessar as exibições que criaram ou que foram compartilhadas com eles. Os administradores do sistema só podem receber permissões para Gerenciar uma visualização.

* Ao compartilhar espaços de trabalho e tipos de registro com outras pessoas, o nível de permissão do tipo de registro é automaticamente herdado para os registros e campos associados a eles por padrão.

* Você pode compartilhar objetos do Planning das seguintes maneiras:

  * Internamente, você pode compartilhar objetos do Workfront Planning com as seguintes entidades do Workfront:

    * Usuários
    * Grupos
    * Equipes
    * Empresas
    * Funções de trabalho

    É possível compartilhar um objeto do Planning com até 100 entidades por objeto.

  * Internamente, compartilhando um link para um espaço de trabalho ou para uma exibição com outros usuários do Planning. Existem os seguintes cenários:

    * Os usuários que recebem o link para um espaço de trabalho devem ser usuários ativos e fazer logon no Workfront para acessar o espaço de trabalho.
    * Os usuários que recebem um link Compartilhamento interno para uma exibição devem ser usuários ativos e fazer logon no Workfront para acessar a exibição.
  * Externamente, compartilhando um link de compartilhamento Público com uma visualização com usuários externos que não têm uma conta do Workfront.

## Permissões de compartilhamento para objetos do Adobe Workfront Planning

As tabelas nas seções a seguir ilustram o nível de permissões que você pode selecionar ao compartilhar um espaço de trabalho ou uma exibição e qual funcionalidade cada nível permite.

>[!IMPORTANT]
>
>Nem todos os usuários podem ter os níveis de permissão descritos abaixo. A licença individual dos usuários determina o nível de permissões que eles podem receber para objetos do Workfront Planning.
>
>Somente os usuários com licença Padrão (ou Plano) podem ter permissões de Contribute ou Gerenciar para espaços de trabalho e Gerenciar permissões para exibições.
> 
>Os usuários com todos os outros tipos de licença podem ter permissões de Exibição para espaços de trabalho e exibições.
>
>Para obter informações, consulte [Visão geral do tipo de licença ao usar o Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).


### Permissões para espaços de trabalho

Você deve conceder aos usuários permissão aos espaços de trabalho para permitir que eles tenham acesso às seguintes entidades:

* Espaços de trabalho
* Tipos de registro
* Registros
* Campos

A seguir estão os níveis de permissões para espaços de trabalho:

|        | Gerenciar | Contribuir | Exibir |
|--------|--------|------------|-------|
| Editar | ✓ |            |       |
| Compartilhar | ✓ |            |       |
| Excluir | ✓ |            |       |
| Exibir | ✓ | ✓ | ✓ |


Além das permissões descritas na tabela acima, você também pode alterar o proprietário de um espaço de trabalho ao compartilhá-lo. Para obter informações, consulte [Compartilhar espaços de trabalho](/help/quicksilver/planning/access/share-workspaces.md).


### Permissões para tipos de registro

<!--
 old access:
In the Production environment, Record Type permissions are always inherited when you grant permissions to the workspace.

The following are the levels of permissions for record types: 


|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |            |       |
| Delete | ✓      |            |       |
| Edit   | ✓      |            |       |
| View   | ✓      | ✓          | ✓     |

-->

As permissões de Tipo de registro são sempre herdadas ao conceder permissões ao espaço de trabalho.

Você pode remover as permissões herdadas do tipo de registro recebidas do espaço de trabalho.

Você pode conceder aos usuários permissões mais baixas no tipo de registro do que no espaço de trabalho.

No entanto, você não pode fazer o seguinte:

* Conceda permissões mais altas para o tipo de registro do que os usuários têm no espaço de trabalho.
* Conceda aos gerentes de espaço de trabalho permissões mais baixas em um tipo de registro.
* Remova as permissões de Exibição ao tipo de registro ou ao espaço de trabalho removendo usuários das permissões de tipo de registro.\
  <!--* <span class="preview">In the Preview environment, you can give specific users permissions to a record type, regardless of their permission to the workspace. They would be able to access the record type directly from a link or through the API.</span>-->

Existem os seguintes cenários: <!--will this table change with manual permissions to "only invited users"??-->

| Permissões do Workspace | Permissões herdadas automáticas para um Tipo de Registro | Possíveis permissões de Tipo de registro quando Permissões herdadas estão desativadas (concedidas manualmente) |
|--------|--------|-------------|
| Gerenciar | Gerenciar | Gerenciar, remover permissões* |
| Contribuir | Contribuir | Permissões para Colaborar, Exibir, Remover* |
| Exibir | Exibir | Exibir, remover permissões* |

>[!NOTE]
>
>*Quando você remove permissões de um tipo de registro, os usuários ainda retêm permissões de Exibição para o espaço de trabalho e todos os tipos de registro, a menos que você remova as permissões deles do espaço de trabalho.

### Permissões para registros

Por padrão, as permissões de registro são herdadas do tipo de registro ao conceder permissões ao espaço de trabalho e ao tipo de registro.

<!--
In the Production environment, the following are the levels of permissions for records: 


|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |     ✓       |       |
| Delete | ✓      |     ✓       |       |
| Edit   | ✓      |    ✓        |       |
| View   | ✓      | ✓          | ✓     |
-->

A seguir estão os níveis de permissões para registros:

|        | Gerenciar | Exibir |
|--------|--------|-------|
| Criar | ✓ |       |
| Excluir | ✓ |       |
| Editar | ✓ |       |
| Exibir | ✓ | ✓ |

As permissões de registro são sempre herdadas ao conceder permissões ao espaço de trabalho e ao tipo de registro.

Você pode remover as permissões herdadas do registro recebidas do tipo de registro. Os gerentes e criadores de registro do Workspace retêm as permissões Gerenciar para o registro.

Não é possível conceder aos usuários permissões mais baixas ou mais altas no registro do que no tipo de registro.

Existem os seguintes cenários:

| Workspace e permissões de tipo de registro | Permissões herdadas automáticas de um Registro | Possíveis permissões de registro quando permissões herdadas estão desativadas (concedidas manualmente) |
|--------|--------|-------------|
| Gerenciar | Gerenciar | Gerenciar, remover permissões* |
| Contribuir | Gerenciar | Gerenciar, remover permissões* |
| Exibir | Exibir | Exibir, remover permissões* |

>[!NOTE]
>
>*Quando você remove permissões de um registro, os usuários ainda retêm permissões de Exibição para o espaço de trabalho e o tipo de registro, a menos que você remova as permissões deles do espaço de trabalho.

### Permissões para registrar campos

<!--

#### Permissions to record fields in the Production environment


Permissions to edit field settings are inherited from the record type, when you grant permissions to the workspace and the record type.

The following permissions refer to the fields settings and not to the values associated with each field. To edit field values you must have permissions to edit records. 

|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |            |       |
| Delete | ✓      |            |       |
| Edit   | ✓      |            |       |
| View   | ✓      | ✓          | ✓     |
-->

As permissões para configurações de campo são herdadas do tipo de registro, quando você concede permissões ao espaço de trabalho e ao tipo de registro.

As permissões a seguir se referem às configurações de campos e não aos valores associados a cada campo.

|        | Gerenciar | Contribuir | Exibir |
|--------|--------|------------|-------|
| Criar | ✓ |            |       |
| Excluir | ✓ |            |       |
| Editar | ✓ |            |       |
| Exibir | ✓ | ✓ | ✓ |


As permissões para valores de campo são herdadas do tipo de registro e funcionam em conjunto com permissões para os registros.

É possível gerenciar permissões para os valores de campos individuais e restringir campos que podem conter informações confidenciais.

Você pode conceder as seguintes permissões aos valores de campo compartilhando um campo:

|        | Gerenciar | Exibir |
|--------|--------|------|
| Excluir | ✓ |      |
| Editar | ✓ |      |
| Exibir | ✓ | ✓ |

Os usuários devem ter pelo menos permissões de Exibição para o tipo de registro para acessar os campos.

<div class="preview">

Pode ser necessário acesso adicional a Dados financeiros no nível de acesso de um usuário para acessar campos do tipo moeda. Para obter informações, consulte [Criar campos](/help/quicksilver/planning/fields/create-fields.md).

</div>

### Permissões para visualizações

Você deve conceder permissões separadas para exibições de registros. A concessão de permissões para o espaço de trabalho não concede permissões para as exibições de registros no espaço de trabalho.

Você deve conceder aos usuários permissão para exibições para permitir que eles tenham acesso aos seguintes elementos de exibição:

* Filtros
* Visibilidade do campo
* Ordenar
* Agrupamento
* Altura da linha
* Configurações

Você pode compartilhar visualizações interna ou publicamente.

A seguir estão os níveis de permissões para exibições e elementos de exibição:

| Compartilhamento interno | Gerenciar (somente pessoas convidadas podem acessar) | Exibir (somente pessoas convidadas podem acessar) | Todos no espaço de trabalho podem visualizar* |
|--------|--------|-------|------------------------------|
| Editar | ✓ |       |                            |
| Excluir | ✓ |       |                            |
| Compartilhar | ✓ |       |                           |
| Exibir | ✓ | ✓ | ✓ |
| Aplicar | ✓ | ✓ | ✓ |

| Compartilhamento público | Exibir |
|--------|-------|
| Exibir | ✓ |
| Aplicar | ✓ |

>[!NOTE]
>
>*Os usuários devem ter permissões de Visualização ou superiores em um espaço de trabalho para obter esse acesso de visualização.


<!--
old view permissions, before sharing View permissions to a view through a workspace:
|        | Manage | View  |
|--------|--------|-------|
| Edit   | ✓      |       |                            
| Delete | ✓      |       |                            
| Share  | ✓       |       |                           
| View   | ✓      | ✓     |                         
| Apply  | ✓      | ✓     |


|        | Manage (Only invited people can access) | View (Only invited people can access)  |Everyone in the workspace can view*|
|--------|--------|-------|------------------------------|
| Edit   | ✓      |       |                            |
| Delete | ✓      |       |                            |
| Share  | ✓       |       |                           |
| View   | ✓      | ✓     | ✓                         |
| Access the view  | ✓      | ✓     | ✓                          |
| Apply temporary filters, groupings, sort  | ✓      | ✓     | ✓                          |
-->
