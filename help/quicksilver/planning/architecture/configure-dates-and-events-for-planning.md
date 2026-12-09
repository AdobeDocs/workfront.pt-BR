---
title: Configurar Trimestres Personalizados para o Adobe Workfront Planning
description: Você pode configurar trimestres, semanas, eventos e feriados personalizados em um calendário no nível do sistema para disponibilizá-lo na exibição de linha do tempo do Planning.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 6%
---
<!--add to TOC-->
<!--add to miniTOC-->

# Configurar trimestres personalizados para o Adobe Workfront Planning

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


Como administrador do Workfront, você pode criar um calendário de eventos personalizados para o Adobe Workfront Planning à medida que configura os trimestres personalizados para sua organização.

Dependendo dos produtos comprados por sua empresa, é possível configurar o seguinte número de trimestres na área de configuração do Workfront:

* Os clientes que compraram somente o Workfront podem configurar até oito trimestres personalizados para seus sistemas Adobe Workfront.

* Os clientes que compraram o Workfront e o Workfront Planning podem configurar até 100 trimestres para seus sistemas Workfront, que também estão disponíveis no Planning.

* Os clientes que compraram Workfront e Workfront Planning podem configurar semanas personalizadas para cada trimestre personalizado. As semanas personalizadas são visíveis nas exibições da linha do tempo de Planejamento.

Você pode incluir o seguinte no calendário de eventos personalizados:

* Trimestres e semanas personalizados
* <span class="preview">Feriados regionais pertencentes à sua localização</span>
* <span class="preview">Eventos personalizados</span>

Depois que esses eventos forem configurados, todos na organização verão esses eventos na exibição de linha do tempo, se ativada na área Configurações da exibição.

Para obter informações, consulte [Gerenciar a exibição da linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md).

Essa funcionalidade também está disponível no Coworker para Workfront e outras ferramentas MCP.

>[!IMPORTANT]
>
>Este artigo descreve como você pode configurar trimestres personalizados, semanas, datas e eventos quando sua empresa comprou um pacote do Workfront Planning, além de um pacote de Fluxo de trabalho. A funcionalidade descrita aqui não está disponível no Workfront quando adquirida como um pacote separado sem um pacote do Planning.
>
>Para obter informações sobre como configurar trimestres personalizados para o Workfront Planning quando sua organização não tiver comprado um pacote do Planning, consulte [Habilitar trimestres personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacote</td> 
   <td><p>Qualquer</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] pacote</td> 
   <td><p>Qualquer pacote do Planning além de um pacote do Workfront ou qualquer pacote do Planning quando adquirido como um produto independente</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] licença</td> 
   <td><p>[!UICONTROL Workflow Standard], se um pacote de Fluxo de Trabalho foi comprado</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] licença</td> 
   <td><p>[!UICONTROL Padrão de Planejamento]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>Configurações de nível de acesso</td> 
   <td>[!UICONTROL Administrador do Sistema]</td> 
  </tr> 
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Configurar trimestres personalizados, datas e eventos para o Workfront Planning

<!--title might change at production??-->

Dependendo do ambiente acessado, a configuração de trimestres personalizados, datas e eventos é diferente.

### Configurar trimestres personalizados para o Workfront Planning no ambiente de Produção

{{step-1-to-setup}}

1. Clique em **[!UICONTROL Trimestres personalizados]**.

1. Select **[!UICONTROL Habilitar Trimestres Personalizados]**.

1. Digite um nome para o trimestre personalizado. Por exemplo, &quot;T1 fiscal de 2021&quot;.
1. Datas de início e término do Select para o trimestre personalizado.

1. (Opcional) Select a opção **Inicia uma nova sequência semanal personalizada**.

   Quando selecionada, essa opção define o início do trimestre personalizado como o início da primeira semana personalizada do trimestre no modo de exibição de linha do tempo do Planning.
1. (Opcional) Na área **Formato de rótulo de semana personalizado**, escolha o **Formato** para os rótulos de semana personalizados. Escolha entre as seguintes opções:

   * **W1, W2, W3 ...** . Este é o formato padrão.
   * **FW1, FW2, FW3 ...**
   * **Semana1, Semana 2, Semana 3, ...**
   * **Personalizado**

