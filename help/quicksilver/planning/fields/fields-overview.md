---
title: Visão Geral dos Campos do Workfront Planning
description: Você pode adicionar novos campos no Adobe Workfront Planning que reflitam o ciclo de vida de sua organização. Os campos são atributos de tipos de registro.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: a1ad5ada-5010-4dec-934e-a49a3e28aa5f
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/jiru3zJiLp4ucCSjSRkDC-9OFRYvFVtqKz6-uPFNHOc'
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
source-wordcount: '542'
ht-degree: 3%
---
# Visão geral dos campos do Workfront Planning

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->


{{planning-important-intro}}

Você pode adicionar novos campos no Adobe Workfront Planning que reflitam o ciclo de vida de sua organização. Os campos são atributos de tipos de registro.


## Considerações sobre campos do Adobe Workfront Planning

* Você pode criar campos somente a partir da exibição de tabela de uma página do tipo registro. Os campos são exibidos como colunas na exibição de tabela. Todos os campos associados a um tipo de registro também são exibidos na página de registro.

  Para obter informações sobre como gerenciar colunas de tabela (ou campos de registro), consulte [Gerenciar a exibição de tabela](/help/quicksilver/planning/views/manage-the-table-view.md).

  Para obter informações sobre como gerenciar campos, consulte também os seguintes artigos:

  * [Editar configurações de campo](/help/quicksilver/planning/fields/edit-fields.md)
  * [Excluir campos](/help/quicksilver/planning/fields/delete-fields.md)

* Os nomes de campos são exclusivos para um tipo de registro.

<!--
<div class="preview">

* Field names have the following restrictions: 

    * They cannot contain brackets, parentheses, colons, braces.
    * They cannot contain formula expressions. For information, see [Formula fields](/help/quicksilver/planning/fields/formula-fields.md).

</div>
-->

* Os campos associados a um tipo de registro estão disponíveis para serem associados a todos os registros desse tipo. <!--will this change and will the fields be available for other record types, too?! Also, the next bullet might need to change too if this one changes -->

* Campos associados a um tipo de registro não podem ser adicionados a outro tipo de registro. <!-- this will change when they open the Field library tab when creating a field-->

* Os campos adicionados a um tipo de registro global são automaticamente adicionados a um espaço de trabalho secundário onde esse tipo de registro foi importado anteriormente.

<div class="preview">

* Os campos adicionados ao espaço de trabalho secundário de um tipo de registro existem somente no espaço de trabalho secundário. Eles não são adicionados ao espaço de trabalho primário do tipo de registro global.

</div>

* Você pode criar campos manual ou automaticamente das seguintes maneiras:

  * Manualmente:

    * Ao adicionar colunas na exibição de tabela de uma página do tipo registro. As colunas da tabela são os campos associados ao tipo de registro. São os mesmos campos exibidos na página de um registro.

      Não é possível criar campos a partir da página do registro.

    * Ao conectar tipos de registro. É possível criar campos de registro vinculados ao adicionar uma nova conexão entre dois tipos de registro ou um tipo de registro e tipos de objeto de outros aplicativos.

      Para obter mais informações sobre como conectar tipos de registro, consulte [Conectar tipos de registro](/help/quicksilver/planning/architecture/connect-record-types.md).

    * Ao importar campos existentes do Workfront.

      Para obter informações, consulte [Importar campos do Adobe Workfront](/help/quicksilver/planning/fields/import-fields-from-workfront.md).


  * Automaticamente:

    * Ao criar um tipo de registro:

      * Nome
      * Descrição
      * Data de início
      * Data final
      * Status. Os valores padrão para status de registro são:
        * Desenvolvimento
        * Planejado
        * Ativo
        * Concluídos
        * Em Espera

      É possível adicionar mais valores ou renomear os existentes.

    * Ao criar um espaço de trabalho a partir de um modelo.

      Para obter informações, consulte [Criar espaços de trabalho](/help/quicksilver/planning/architecture/create-workspaces.md).

    * Ao importar tipos de registro usando um arquivo Excel ou CSV.

      Para obter mais informações, consulte [Criar tipos de registro](/help/quicksilver/planning/architecture/create-record-types.md).

* Os campos do Workfront Planning não podem ser acessados no Workfront.

* Os campos de objetos do Workfront só podem ser acessados no Workfront Planning quando você conecta tipos de registro a tipos de objeto do Workfront e adiciona campos vinculados ou de pesquisa a partir de objetos do Workfront. Para obter informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).

* É possível exibir e atualizar as configurações dos campos criados por você ou por qualquer outro usuário, se você tiver permissões de gerenciamento para o espaço de trabalho e o tipo de registro ao qual o campo pertence.

* É possível ter até 500 campos para um tipo de registro.

* Os nomes de campos podem ter até 250 caracteres.

* Ao excluir um tipo de registro ou espaço de trabalho, todos os campos associados a eles e aos valores dos campos também são excluídos e não podem ser recuperados. <!-- this might change with a possible recycle bin solution?!-->
* Quando você exclui campos que fazem parte de uma expressão de fórmula, o campo de fórmula é alterado.
* Quando você altera uma expressão de fórmula e esse campo de fórmula é referenciado em outros campos de fórmula, as fórmulas adicionais também são afetadas.
