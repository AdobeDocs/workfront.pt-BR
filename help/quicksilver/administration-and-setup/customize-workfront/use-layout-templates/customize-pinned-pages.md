---
title: Personalizar páginas fixadas usando um modelo de layout
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: Em um modelo de layout, você pode fixar as páginas que deseja que os usuários sempre tenham disponíveis na parte superior do Adobe Workfront. Elas podem ser páginas acessadas pelo menu principal ou pelos painéis.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 12%
---
# Personalizar páginas fixadas usando um modelo de layout

{{preview-fast-release-general}}

Em um modelo de layout, você pode fixar as páginas que deseja que os usuários sempre tenham disponíveis na parte superior do Adobe Workfront. Elas podem ser páginas acessadas por meio do ![ícone do menu principal](assets/main-menu-icon-left-nav.png) ou painéis.

Quaisquer pins adicionados por seus usuários são exibidos à direita dos pinos adicionados no modelo de layout.

Para obter mais informações sobre como fixar páginas, consulte [Fixar páginas para personalizar seu espaço de trabalho](../../../workfront-basics/the-new-workfront-experience/pin-pages.md).

Para obter mais informações sobre modelos de layout, consulte [Criar e gerenciar modelos de layout](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).

Para obter informações sobre modelos de layout para grupos, consulte [Criar e modificar modelos de layout de um grupo](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md).

Após configurar um modelo de layout, você deve atribuí-lo aos usuários para que as alterações feitas fiquem visíveis para outros usuários. Para obter informações sobre como atribuir um modelo de layout aos usuários, consulte [Atribuir usuários a um modelo de layout](../use-layout-templates/assign-users-to-layout-template.md).

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Pacote do Adobe Workfront</td> 
   <td><p>Qualquer</p></td> 
  </tr> 
  <tr> 
   <td>Licença do Adobe Workfront</td> 
   <td><p>Padrão</p>
       <p>Plano</p></td>
  </tr> 
  </tr> 
  <tr> 
   <td>Configurações de nível de acesso</td> 
   <td> <p>Para executar essas etapas no nível do sistema, você precisa do nível de acesso Administrador do sistema.</p>
        <p>Para executá-las para um grupo, você deve ser um gerente desse grupo.</p> </td> 
  </tr> 
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Fixar páginas usando um modelo de layout

1. Comece a trabalhar em um modelo de layout, conforme descrito em [Criar e gerenciar modelos de layout](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).
1. Em **Área de navegação superior**, clique em **Adicionar novo pino**.

1. No menu suspenso exibido, siga um destes procedimentos:

   * Select das seguintes áreas:

     * Calendários
     * Painéis
     * Documentos
     * Metas
     * Página inicial
     * Minhas atualizações
     * Portfólios
     * Programas
     * Projetos
     * Relatórios
     * Solicitações
     * Recursos
     * Cenários
     * Equipes
     * Modelos
     * Planilhas de horas
     * Usuários
     * Blueprints
     * Em Planejamento
     * <span class="preview">Aplicativo personalizado</span>

     >[!NOTE]
     >
     > <span class="preview">Aplicativos personalizados devem ser criados separadamente antes de serem disponibilizados como opções do Menu Principal. Para obter mais informações, consulte [Criar um aplicativo personalizado para o Workfront com o Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).</span>

     >[!IMPORTANT]
     >
     >Para exibir as áreas Metas, Cenários e Planejamento, são necessárias licenças adicionais.
     >
     >* Para obter informações sobre as Metas do Workfront, consulte [Visão geral das Metas do Adobe Workfront](../../../workfront-goals/goal-management/wf-goals-overview.md).
     >
     >* Para obter informações sobre o planejador de cenários do Workfront, consulte [Visão geral do planejador de cenários](../../../scenario-planner/scenario-planner-overview.md).
     >
     >* Para obter informações sobre o Workfront Planning, consulte [Introdução ao Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

   * Clique em **Adicionar um painel**.
     * Digite um nome descritivo no campo **Nome do link rápido**.
     * Select o tipo de painel e escolha um painel.
     * Clique em **Adicionar**.

1. Repita a etapa anterior para fixar quaisquer outras páginas.

1. (Opcional) Para renomear, reordenar e remover as páginas fixadas:

   1. Clique no ícone do menu Mais ![ícone Mais](assets/more-icon.png) na linha de marcadores e selecione **Gerenciar marcadores**.
   1. Na caixa **Gerenciar Pins**, siga um ou mais destes procedimentos:

      * Clique no ícone **Editar** para renomear uma página fixada. Digite o novo nome e clique no ícone de marca de seleção para confirmar.
      * Arraste e solte as páginas fixadas na ordem em que deseja que elas apareçam.
      * Clique no ícone **Excluir** para remover uma página fixada da lista.

1. Continue personalizando o modelo de layout. Você pode clicar em **Aplicar** a qualquer momento para salvar seu progresso.

   Ou

   Se tiver terminado de personalizar, clique em **Salvar e Fechar**.