1. (Condicional) Se você selecionou **Personalizado** para o campo **Formato**, digite um **Rótulo personalizado** para identificar as semanas personalizadas.

   As semanas personalizadas são exibidas nas exibições de linha do tempo do Planning.

   >[!TIP]
   >
   >Ao adicionar um rótulo personalizado, você pode digitar até 100 caracteres.
   >
   >Você pode indicar o nome da primeira semana e as semanas seguintes usarão o mesmo rótulo seguido de um número sequencial.
   >
   >Por exemplo, um **Rótulo personalizado** de &quot;Semana fiscal&quot; adicionará os rótulos de &quot;Semana fiscal 1, Semana fiscal 2, Semana fiscal 3 ...&quot; para o resto das semanas na sequência.

1. (Opcional) Clique em **[!UICONTROL Adicionar trimestre personalizado]** para adicionar mais trimestres personalizados ao sistema.

1. (Opcional e condicional) Para exibir trimestres e semanas personalizados no Workfront Planning, vá para uma página de tipo de registro e abra uma exibição de linha do tempo. A exibição mostra os novos trimestres e semanas personalizados.

   >[!TIP]
   >
   >Se você apenas as configurou, talvez precise atualizar a página.


   Para obter informações, consulte [Gerenciar a exibição da linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   >[!IMPORTANT]
   >
   > Não é possível salvar trimestres personalizados se houver lacunas ou sobreposições entre os trimestres.
   >![Trimestres personalizados com aviso de sobreposição](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. (Opcional) Vá para uma página de tipo de registro e abra uma exibição de linha do tempo. A exibição mostra os novos trimestres personalizados.

   Para obter informações, consulte [Gerenciar a exibição da linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Para obter informações sobre como visualizar trimestres personalizados no Workfront, consulte [Habilitar trimestres personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

<div class="preview">

### Configurar trimestres personalizados para o Workfront Planning no ambiente de Pré-visualização

Além de trimestres e semanas personalizados, você pode adicionar eventos e feriados personalizados à exibição da linha do tempo do Planning.

{{step-1-to-setup}}

1. Clique em **[!UICONTROL Datas e eventos]**.
1. Clique em uma das opções a seguir e siga as etapas das seguintes seções:

   * [Trimestres personalizados](#configure-custom-quarters)
   * [Feriados regionais](#configure-regional-holidays)
   * [Eventos personalizados](#configure-custom-events)

#### Configurar trimestres personalizados

1. Comece configurando **Datas e eventos** conforme descrito acima, em seguida, clique em **Trimestres personalizados**.

   ![Trimestres personalizados para o Planning](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. Digite um nome para o trimestre personalizado. Por exemplo, &quot;T1 fiscal de 2021&quot;.
1. Datas de início e término do Select para o trimestre personalizado.

1. (Opcional) Select a opção **Inicia uma nova sequência semanal personalizada**.

   Quando selecionada, essa opção define o início do trimestre personalizado como o início da primeira semana personalizada do trimestre no modo de exibição de linha do tempo do Planning.
1. (Opcional) Na área **Formato de rótulo de semana personalizado**, escolha o **Formato** para os rótulos de semana personalizados. Escolha entre as seguintes opções:

   * **W1, W2, W3 ...** . Este é o formato padrão.
   * **FW1, FW2, FW3 ...**
   * **Semana1, Semana 2, Semana 3, ...**
   * **Personalizado**

1. (Condicional) Se você selecionou **Personalizado** para o campo **Formato**, digite um **Rótulo personalizado** para identificar as semanas personalizadas.

   As semanas personalizadas são exibidas nas exibições de linha do tempo do Planning.

   >[!TIP]
   >
   >Ao adicionar um rótulo personalizado, você pode digitar até 100 caracteres.
   >
   >Você pode indicar o nome da primeira semana e as semanas seguintes usarão o mesmo rótulo seguido de um número sequencial.
   >
   >Por exemplo, um **Rótulo personalizado** de &quot;Semana fiscal&quot; adicionará os rótulos de &quot;Semana fiscal 1, Semana fiscal 2, Semana fiscal 3 ...&quot; para o resto das semanas na sequência.

1. (Opcional) Clique em **[!UICONTROL Adicionar trimestre personalizado]** para adicionar mais trimestres personalizados ao sistema.

   >[!IMPORTANT]
   >
   > Se sua empresa comprou o [!DNL Workfront Planning], você não poderá salvar trimestres personalizados se houver lacunas ou sobreposições entre os trimestres.
   >![Trimestres personalizados com aviso de sobreposição](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >Intervalos e sobreposições entre os trimestres são permitidos somente para [!DNL Workfront] clientes.

1. (Opcional e condicional) Para exibir trimestres e semanas personalizados no Workfront Planning, vá para uma página de tipo de registro e abra uma exibição de linha do tempo. A exibição mostra os novos trimestres e semanas personalizados.

   Para obter informações, consulte [Gerenciar a exibição da linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Para obter informações sobre como visualizar trimestres personalizados no Workfront, consulte [Habilitar trimestres personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


#### Configurar feriados regionais

1. Comece configurando **Datas e eventos** conforme descrito acima, em seguida, clique em **Feriados regionais**.

   ![Feriados regionais na Configuração](assets/regional-holidays-in-setup.png)

1. Comece digitando o nome de um país na caixa de pesquisa **Calendários não selecionados** e clique no ícone + para adicioná-lo à lista **Calendários selecionados** ou selecione feriados individuais para adicionar ao calendário.

   Na visualização do calendário à direita, você começa a ver os feriados associados ao calendário ou feriados escolhidos.

   O Workfront configura os calendários disponíveis e eles não podem ser editados.
1. (Opcional) Expanda um dos calendários selecionados e desmarque os feriados que você não deseja incluir.

   O calendário é salvo automaticamente.

1. Vá para **Menu Principal** > **Planejamento** > um espaço de trabalho > um tipo de registro > um modo de exibição de linha do tempo para exibir a seção **Feriados e eventos** na parte superior do modo de exibição de linha do tempo. Você deve selecionar para exibir esta seção nas **Configurações** do seu modo de exibição.

   Para obter informações, consulte [Gerenciar a exibição da linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md).

#### Configurar eventos personalizados

1. Comece configurando **Datas e eventos** conforme descrito acima, em seguida, clique em **Eventos personalizados**.

   ![Eventos personalizados na Instalação](assets/custom-events-in-setup.png)

1. Siga um destes procedimentos:

   * Comece digitando o nome de um evento no calendário padrão de **Eventos personalizados** e adicione uma **Data de início** e uma **Data de término**.

     >[!TIP]
     >
     >O calendário de Eventos personalizados está disponível por padrão, mas um administrador pode renomeá-lo.
   * No **menu suspenso**, selecione outro calendário ou clique em **Novo calendário de eventos** para criar um. Adicione um **Nome** e clique em **Criar**.
   * Clique em **Carregar arquivo** para adicionar um arquivo CSV, Excel ou iCalendar (.ics) que contenha seus eventos.
   * Clique duas vezes em um dia no calendário para abrir a caixa **Novo evento** e adicionar um evento personalizado, escolha um **Nome**, um **Calendário de eventos**, uma **Cor**, uma **Data de início** e uma **Data de término** para salvá-lo.

   Na visualização do calendário à direita, você começa a ver os eventos do calendário selecionado.

   O calendário é salvo automaticamente.
1. (Opcional) Para remover um evento do calendário, passe o mouse sobre o nome do evento na lista à esquerda do calendário, em seguida, clique em **Mais** > **Excluir**. O evento é removido imediatamente do calendário e não pode ser recuperado.

1. Vá para **Menu Principal** > **Planejamento** > um espaço de trabalho > um tipo de registro > um modo de exibição de linha do tempo para exibir a seção **Feriados e eventos** na parte superior do modo de exibição de linha do tempo. Você deve selecionar para exibir esta seção nas **Configurações** do seu modo de exibição.

   Para obter informações, consulte [Gerenciar a exibição da linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md).

</div>
