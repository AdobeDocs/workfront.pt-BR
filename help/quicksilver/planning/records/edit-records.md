---
title: Editar registros
description: É possível editar informações de registro no Adobe Workfront Planning. Você deve criar tipos de registro antes de começar a criar e editar registros.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 981b8e44-b548-4f94-bf89-5f5dec3a6166
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/yrm4kF5GdUGyOaR1AraNwLk3HHpEm1lEkT6r9HQsd4Q'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '3191'
ht-degree: 1%
---
# Editar registros

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

É possível editar informações de registro no Adobe Workfront Planning editando os valores dos campos associados aos registros.

Você deve criar tipos de registro antes de começar a criar e editar registros.

Para obter informações, consulte [Criar tipos de registro](/help/quicksilver/planning/architecture/create-record-types.md).

Para obter informações sobre como criar registros, consulte [Criar registros](/help/quicksilver/planning/records/create-records.md).

&lt;!— mencione aqui que os campos na exibição Detalhes são os mesmos da exibição de tabela — este artigo é vinculado da opção Gerenciar exibições de registro para fazer referência a essas informações—>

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
   <td role="rowheader"><p>Pacote do Adobe Workfront</p></td> 
   <td> 
<ul> 
<li><p>Qualquer Workfront ou Fluxo de trabalho com um pacote do Planning</p></li>
Ou
<li><p>Qualquer pacote do Planning quando adquirido como um produto independente</p></li></ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Licença do Adobe Workfront</p></td> 
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>licença do Adobe Planning</p></td> 
   <td><p>Planejamento padrão</p>
   </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>Configuração de licença do Adobe Workfront</p></td> 
   <td><p><span class="preview">É necessário ter acesso para Editar Dados Financeiros para editar campos do tipo moeda</span></p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Permissões de objeto</p></td> 
   <td>   <p>Contribuir com ou mais permissões para um espaço de trabalho, tipo de registro e gerenciar permissões para um registro</p>  
   <p>Os administradores do sistema têm permissões para todos os espaços de trabalho, incluindo aqueles que não criaram</p> </td> 
  </tr>   
</tbody> 
</table>

Para obter mais informações sobre requisitos de acesso do Workfront, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++   

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td> <p>Standard</p> 
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>  <p>Contribute or higher permissions to a workspace and record type </a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>
  -->

## Considerações sobre a edição de registros

* É possível editar registros criados ou registros criados por outras pessoas, se você tiver recebido permissões para o espaço de trabalho.
* É possível editar campos de registro nas seguintes áreas:

  * A visualização do registro em uma exibição de registro
  * A página de detalhes do registro
  * Em linha, em uma exibição de tabela.
  * A exibição de calendário e linha do tempo ao redimensionar ou arrastar e soltar os registros. Isso atualiza as datas dos registros.

* Quando um usuário edita um registro em uma exibição, as alterações são visíveis imediatamente em todas as exibições e nas páginas de registro para todos os outros usuários.

* Os seguintes tipos de campos são atualizados automaticamente e não é possível editar seus valores manualmente:
  * Campos vinculados de outros registros
  * Campos do tipo fórmula
  * Campos do sistema (Criado por, Data de criação, Última modificação por, Última data de modificação, Data de aprovação, Aprovado por, ID do registro)
* Se os registros exibidos estiverem vinculados a outros registros, as novas informações dos registros que você está editando serão refletidas nos registros vinculados em todos os espaços de trabalho onde esse registro estiver vinculado.
* Não é possível editar registros em massa. <!--this will probably change-->
* Os URLs são reconhecidos como links em tipos de campo de texto de linha única somente quando começam com o seguinte: http://, https://, ftp:// ou <www>. .
* Você pode adicionar uma imagem de capa a cada registro. A imagem é exclusiva para cada registro e não se aplica a todos os registros do mesmo tempo. Para obter informações, consulte [Adicionar uma imagem de capa a um registro](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).
* É possível editar a ordem dos campos na página de detalhes de um registro. Para obter mais informações, consulte [Gerenciar o layout da página de registro](/help/quicksilver/planning/records/manage-the-record-page.md).
* É possível editar as datas de Início e Término de um registro redimensionando ou reposicionando os registros nas exibições de linha do tempo e calendário.

  Não é possível redimensionar ou reposicionar registros quando as datas de Início e Término escolhidas para o registro são somente leitura. Por exemplo, não é possível redimensionar ou reposicionar o registro em uma exibição de linha do tempo e calendário ao usar campos de pesquisa ou fórmula para as datas Inicial e Final de um registro. <!--this also repeats below, for the timeline and the calendar views; also update there, if this changes-->

  Para editar as datas dos registros, consulte uma das seguintes seções neste artigo:

  * [Editar um registro na exibição de calendário de um tipo de registro](#edit-a-record-in-the-calendar-view-of-a-record-type)
  * [Editar um registro na exibição de linha do tempo de um tipo de registro](#edit-a-record-in-the-timeline-view-of-a-record-type)

<!--
<div class="preview">

* Single-line text and number fields can be set to have unique values. Any duplicate values are highlighted with a warning. For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md). 

</div>
-->

## Editar registros

É possível editar um registro das seguintes áreas:

* [A exibição de tabela](#edit-a-record-inline-in-the-table-view-of-a-record-type)
* [A visualização da linha do tempo](#edit-a-record-in-the-timeline-view-of-a-record-type)
* [A visão do calendário](#edit-a-record-in-the-calendar-view-of-a-record-type)
* [A visualização do registro em uma exibição](#edit-a-record-from-the-records-preview-in-a-view)
* [A página do registro](#edit-a-record-from-the-records-page)
* [Um objeto Workfront na seção Planejamento](#edit-a-record-from-a-workfront-object-in-the-planning-section)

### Editar um registro incorporado na exibição de tabela de um tipo de registro

Ao editar registros na exibição de tabela, há uma indicação de qual campo está sendo editado por outros usuários no momento em que você está visualizando o registro.

Para obter mais informações, consulte [Gerenciar exibições de registros](/help/quicksilver/planning/views/manage-record-views.md).

Quando você adiciona um novo registro após o último em um agrupamento ou subagrupamento, o Workfront atualiza automaticamente os campos incluídos nos agrupamentos para os novos registros. Você pode editar esses campos manualmente, se necessário, e os registros podem ser removidos do agrupamento.

Para obter informações, consulte [Criar registros](/help/quicksilver/planning/records/create-records.md).

{{step1-to-planning}}

1. Clique no espaço de trabalho cujos registros você deseja editar

   O espaço de trabalho é aberto e os tipos de registro são exibidos como cartões.
1. Clique em um cartão de tipo de registro.

   A página de tipo de registro é aberta.
1. (Condicional) Clique na guia de um modo de exibição de tabela ou clique em **+ Modo de Exibição** para criar um modo de exibição de tabela. A exibição em tabela deve ser a padrão, a menos que você tenha visualizado o tipo de registro em outro tipo de exibição ao acessá-lo pela última vez.

   Os registros associados ao tipo de registro selecionado são exibidos na exibição de tabela.

1. (Opcional) Clique na caixa de pesquisa e adicione uma palavra-chave para localizar um registro que deseja editar.

   <!--
    >[!TIP]
    >
    >You can use the following keyboard combination to open the global search box from any Workfront Planning page and search for records:
    >
    >* CTRL+K for Windows
    >* ⌘+K for Mac
    >
    >![Global search box](assets/global-search-box.png)
    -->

   <!--update the screen shot above-->

1. Clique dentro da linha de um registro para começar a editar informações sobre o registro em linha.

   ![Editar campo de parágrafo de registro com exibição de tabela de formatação](assets/edit-record-paragraph-field-with-formatting-table-view.png)

   >[!TIP]
   >
   >  Não é possível editar as informações dos seguintes campos, pois eles são somente leitura e o Workfront os atualiza automaticamente:
   >  
   >  * Campos de pesquisa de conexão criados por tipos de registro de conexão e campos de pesquisa adicionados. Para obter mais informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Campos dos seguintes tipos: Criado por, Data de criação, Última modificação por, Data da última modificação, Campos de fórmula.

1. (Opcional e condicional) Ao editar um campo do tipo Parágrafo, use as seguintes opções de formatação de **Rich Text**:

   * Negrito
   * Itálico
   * Sublinhar
   * Adicionar um link
   * Adicionar uma lista com marcadores
   * Adicionar uma lista numerada

   <!--update screen shot at release of new rich test box and move it below the next step-->

   ![Barra de ferramentas de rich text no campo de parágrafo](assets/rich-text-toolbar-on-paragraph-field.png)

   <!--
    1. <span class="preview">(Optional) Click the **Expand** icon ![Expand icon](assets/expand-icon.png) in the upper-right corner of the rich-text editing box to enlarge it, add your changes, then click **Save**.</span>
    -->

1. (Opcional) Clique duas vezes em um campo de registro conectado para adicionar registros ou objetos conectados a outro registro. Para obter mais informações, consulte [Conectar registros](/help/quicksilver/planning/records/connect-records.md).
1. Pressione **Enter** no teclado ou clique fora de uma linha para salvar as alterações. As alterações são salvas automaticamente. Um indicador **Salvo** é exibido brevemente no canto superior direito da exibição de tabela para mostrar que as alterações foram salvas.

1. (Opcional) Para copiar e colar informações de um campo para outro, siga um destes procedimentos:

   * Copie um ou vários valores existentes de um campo e cole-os em um campo do mesmo tipo em outro registro
   * Clique no cabeçalho de uma coluna para selecioná-la e copiá-la, em seguida, clique no cabeçalho da coluna de outra coluna e cole o conteúdo da coluna copiada. As colunas devem conter tipos de campo semelhantes.
   * Com a tecla Shift pressionada, clique para selecionar várias linhas em uma tabela, copie as informações nas linhas selecionadas e, em seguida, clique em uma linha diferente e cole as informações selecionadas na nova linha e nas linhas seguintes depois disso. Isso não é possível no ambiente de Pré-visualização.
   * Copie as informações de uma célula, selecione várias células e cole as mesmas informações em várias células. Você pode selecionar várias células e colar as mesmas informações em várias células de linhas e colunas adjacentes.
   * Selecione o canto inferior direito de uma célula existente que contenha as informações que você deseja copiar e, em seguida, arraste e solte-a nas células adjacentes onde deseja colar as mesmas informações. Todas as células devem conter o mesmo tipo de informação.

     ![Canto inferior direito arrastável para copiar e colar na exibição de tabela](assets/dragable-lower-right-corner-for-copy-paste-in-table-view.png)

   * Copie uma ou várias células de uma origem externa (por exemplo, um arquivo do Excel) e cole-as em um dos seguintes tipos de campos:

     * Campos de pessoas. Somente campos com um valor são permitidos.
     * Campos de texto.
     * Selecionar campos.
     * Campos de número, porcentagem e moeda.

   Não é possível copiar informações de uma fonte externa e colá-las em outros tipos de campo, incluindo campos do Workfront ou de conexões de outros aplicativos.

   <!--
    * Workfront Planning connection fields.  
        This is not possible in the Preview environment.
    -->


   >[!NOTE]
   >
   >Considere o seguinte:
   >
   >* Use os seguintes atalhos de teclado para copiar e colar informações:
   >   * Copiar: CTRL + C (⌘ + C para Mac)
   >   * Colar: CTRL + V (⌘ + V para Mac)
   >
   >* Não é possível copiar e colar valores de campo na página de detalhes do registro. Essa funcionalidade é compatível somente na exibição de tabela de um tipo de registro.
   >* Não é possível copiar e colar valores de campo para os seguintes tipos de campo:
   >
   >    * Campos de pesquisa criados ao conectar tipos de registro. Você pode copiar e colar campos de registro vinculados. Para obter mais informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).
   >    * Campos dos seguintes tipos: Criado por, Data de criação, Última modificação por, Data da última modificação
   >* Ao copiar e colar campos de conexão ou selecionar valores de campo, os valores copiados devem existir primeiro no Workfront Planning.

1. (Opcional) Use os seguintes atalhos de teclado para desfazer ou refazer a edição ou a cópia e a colagem das informações do registro:

   * CTRL + Z (⌘ + Z para Mac) para desfazer uma alteração
   * CTRL + Shift + Z (⌘ + Shift + Z para Mac) para refazer uma alteração

   >[!TIP]
   >
   >Você pode usar os atalhos do teclado várias vezes seguidas para desfazer várias alterações.

1. (Opcional) Clique no menu **Mais** ![Mais menu](assets/more-menu.png) à direita do nome do registro e escolha uma das seguintes opções:

   * **Exibir** ou **Abrir em nova guia**: isso abre a página de registro.
   * **Copiar link**: para copiar um link para a página do registro.
   * **Editar miniatura**: para adicionar uma miniatura a um registro.
     Para obter informações, consulte [Adicionar uma miniatura a um registro](/help/quicksilver/planning/records/add-thumbnails-to-records.md).
   * **Duplicado**: cria uma duplicata idêntica do registro.
   * **Inserir registro acima/ Inserir registro abaixo**: adiciona uma nova linha para que você possa adicionar um novo registro. Isso não é possível no ambiente de Pré-visualização.
   * **Excluir**: para excluir o registro. Os registros excluídos são salvos na caixa Excluídos recentemente por até 30 dias.


### Editar um registro na exibição de linha do tempo de um tipo de registro

<!--add another step about drag and drop here when that is available-->

1. Abra a página de tipo de registro em uma exibição de linha do tempo. Para obter informações, consulte [Gerenciar a exibição da linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md).

1. Passe o mouse sobre as extremidades da barra de um registro, clique, arraste e solte sua margem em outra data. Isso atualiza automaticamente a data inicial ou final do registro.

   ![Barra de extremidade esquerda na exibição de linha do tempo a ser redimensionada](assets/left-end-bar-handle-to-resize-timeline-view.png)

1. Clique e segure uma barra de registro, em seguida, arraste e solte-a em outra posição para atualizar sua linha do tempo e datas. As datas de início e término do registro são atualizadas automaticamente.

   >[!IMPORTANT]
   >
   >Não é possível arrastar e soltar as extremidades de uma barra de registro, nem arrastar e soltar o registro em outra data quando as datas Inicial e Final escolhidas para o registro são somente leitura. Por exemplo, não é possível redimensionar ou reposicionar o registro em uma exibição de linha do tempo ao usar campos de pesquisa ou fórmula para as datas Inicial e Final de um registro. <!--this also repeats in Considerations and in editing in the calendar view; also update there, if this changes-->

1. Clique na barra de um registro para abrir sua área de detalhes e editar todos os campos.

   Para obter informações, consulte a seção [Editar um registro da visualização do registro em uma exibição](#edit-a-record-from-the-records-preview-in-a-view) neste artigo.

### Editar um registro na exibição de calendário de um tipo de registro

1. Abra a página de tipo de registro em uma exibição de calendário. Para obter informações, consulte [Gerenciar a exibição de calendário](/help/quicksilver/planning/views/manage-the-calendar-view.md).
1. (Condicional) Passe o mouse sobre as extremidades da barra de um registro na exibição de calendário, em seguida, clique, arraste e solte suas margens em outra data. Isso atualiza automaticamente a data inicial ou final do registro.

   ![Barra de extremidade esquerda na exibição de calendário a ser redimensionada](assets/left-end-bar-handle-to-resize-calendar-monthly-view.png)

1. Clique e segure uma barra de registro, em seguida, arraste e solte-a em outra posição para atualizar sua linha do tempo e datas. As datas de início e término do registro são atualizadas automaticamente.

   >[!IMPORTANT]
   >
   >Não é possível arrastar e soltar as extremidades de uma barra de registro, nem arrastar e soltar o registro em outra data quando as datas Inicial e Final escolhidas para o registro são somente leitura. Por exemplo, não é possível redimensionar ou reposicionar o registro em uma exibição de calendário ao usar campos de pesquisa ou de fórmula para as datas Inicial e Final de um registro. <!--this also repeats in Considerations and in editing in the timeline view; also update there, if this changes-->

1. Clique na barra de um registro para abrir sua área de detalhes e editar todos os campos.

   Para obter informações, consulte a seção [Editar um registro da visualização do registro em uma exibição](#edit-a-record-from-the-records-preview-in-a-view) neste artigo.

### Editar um registro da visualização do registro em uma exibição

{{step1-to-planning}}

1. Clique no espaço de trabalho cujos registros você deseja editar

   O espaço de trabalho é aberto e os tipos de registro são exibidos como cartões.

1. Clique em um cartão de tipo de registro.

   A página de tipo de registro é aberta.

1. Em uma exibição de qualquer tipo, clique no registro

   Ou

   Na exibição de tabela, clique no ícone **Abrir detalhes** ![Ícone Abrir detalhes no campo de nome de tabela](assets/open-details-icon-in-table-name-field.png) na primeira coluna. A visualização do registro é aberta na exibição.

   ![Caixa Detalhes](assets/details-box.png)

1. (Opcional) Clique no menu **Mais** à direita do título do registro e clique em **Renomear**. Isso atualiza o campo que é exibido como o título do registro.

   O título do registro é o campo principal do registro quando exibido em uma exibição de tabela. Para obter informações, consulte [Visão geral do campo principal](/help/quicksilver/planning/fields/primary-field-overview.md).

1. Comece a editar as informações do campo na visualização do registro.

   >[!TIP]
   >
   >  Não é possível editar as informações dos seguintes campos, pois eles são somente leitura e o Workfront os atualiza automaticamente:
   >  
   >  * Campos de pesquisa de outros registros criados pela conexão de tipos de registro. Para obter mais informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Campos dos seguintes tipos: Criado por, Data de criação, Última modificação por, Data da última modificação, Campos de fórmula.

1. (Opcional) Clique no círculo de cores à esquerda do nome do registro para alterar a cor do registro.
Os registros recebem cores automaticamente ao serem criados. Clique em **Amostras** ou **Personalizado** para selecionar uma nova cor.

1. (Opcional) Clique em **Adicionar capa** para adicionar uma imagem de capa ao registro. Para obter mais informações, consulte [Adicionar uma imagem de capa a um registro](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).

1. (Opcional) Passe o mouse sobre o ícone de miniatura, em seguida, clique em **Mais** ![Mais menu](assets/more-menu.png) > **Editar miniatura** para adicionar uma imagem em miniatura. Para obter informações, consulte [Adicionar uma miniatura a um registro](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

   O Workfront salva suas alterações automaticamente.

1. (Opcional) Clique no **ícone de indicador em tempo real** ![ícone de indicador em tempo real](assets/real-time-indicator-icon.png) no canto superior direito da caixa de visualização do registro e habilite a configuração **Mostrar colaboradores** para realçar os campos que estão sendo editados por outros em tempo real.

   Os nomes e avatares de todos os usuários que acessam o registro ao mesmo tempo são exibidos nessa área.

   Quando a configuração estiver desabilitada, os avatares e os nomes serão listados na área de indicador em tempo real, e os campos que estão sendo editados não serão realçados.

   ![Caixa de visualização de registro expandida do indicador em tempo real](assets/real-time-indicator-expanded-record-preview-box.png)

1. (Opcional) Clique no menu **Exportar** ![ícone Exportar na página de detalhes do registro](assets/export-icon-in-record-details-page.png) para exportar os detalhes do registro. Para obter informações, consulte [Exportar os detalhes de um registro](/help/quicksilver/planning/records/export-the-record-page.md).

1. (Opcional) Clique no ícone **Abrir em nova guia** ![Abrir detalhes em um novo ícone de guia](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it--> no canto superior direito da visualização do registro para abrir a página do registro em uma nova guia. Continue editando o registro conforme descrito na seção [Editar um registro da página do registro](#edit-a-record-from-the-records-page) deste artigo.

### Editar um registro da página do registro

{{step1-to-planning}}

1. Clique no espaço de trabalho cujos registros você deseja editar

   O espaço de trabalho é aberto e os tipos de registro são exibidos como cartões.

1. Clique em um cartão de tipo de registro.

   A página de tipo de registro é aberta.

1. Siga um destes procedimentos:

   * Em qualquer exibição, acesse a visualização do registro, conforme descrito na seção [Editar um registro da visualização do registro em uma exibição](#edit-a-record-from-the-records-preview-in-a-view) deste artigo, em seguida, clique no ícone **Abrir em nova guia** ![Abrir detalhes em um novo ícone de guia](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it--> no canto superior direito da visualização do registro para abrir a página do registro em uma nova guia.

   * Na exibição **Tabela**, passe o mouse sobre o nome de um registro e clique no menu **Mais** ![Mais menu](assets/more-menu.png) e, em seguida, clique em **Exibir**

     ![Menu contextual da linha de registro](assets/contextual-menu-for-record-row.png)

     A página de registro é aberta.

     ![Página de detalhes](assets/details-page.png)

1. (Opcional) Clique no menu **Mais** à direita do título do registro e clique em **Renomear**. Isso atualiza o campo que é exibido como o título do registro.

   O título do registro é o campo principal do registro quando exibido em uma exibição de tabela. Para obter informações, consulte [Gerenciar a exibição de tabela](/help/quicksilver/planning/views/manage-the-table-view.md).

1. Clique em qualquer campo editável na página de registro para editá-lo.

   >[!TIP]
   >
   >  Não é possível editar as informações dos seguintes campos, pois eles são somente leitura e o Workfront os atualiza automaticamente:
   >  
   >  * Campos vinculados criados pela conexão de tipos de registro. Para obter mais informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Campos dos seguintes tipos: Criado por, Data de criação, Última modificação por, Data da última modificação, Campos de fórmula.

1. (Opcional) Clique no ícone de informações à direita de qualquer campo que o exiba para exibir a descrição de um campo.
1. (Opcional) Clique no círculo de cores à esquerda do nome do registro para alterar a cor do registro.
Os registros recebem cores automaticamente ao serem criados. Clique em **Amostras** ou **Personalizado** para selecionar uma nova cor.

   ![Caixa do seletor de cores para caixa de detalhes do registro](assets/color-picker-box-for-record-color-in-details-page.png)

1. (Opcional) Clique em **Adicionar capa** para adicionar uma imagem de capa ao registro

   Ou

   Passe o mouse sobre a imagem de capa existente, em seguida, clique no menu **Mais** ![Mais menu](assets/more-menu.png) > **Carregar** para adicionar uma nova imagem de capa para o registro.

   Para obter mais informações, consulte [Adicionar uma imagem de capa a um registro](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).

1. (Opcional) Passe o mouse sobre uma miniatura existente ou sobre o **ícone de miniatura** ![Ícone de miniatura do registro na página de detalhes](assets/record-thumbnail-icon-on-details-page.png) e clique no **Mais** menu ![Mais](assets/more-menu.png) > **Editar miniatura** para adicionar uma miniatura para o registro.

   Para obter mais informações, consulte [Adicionar uma miniatura a um registro](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

   O Workfront salva suas alterações automaticamente.

1. (Opcional) Clique no **ícone do indicador em tempo real** ![ícone do indicador em tempo real](assets/real-time-indicator-icon.png) no canto superior direito da página do registro e habilite a configuração **Mostrar colaboradores** para realçar os campos que estão sendo editados por outros em tempo real.

   Os nomes e avatares de todos os usuários que acessam o registro ao mesmo tempo são exibidos nessa área.

   Quando a configuração estiver desabilitada, os avatares e os nomes serão listados na área de indicador em tempo real, e os campos que estão sendo editados não serão realçados.

   ![Caixa de visualização de registro expandida do indicador em tempo real](assets/real-time-indicator-expanded-record-preview-box.png)

1. (Opcional) Clique no menu **Exportar** ![ícone Exportar na página de detalhes do registro](assets/export-icon-in-record-details-page.png) para exportar os detalhes do registro. Para obter informações, consulte [Exportar os detalhes de um registro](/help/quicksilver/planning/records/export-the-record-page.md).


## Editar um registro de um objeto do Workfront na seção Planejamento

Depois de conectar registros a objetos do Workfront, você pode editar os registros do Workfront Planning no Workfront na seção Planejamento do objeto.

Para obter mais informações, consulte [Gerenciar conexões de registro de objetos do Workfront](/help/quicksilver/planning/records/manage-records-in-planning-section.md).

## Editar configurações de campo de seleção única ou múltipla ao atualizar seus valores

<!--some of this information is also available in Edit fields article - update both when necessary-->

Ao atualizar informações em um campo de seleção única ou múltipla, é possível adicionar novas opções ao campo, sem precisar editar o campo.

>[!IMPORTANT]
>
>A funcionalidade descrita nesta seção está disponível somente na exibição de tabela. Não está disponível em nenhuma outra área em que campos de seleção única ou múltipla são exibidos.

**EXEMPLO**

Você pode ter um campo de seleção única chamado Status que tem as opções Novo e Fechado e deseja adicionar uma opção para um status Em andamento. Você pode adicionar a escolha executando um dos procedimentos a seguir:

* Edição do campo. Para obter informações, consulte [Editar campos](/help/quicksilver/planning/fields/edit-fields.md)
* Adicionar uma nova opção ao editar o registro na exibição de tabela, conforme descrito abaixo.

Para adicionar uma nova opção a um campo de seleção existente ao editar um registro:

1. Ir para uma página do tipo registro e abrir a exibição de tabela.
1. Adicione o campo de seleção única ou múltipla ao qual você deseja adicionar uma opção na exibição de tabela como uma nova coluna. Para obter informações, consulte [Criar campos](/help/quicksilver/planning/fields/create-fields.md).
1. Comece a editar o campo em linha clicando duas vezes na célula do campo.
1. Digite o nome da opção que deseja adicionar e clique em **Adicionar opção**.

   ![Adicionar opção em campo de seleção única na exibição de tabela](assets/add-choice-in-table-view-for-single-select-field.png)

   A nova opção é adicionada imediatamente ao campo de seleção única.

   Um novo valor de opção também é adicionado a cada opção. Você pode usar os valores de opção em chamadas de API ou outras integrações. Para obter informações, consulte [Criar campos](/help/quicksilver/planning/fields/create-fields.md).


