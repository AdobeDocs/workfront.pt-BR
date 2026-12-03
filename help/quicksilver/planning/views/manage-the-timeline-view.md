---
title: Gerenciar a exibição de linha do tempo
description: Acesse e edite registros em uma exibição de linha do tempo na página tipo de registro do Adobe Workfront Planning. Este artigo descreve como criar uma visualização de linha do tempo e editar ou excluir uma existente. Personalize a linha do tempo com filtros, agrupamentos e configurações. Use o recurso Detalhamento para exibir registros conectados.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: f348af7f-5bb9-4d88-9bcb-3bef7e8892dd
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/LLfVzbK4pCfwB24Hbf9hx0m-xKMVwuDGBP1l-Kxy6Oo'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 57c4c4bfe458a186975bed0ef048e4001ee54f83
workflow-type: tm+mt
source-wordcount: '5209'
ht-degree: 2%
---
# Gerenciar a exibição de linha do tempo

<!--remove Production and Preview references at release-->

<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Você pode exibir registros em uma exibição de linha do tempo, ao acessar a página tipo de registro no Adobe Workfront Planning.

Para obter informações sobre exibições de registros, consulte [Gerenciar exibições de registros](/help/quicksilver/planning/views/manage-record-views.md).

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
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Licença do Adobe Workfront</p></td> 
   <td><p>Fluxo de trabalho leve ou superior</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>licença do Adobe Planning</p></td> 
   <td><p> Planning Standard para criar e excluir visualizações</p>
   <p>Colaborador do Planning ou superior para atualizar elementos de exibição</p>
   <p><b>NOTA</b><p>
   <p>Nem todos os clientes têm licenças do Planning Contributor</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configuração do nível de acesso</p></td> 
   <td> <p>Você deve adicionar um Workflow e um tipo de licença do Planning ao nível de acesso quando tiver um Workflow e um pacote do Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Permissões de objeto</p></td> 
   <td>   <p>Gerenciar permissões para uma exibição</p>  
   <p>Exibir permissões de um modo de exibição para alterar temporariamente as configurações de modo de exibição ou duplicá-lo</p> </td> 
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
    <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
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
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## Gerenciar uma exibição de linha do tempo {#manage-a-timeline-view}

Ao criar uma exibição de linha do tempo, todos os registros do tipo de registro selecionado são exibidos em uma linha do tempo cronológica.

Considere o seguinte:

* Você pode criar um modo de exibição de Linha do tempo somente quando tem pelo menos dois campos de data associados a um tipo de registro. Quando você tem um ou nenhum campo de data associado a um tipo de registro, a opção de exibição Linha do tempo fica esmaecida.

  Você pode selecionar entre os seguintes campos de data ao criar uma exibição de linha do tempo:

  * Registrar datas
  * Registrar campos gerados pelo sistema: Data de criação, Data da última modificação
  * Pesquisar datas de tipos de registro ou objeto conectados (somente quando você adicionou um agregador para eles quando conectou o registro ou tipos de objeto)
* Dependendo das datas associadas aos registros, alguns registros podem não ser exibidos na exibição de linha do tempo nos seguintes cenários:

  * Quando as datas de início e término não têm valores
  * Quando as datas de Início ou Término não têm valor
  * Quando a data inicial for posterior à data final

Para gerenciar uma exibição de linha do tempo:

1. Vá para a página do tipo de registro para a qual deseja exibir a linha do tempo.
1. Crie uma exibição de linha do tempo, conforme descrito no artigo [Gerenciar exibições de registros](/help/quicksilver/planning/views/manage-record-views.md).

   ![Exemplo de exibição da linha do tempo](assets/timeline-view-example.png)

   Os registros associados ao tipo de registro selecionado são exibidos como barras em uma linha do tempo e são classificados automaticamente em ordem cronológica de sua Data inicial, por padrão.

   <span class="preview">Os primeiros 1000 registros são exibidos por padrão. Registros adicionais continuam a ser exibidos à medida que você rola a página, em lotes de 1000.</span>

   <span class="preview">O número total de registros é exibido à esquerda da caixa de pesquisa rápida, no canto superior direito da tabela.</span>

   <!-- must check here to see if the timeline is not getting the same button at the bottom of the page that says "Load more" like the calendar view-->

   >[!TIP]
   >
   >    A classificação automática dos registros na linha do tempo não está visível na exibição Compacta.

1. (Condicional) Se o administrador tiver ativado trimestres personalizados e o Workfront detectar problemas na forma como os trimestres personalizados são configurados, você poderá receber um aviso ao abrir a exibição de linha do tempo.

   Existem os seguintes cenários:

   * Se forem detectadas lacunas ou sobreposições entre as datas dos trimestres, você poderá receber uma notificação de que trimestres personalizados agora podem ser configurados e talvez seja necessário editá-los.

     ![Notificação de trimestres personalizados ausente ou intervalos entre trimestres](assets/custom-quarter-notification-missing-or-gaps.png)

     >[!TIP]
     >
     >Essa mensagem deve ser exibida imediatamente depois que sua organização comprar o Planning e os trimestres personalizados já estavam habilitados antes da compra. Sobreposições e intervalos entre os trimestres não são permitidos após habilitar o Workfront Planning para sua organização.

   * Se os trimestres tiverem sido parcialmente configurados, com alguns meses ausentes no mesmo ano, você poderá receber uma notificação ao rolar a tela para exibir os trimestres ausentes de que o restante do ano precisa ser configurado com os trimestres ausentes.

   ![Mensagem original de trimestres personalizados ausente na exibição de linha do tempo](assets/missing-custom-quarters-original-message-on-timeline-view.png)

   As mensagens de aviso sobre os trimestres personalizados são exibidas uma vez para cada usuário.

   >[!NOTE]
   >
   >Sem um trimestre personalizado salvo corretamente, a exibição da linha do tempo exibe os trimestres clássicos.
   >Depois de configurar trimestres personalizados na área Configuração, a exibição de linha do tempo exibe os trimestres personalizados em vez dos trimestres clássicos.
   >Para obter informações, consulte [Habilitar trimestres e semanas personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

1. (Condicional) Se você for um administrador do Workfront, clique em **Ir para a Instalação** para configurar seus trimestres. Caso contrário, clique em **OK** e peça ao administrador do Workfront para configurar os trimestres personalizados.

   >[!TIP]
   >
   >O botão Ir para a configuração é exibido somente para o administrador do Workfront.

1. (Opcional e condicional) Quando o nome do registro estiver truncado, passe o mouse sobre uma barra de registro para exibir o nome completo do registro e informações adicionais. Para obter informações sobre como configurar o truncamento da barra de registros na linha do tempo, consulte a seção [Editar as configurações de exibição da linha do tempo](#edit-the-timeline-view-settings) neste artigo.

1. Siga um destes procedimentos para navegar pela linha do tempo:

   * Clique nos ícones da esquerda e da direita no canto superior esquerdo ou use a rolagem horizontal para mover-se para frente e para trás na linha do tempo. Atualizar a página preserva o intervalo de tempo selecionado.
   * Clique em **Hoje** no canto superior direito para centralizar a linha do tempo para a data de hoje.
   * Select uma das seguintes opções no menu suspenso intervalo de tempo para atualizar os incrementos de tempo e atualizar a visualização:

     * **Ano**: exibe trimestres e meses com indicação de ano.
     * **Trimestre**: exibe meses e semanas com indicação de trimestre.
     * **Mês**: exibe semanas e dias.

     A exibição da linha do tempo exibe semanas personalizadas de acordo com trimestres clássicos, por padrão. Se o administrador do Workfront ativar Trimestres personalizados e Semanas personalizadas na área Configuração, a exibição da linha do tempo exibirá os trimestres e semanas personalizados nos modos Trimestre e Mês.

     Para obter informações, consulte [Habilitar trimestres e semanas personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).



1. (Opcional) Clique em **Alternar para o modo de exibição Compacto** para exibir os registros cujas datas não se cruzam na mesma linha. <!--check to see if they updated the name of the setting here-->
1. (Condicional) Se você alterou seu modo para **Compacto**, clique no modo de exibição **Alternar para Padrão** para exibir registros em linhas separadas. A opção **Padrão** é a padrão.  <!--check to see if they updated the name of the setting here-->

1. Faça o seguinte para localizar rapidamente registros que correspondam a uma palavra-chave:

   1. Clique no ícone **Pesquisar** ![Ícone Pesquisar](assets/search-icon.png) e comece a digitar uma palavra-chave associada a qualquer campo de um registro exibido na tela.

      O número de correspondências corretas é exibido ao lado do item de pesquisa e o registro com a correspondência correta é realçado.

      <span class="preview">O número total de registros exibidos à esquerda da caixa de pesquisa é substituído pelo número de registros encontrados na pesquisa. </span>

      ![Caixa de pesquisa e exibição da linha do tempo dos resultados](assets/search-box-and-results-timeline-view.png)

      Você pode usar qualquer palavra ou caractere especial visível na tela.

      Não é possível usar palavras-chave associadas a campos que não são exibidos na exibição de linha do tempo.

      >[!TIP]
      >
      ><span class="preview">A Pesquisa rápida funciona para todos os registros, e não apenas para aqueles que são exibidos atualmente na página. 1000 registros são exibidos por padrão. Clique em **Carregar mais** para exibir mais registros encontrados na pesquisa rápida. </span>

   1. Pressione Enter no teclado para ir para o próximo campo encontrado.
   1. (Opcional) Se houver mais de uma correspondência, clique nas setas para cima e para baixo à direita da palavra-chave de pesquisa para localizar todas as correspondências na tabela.
   1. Clique no ícone **x** na caixa de pesquisa para limpar a palavra-chave de pesquisa.

1. (Opcional) Clique no ícone **Tela cheia** ![Abrir ícone de tela cheia](assets/open-full-screen-icon.png) para abrir o modo de exibição em tela cheia, em seguida no ícone **Sair da tela cheia** ![Sair do ícone de tela cheia](assets/exit-full-screen-icon.png) ou em Escape no teclado para sair da tela cheia.

1. (Opcional) Clique em **Detalhamento** para exibir os registros conectados na linha do tempo.

   Para obter informações, consulte a seção [Usar o recurso de Detalhamento para exibir registros conectados na exibição de linha do tempo](#break-down-connected-records-in-the-timeline-view) neste artigo.
1. Para criar registros na exibição de linha do tempo ou editar suas datas, siga um destes procedimentos:

   * Clique duas vezes em qualquer lugar na linha do tempo para criar um registro.

     Para obter informações, consulte [Criar registros](/help/quicksilver/planning/records/create-records.md).

   >[!TIP]
   >
   >Não é possível clicar duas vezes para criar registros na linha do tempo dentro de um agrupamento.

   * Clique na margem esquerda ou direita de uma barra de registros e, em seguida, arraste e solte-a em uma nova posição. O redimensionamento das barras de registros atualiza as datas de início ou término imediatamente.

   * Arraste e solte registros para atualizar sua posição e datas na linha do tempo. Mover as barras dos registros atualiza as datas de início e término imediatamente.

     Para obter informações, consulte [Editar registros](/help/quicksilver/planning/records/edit-records.md).

   >[!TIP]
   >
   >Não é possível redimensionar, arrastar e soltar registros na linha do tempo para tipos de objetos do Workfront e do Adobe Experience Manager exibidos em detalhamentos.

1. Atualize os seguintes elementos de exibição conforme descrito nas subseções abaixo:
   * [Filtros](#add-filters)
   * [Agrupamento](#add-grouping)
   * [Configurações](#edit-the-timeline-view-settings)
     <!--* [Sort](#add-sort) not yet in timeline; also check the anchor and make sure it's correct-->

### Adicionar filtros

Você pode reduzir a quantidade de informações exibidas na tela usando filtros.

Considere o seguinte ao trabalhar com filtros na exibição de linha do tempo:

<!-- this list is almost identical to the one for the table view - update both-->

* Os filtros criados para uma exibição de linha do tempo funcionam independentemente dos filtros em qualquer outra exibição aplicada ao mesmo tipo de registro.

* Os filtros são exclusivos para a exibição selecionada. Duas exibições de linha do tempo do mesmo tipo de registro podem ter filtros diferentes aplicados a elas.

* Dois usuários que visualizam a mesma linha do tempo veem o mesmo filtro aplicado no momento.

* Não é possível nomear os filtros criados para uma exibição de linha do tempo.

* A remoção de filtros os remove de qualquer pessoa que acesse o mesmo tipo de registro que você e que exiba a mesma visualização que você.

* Você pode filtrar por campos de registro conectados ou campos de pesquisa.
* Você pode filtrar por campos de pesquisa que exibem vários valores.
* <span class>Você pode filtrar por tipos de registros no modo de exibição de linha do tempo ou por qualquer tipo de registro conectado que faça parte da estrutura de detalhamento no modo de exibição. </span>

Para adicionar um filtro a uma exibição de linha do tempo:

1. Crie uma exibição de linha do tempo para uma página de tipo de registro, conforme descrito no artigo [Gerenciar exibições de registro](/help/quicksilver/planning/views/manage-record-views.md).
1. Select uma exibição de linha do tempo e clique em **Filtros** no canto superior esquerdo da tabela.
1. <span class>(Condicional)Se você adicionou uma estrutura de detalhamento à exibição de linha do tempo, expanda o tipo de registro na primeira lista suspensa da caixa de filtro. Esse é o tipo de registro cuja exibição da linha do tempo você está exibindo. </span>
1. Clique em **Adicionar condição** e adicione as seguintes informações:

   * **Select um campo** para procurar um campo e selecioná-lo na lista.

   * **Select uma opção** (ou um modificador de filtro) para definir que tipo de condição o campo deve atender.

     A tabela abaixo exibe os modificadores disponíveis para cada tipo de campo.

     <table>
        <thead>
        <tr>
            <th><b>Tipo de campo</b></th>
            <th><b>Modificadores</b></th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>Linha única, Parágrafo, Fórmula </td>
            <td><p>Contém</p>
            <p>Não contém</p>
            <p>É</p>
            <p>Não é</p>
            <p>Está vazio</p>
            <p>Não está vazio</p></td>
        </tr>
        <tr><td>Seleção única</td>
            <td><p>É</p>
            <p>Não é</p>
            <p>É algum dos</p>
            <p>Não é nenhum dos</p>
            <p>Está vazio</p>
            <p>Não está vazio</p></td>
        </tr>
        <tr>
            <td>Multisseleção, Pessoas</td>
            <td><p>É algum dos</p>
            <p>Possui todos os</p>
            <p>É exatamente</p>
            <p><p>Não é nenhum dos</p>
            <p>Está vazio</p>
            <p>Não está vazio</p></td>
        </tr>
        <tr>
            <td>Número, Porcentagem, Moeda</td>
            <td><p>=</p>
            <p>≠</p>
            <p> &lt; </p>
            <p>&gt;</p>
            <p>≤</p>
            <p>≥</p>
            <p>Está vazio</p>
            <p>Não está vazio</p></td>
        </tr>
        <tr>
            <td>Data</td>
            <td><p>É</p>
            <p>Não é</p>
            <p>Está depois</p>
            <p>Está antes</p>
            <p>Está entre</p><p>Não está entre</p>
            <p>Está vazio</p><p>Não está vazio</p></td>
        </tr>

     <tr>
            <td>Caixa de seleção</td>
            <td><p>É</p>
        </tr>
        </tbody>
        </table>

   * Selecione um valor para o campo selecionado.

   ![Exibição da tabela da interface do usuário do filtro](assets/filter-ui-table-view.png)

   Não há limite para quantas condições de filtragem você pode adicionar.

1. (Opcional) Clique em **Adicionar condição** para adicionar outra opção de filtragem e repita as etapas acima. O número de filtros aplicados é exibido à esquerda do ícone **Filtros**.
1. Clique nos seguintes operadores à esquerda para indicar como as condições de filtro são unidas e devem ser aplicadas:

   * **AND**: todas as condições especificadas devem ser atendidas.
   * **OU**: qualquer uma das condições especificadas deve ser atendida.
     Esta é a opção padrão.

1. (Opcional) Adicione outros agrupamentos de filtros e junte-os com os operadores **AND** ou **OR**.

   A lista de registros é filtrada automaticamente com base nos critérios de filtro.  <!--at this time, you can't name and save the filter - but will this change?!-->
   <!-- asked on the task for the simple filters whether there is a limitation for how many statements a filter can have?!-->

1. (Opcional) Clique no ícone **x** para remover uma condição de filtro.
1. (Opcional e condicional) Se você adicionou uma estrutura de detalhamento à exibição de linha do tempo, expanda o tipo de registro na lista suspensa a seguir e repita as mesmas etapas descritas acima para adicionar um filtro para um tipo de registro incluído no detalhamento.

   Repita para cada tipo de registro no detalhamento.

   ![Filtro de várias camadas com detalhamento para exibição de linha do tempo](assets/multi-tiered-filters-with-breakdown-for-timeline-view.png)

   Você pode filtrar por tipos de registro de detalhamento somente na exibição de linha do tempo.
1. (Opcional) Clique em **Filtros** ou em qualquer outro lugar da página para fechar a caixa de filtros. <!--right now you cannot "clear all" for filters, but this might come later-->


### Adicionar agrupamento

<!-- groupings are almost identical between this view and table  but they display a little differently, so I kept the steps for both; update in both places if they make changes to groupings-->

Você pode agrupar registros por informações semelhantes ao aplicar um agrupamento a uma exibição.

Considere o seguinte ao trabalhar com agrupamentos na exibição de linha do tempo:

* Você pode aplicar agrupamentos nas visualizações de tabela e linha do tempo. Os agrupamentos da exibição de tabela são independentes daqueles na exibição de linha do tempo do mesmo tipo de registro.
* Você pode aplicar três níveis de agrupamento em uma visualização. Os registros são agrupados na ordem de agrupamentos selecionada.
&lt;!—!—* É possível aplicar até quatro níveis de agrupamento ao usar a API. —verificando este por enquanto—>
* Os agrupamentos são exclusivos para a exibição selecionada. Duas exibições de tabela do mesmo tipo de registro podem ter agrupamentos diferentes aplicados a elas. Dois usuários observando a mesma visualização de tabela veem o mesmo agrupamento aplicado no momento.
* Não é possível nomear os agrupamentos criados para uma exibição de tabela.
* A remoção de agrupamentos os remove de qualquer pessoa que acesse o mesmo tipo de registro que você e que exiba a mesma visualização que você.
* É possível editar registros listados em um agrupamento.
* Você pode agrupar por campos de registro conectados ou campos de pesquisa.
* Quando você agrupa por campos de pesquisa com vários valores (que não foram resumidos por um agregador), os registros são agrupados por cada combinação exclusiva de valores de campo.
* Você pode fazer referência a um campo que esteja a até 4 níveis de distância do tipo de registro atual. Por exemplo, se você estiver criando um agrupamento para um tipo de registro de Atividade e a Atividade estiver conectada ao tipo de registro de Produto que está conectado ao tipo de registro de Campanha que está conectado a um Projeto do Workfront, você poderá fazer referência ao Status do projeto no agrupamento que está criando para o tipo de registro de Atividade.
* Os agrupamentos são listados na ordem alfabética de seus valores.
<!--checking into this: * You can apply up to 4 levels of grouping when using the API. -->
<!-- checking also into this: * You cannot group by a Paragraph-type field.-->

Para adicionar um agrupamento na exibição de linha do tempo:

1. Crie uma exibição de linha do tempo para um tipo de registro, conforme descrito no artigo [Gerenciar exibições de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. Clique em **Agrupamento** no canto superior direito do modo de exibição de linha do tempo.

   ![Modo de exibição de linha do tempo da interface de agrupamento com campos vinculados](assets/grouping-ui-timeline-view-with-linked-fields.png)

1. Clique em um dos campos sugeridos ou clique em **Escolher um campo diferente**, procure um campo diferente e clique nele quando ele for exibido na lista.

   O agrupamento é aplicado automaticamente à linha do tempo e os registros são exibidos dentro da caixa de agrupamento.
1. (Opcional) Clique em **Adicionar condição** para adicionar até três campos para agrupar.
1. (Opcional e condicional) Dependendo do tipo de campo selecionado para o agrupamento, selecione uma das seguintes opções de classificação para classificar os agrupamentos em ordem crescente ou decrescente:

   * **A -> Z** ou **Z -> A** para campos do Select, campos de texto, campos de parágrafo, registros ou objetos conectados, campos de pessoas
   * **0 -> 9** ou **9 -> 0** para os campos Número, Moeda ou Porcentagem.
   * **mais antigo -> mais recente** ou **mais recente -> mais antigo** para campos de Data

   Os agrupamentos na exibição de linha do tempo são classificados de acordo. Os registros dentro dos agrupamentos são classificados na ordem de sua **Data inicial**, que é a classificação padrão.

1. (Opcional) Repita as etapas acima para adicionar até três agrupamentos.

   O número de campos selecionados para o agrupamento é exibido ao lado do ícone Grouping.

   ![Agrupamento aplicado na exibição da linha do tempo](assets/grouping-applied-in-timeline-view.png)

1. Na caixa **Agrupar registros por**, arraste e solte os agrupamentos na ordem correta.

1. Na área **Layout** da caixa **Agrupar registros por**, selecione uma das seguintes opções:

   * **Empilhado**: os agrupamentos são exibidos sem uma coluna congelada à esquerda e se ajustam à largura das linhas do tempo de seus itens.

     ![Agrupamento empilhado na exibição de linha do tempo](assets/stacked-grouping-in-timeline-view.png)
   * **Raia**: os agrupamentos são exibidos com um painel esquerdo congelado que lista os itens agrupados e os agrupamentos se ajustam à largura da exibição da linha do tempo.

     ![Agrupamento Swimlane na exibição de linha do tempo](assets/swimlane-grouping-in-timeline-view.png)

   Os agrupamentos são aplicados imediatamente.

   <!--
    <div class="preview">
    *** Not sure which one will be released: 
    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Continue to scroll to upload all records. 

    OR

    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Click **Load more** to load all records. 
    </div>
    -->
1. (Opcional) Clique no ícone **Agrupamento** ![Ícone Agrupamento](assets/grouping-icon.png) na barra de ferramentas para abrir a caixa **Agrupar registros por** e clique em **Expandir tudo** para expandir todos os agrupamentos, ou **Recolher tudo** para recolher todos os agrupamentos e recolher manualmente apenas os agrupamentos necessários.
1. (Opcional e condicional) Na exibição da raia, arraste e solte o separador do painel esquerdo para ajustar sua largura. A largura do painel de cada usuário é salva entre as sessões, com uma largura padrão para usuários pela primeira vez.
1. (Opcional) Para nomes de agrupamento longos, passe o mouse sobre a linha de um agrupamento para ver o nome completo do agrupamento em uma dica de ferramenta.

1. (Opcional) Dentro da caixa **Agrupar registros por**, clique no ícone **x** à direita de um campo selecionado para o agrupamento para remover o agrupamento

   Ou

   Clique em **Limpar tudo** para remover todos os campos.

1. Clique fora da caixa **Agrupar registros por** para fechá-la.
1. (Opcional) Arraste e solte itens na exibição de linha do tempo para ajustar as datas.

   >[!TIP]
   >
   >Quando você arrasta e solta registros de um agrupamento para outro, os campos selecionados no agrupamento atualizam automaticamente os valores nos registros movidos.
1. (Opcional) Clique em **Configurações** e depois em **Cor** para agrupar o código de cores. Para obter mais informações, consulte a seção [Editar as configurações de exibição da linha do tempo](#edit-the-timeline-view-settings) neste artigo.

1. <span class="preview">(Opcional) Na organização **Raia** ou **Empilhada**, selecione um agrupamento na exibição de linha do tempo e solte-o em outra posição.</span>

   <span class="preview">Isso altera a ordem de agrupamento e altera a classificação do agrupamento para **Personalizado**. Para obter mais informações, consulte a seção [Adicionar classificação](#add-sort) neste artigo.</span>

### Adicionar classificação

Você pode classificar registros e agrupamentos na exibição de linha do tempo.

Considere o seguinte ao trabalhar com a classificação de registros na exibição de linha do tempo:

* É possível aplicar a classificação nas exibições de tabela e linha do tempo. A classificação da exibição de tabela é independente daquela na exibição de linha do tempo do mesmo tipo de registro.
* Você pode aplicar 10 condições de classificação para registros e quantas condições de classificação tiver agrupamentos na exibição de linha do tempo (você pode ter até 3 condições de agrupamento na exibição de linha do tempo).

* As classificações são exclusivas da exibição selecionada. Duas exibições de linha do tempo do mesmo tipo de registro podem ter classificações diferentes aplicadas a elas. Dois usuários que visualizam a mesma linha do tempo veem a mesma classificação aplicada no momento.
* Não é possível nomear a classificação criada para uma exibição de linha do tempo.
* Remover a classificação a remove de qualquer pessoa que acesse o mesmo tipo de registro que você e que exiba a mesma visualização que você.

* Você pode classificar por campos de registro conectados ou campos de pesquisa.

Para adicionar uma classificação na exibição de linha do tempo:

1. Crie uma exibição de linha do tempo para um tipo de registro, conforme descrito no artigo [Gerenciar exibições de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. Clique em **Classificar** na barra de ferramentas do modo de exibição.

   A caixa de classificação é aberta.

   ![Classificar na linha do tempo com classificação de agrupamento](assets/sort-in-timeline.png)
1. No menu suspenso, selecione **Classificar registros** e clique em um campo listado na lista **Iniciar com um campo sugerido** ou clique em **Escolher um campo diferente**. Em seguida, procure pelo campo e clique nele quando ele for exibido na lista.
1. Select a direção na qual você deseja que a classificação de registro seja aplicada (alfabética, inverter descendente etc.).

   Por exemplo, a classificação de um campo de texto pode ser A -> Z ou Z -> A.

   >[!TIP]
   >
   ><span class="preview">Se o modo de exibição de linha do tempo tiver agrupamentos e você tiver reorganizado manualmente a ordem dos agrupamentos, a direção da classificação será exibida como **Personalizada**. </span>

   A direção na qual uma classificação é aplicada depende do formato do campo selecionado.
1. (Opcional) Clique em **Adicionar condição** para adicionar até 10 condições.
1. (Opcional) Clique em **Limpar tudo** para remover todas as condições.
1. No menu suspenso no canto superior esquerdo da caixa de classificação, selecione **Classificar agrupamentos**.

   >[!TIP]
   >
   >Se não houver agrupamentos aplicados ao modo de exibição de linha do tempo, a opção **Classificar agrupamentos** não estará disponível.
1. (Opcional) Select a direção na qual você deseja que a classificação de agrupamento seja aplicada (alfabética, inverter descendente etc.). A direção na qual uma classificação é aplicada depende do formato do campo selecionado.
1. (Condicional) Clique em **Redefinir tudo** para redefinir a direção da classificação, se você a modificou do padrão.
1. Para reordenar a ordem de classificação dos campos, clique em **Agrupamento** na barra de ferramentas e reordene os agrupamentos. A ordem dos campos de classificação também muda.
1. (Opcional) Para remover a classificação de agrupamento, remova os agrupamentos da exibição de linha do tempo.

   A classificação é aplicada imediatamente.
1. Clique em qualquer lugar na página para fechar a caixa de classificação.

### Editar as configurações de exibição da linha do tempo {#edit-the-timeline-view-settings}

Atualize as configurações de exibição da linha do tempo para indicar quais informações e como elas são exibidas na seção de linha do tempo da exibição.

1. Crie uma exibição de linha do tempo para um tipo de registro, conforme descrito no artigo [Gerenciar exibições de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. Clique em **Configurações**.
1. Clique em **Data e hora** no painel esquerdo e selecione uma **Data de início** e uma **Data de término** para exibir na linha do tempo. Você pode escolher as datas padrão de Início e Término ou escolher qualquer campo de data disponível.

   As barras que representam os registros começam na data que você indica para a Data inicial e terminam na data correspondente à Data final.

   >[!NOTE]
   >
   >* Os registros que não têm valores para as datas de Início ou Término ou que têm uma data de Início posterior à data de Término não são exibidos na exibição de linha do tempo.
   >
   >* Se você exibir registros adicionais usando a opção Breakdown, as datas Start e End serão as do registro principal. Não é possível escolher datas de Início e Término para os registros conectados nesta área.

1. (Condicional e opcional) Se você for um administrador do Workfront, clique em **Ir para a Instalação** na caixa **Usar trimestres personalizados** para ir para a área Instalação e configurar trimestres personalizados. Depois de configurar trimestres personalizados, você pode exibi-los na exibição de linha do tempo em vez dos trimestres clássicos. Se você não for um administrador do Workfront, poderá solicitar que os trimestres personalizados sejam ativados para sua organização a partir de um administrador.

   Para obter informações, consulte [Habilitar trimestres e semanas personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

   ![Usar aviso de trimestres personalizados nas configurações de exibição da linha do tempo](assets/use-custom-quarters-warning-inside-timelive-view-settings.png)

   >[!TIP]
   >
   >O botão Ir para a configuração é exibido somente para o administrador do Workfront.

1. Clique em **Estilo de barra** no painel esquerdo para indicar quais informações você deseja exibir nas barras de registro.

   Você pode definir o estilo de barra do registro principal, bem como dos registros conectados, ao usar a opção Detalhamento na exibição Padrão.

   O campo principal (ou título) do registro, conforme definido na exibição de tabela do registro, é selecionado por padrão.
   <!--adjust this when the primary field is released??-->

1. (Opcional e condicional) Se você adicionou miniaturas a registros, selecione a opção **Miniatura** para exibir a imagem associada aos registros na barra de registros.

   >[!NOTE]
   >
   >    Você deve primeiro adicionar miniaturas na exibição de tabela antes de exibi-las na exibição de linha do tempo. Para obter mais informações, consulte [Adicionar uma miniatura a um registro](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

1. Clique em **Adicionar campo**, clique dentro da caixa **Pesquisar campos** e clique no campo que deseja adicionar.

   >[!TIP]
   >
   >   * Você deve criar os campos antes de adicioná-los às barras de registro.
   > 
   >   * Você deve ter pelo menos um campo selecionado. O **Nome** está selecionado por padrão.
   >
   >   * Você pode adicionar até 5 campos.

   Uma visualização da aparência das barras na linha do tempo é exibida à direita.

   ![Gravar configurações de linha do tempo do painel de detalhes com visualização](assets/record-details-panel-timeline-settings-with-preview.png)

1. (Opcional e condicional) Se você exibir a linha do tempo no modo Padrão, selecione a configuração **Truncar detalhes da barra**. Quando selecionada, as informações nas barras de registro são truncadas e são exibidas somente quando você passa o mouse sobre as barras. Essa configuração é desmarcada por padrão e as informações do registro são totalmente exibidas nas barras.

   ![Truncar configuração habilitada na caixa de configurações da linha do tempo realçada](assets/truncate-setting-enabled-on-timeline-settings-highlighted.png)

   >[!TIP]
   >
   >A configuração Truncar detalhes da barra não está disponível ao exibir a exibição da linha do tempo no modo Compacto.
   >

1. Clique em **Cor** no painel esquerdo para personalizar as cores dos registros e agrupamentos na linha do tempo.

   ![exibição da linha do tempo da guia Cor](assets/color-tab-timeline-view.png)

   É possível definir a cor do registro principal, bem como dos registros conectados, ao usar a opção Detalhamento na exibição Padrão.

1. (Condicional e opcional) Se você adicionou um agrupamento à exibição de linha do tempo, selecione uma das seguintes opções para definir uma cor para o agrupamento na seção **Definir cor de agrupamento**:

   * **Padrão (cinza)**: a cor dos agrupamentos está definida como cinza. Este é o padrão.
   * **Valores do campo**: a cor dos agrupamentos corresponde à cor do campo pelo qual você faz o agrupamento.

   >[!NOTE]
   >
   >* É possível corresponder a cor somente a campos com opções codificadas por cores. Por exemplo, é possível corresponder a cor aos campos Status ou aos campos com opções associadas a cores.
   >    
   >* Você pode corresponder a cor aos registros conectados, mas não aos seus campos de pesquisa.


   Se você agrupar por campos sem opções codificadas por cores, a cor de agrupamento permanecerá cinza.

   >[!TIP]
   >
   >Se você não tiver adicionado agrupamentos à exibição de linha do tempo, esta seção não será exibida.

1. Na seção **Definir cor do registro**, selecione uma das seguintes opções para definir uma cor para os registros:

   * **Tipo de registro**: a cor dos registros corresponde à cor do tipo de registro selecionado. Esta é a opção padrão.
   * **Valores de campo**: a cor dos registros corresponde à cor de um campo especificado. Continue na etapa 10. <!--ensure this stays accurate-->
   * **Registro**: a cor corresponde às cores dos registros.
   * **Agrupamento**: a cor dos registros corresponde à cor indicada para os agrupamentos. Essa opção fica esmaecida quando não há agrupamentos aplicados à exibição de linha do tempo.

1. (Condicional) Se você selecionou **Valores de campo** para as cores do registro, selecione um campo no menu suspenso **Corresponder a cor do registro a**.

   ![Menu suspenso do seletor de campos na exibição de linha do tempo](assets/field-selector-drop-down-menu-timeline-view.png)

   Somente campos com opções codificadas por cores são exibidos no menu suspenso.

   Por exemplo, campos de seleção múltipla ou seleção única podem ter opções codificadas por cores.

   Se você não tiver um campo com opções codificadas por cores para o tipo de registro selecionado, essa opção ficará esmaecida.

1. (Opcional) Se você estiver usando a opção **Detalhamento**, repita as etapas que começam com a etapa 4 para cada registro conectado exibido na linha do tempo.

1. <span class="preview">Clique em **Feriados e eventos**. Se o administrador do Workfront adicionou calendários de feriados e eventos ao sistema, selecione os calendários que você deseja ver na linha do tempo.</span>

1. <span class="preview">Escolha entre as seguintes opções:</span>

   * <span class="preview">Select **Eventos personalizados** para ver eventos</span>
   * <span class="preview">Select um calendário em **Feriados** para ver os feriados desse país</span>

   <span class="preview">Ambas as opções são selecionadas por padrão, se disponíveis.</span>

1. <span class="preview">(Condicional e opcional) Se você for um administrador do sistema, clique em uma das opções a seguir para ir para a área Configuração e configurar eventos ou calendários de feriados:</span>

   * <span class="preview">**Editar calendários de eventos**</span>
   * <span class="preview">**Editar calendários de feriados**</span>

   Para obter informações, consulte [Configurar trimestres personalizados para o Adobe Workfront Planning](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

1. Clique em **Salvar**.

   Os registros são exibidos na exibição de linha do tempo com as especificações selecionadas.

### Analisar registros conectados na exibição de linha do tempo

Você pode exibir registros conectados na visualização da linha do tempo de um registro usando o recurso Detalhamento. Detalhar os registros por suas conexões permite visualizar as linhas do tempo de outros registros conectados e entender como elas podem afetar o desempenho e os prazos de seus registros.

#### Considerações ao usar o recurso Detalhamento

Considere o seguinte ao detalhar a linha do tempo dos registros por seus tipos de registro conectados:

* Você pode exibir registros ou objetos conectados nos registros do tipo de registro selecionado na exibição de linha do tempo.
* Você pode exibir registros conectados na exibição de linha do tempo somente ao exibir os registros no modo Padrão. Não é possível usar a opção Detalhamento no modo Compacto da exibição de linha do tempo.
* Você pode exibir o seguinte na exibição de linha do tempo, usando o recurso Detalhamento:
  * Registros do Workfront Planning conectados ao tipo de registro selecionado.
  * Tipos de objeto do Workfront ou do Experience Manager conectados ao tipo de registro selecionado.
  * Registros ou objetos do Workfront Planning de outros aplicativos que estão conectados a registros conectados ao tipo de registro selecionado.

    Por exemplo, você pode conectar campanhas a portfólios. Além disso, você pode conectar outro tipo de registro, produtos, a projetos, e a campanhas. Ao criar a visualização da linha do tempo da campanha, você pode detalhar as campanhas por portfólios, produtos e projetos.

* Não é possível exibir tipos de objetos que estão conectados somente a objetos do Workfront no Workfront, mas que não estão conectados a um tipo de registro do Workfront Planning. Você só pode exibir tipos de objeto ou de registro que estejam conectados no Workfront Planning.

  Por exemplo, tarefas, estão conectadas a projetos no Workfront. Usando o recurso Detalhamento, você pode exibir projetos que estão conectados a campanhas no Planning, mas não tarefas conectadas a projetos no Workfront.

  Se você quiser exibir portfólios e projetos na exibição de linha do tempo de um tipo de registro do Workfront Planning, os portfólios e os projetos deverão estar conectados ao registro do Planning ou a um registro conectado ao registro do Planning cuja exibição de linha do tempo você está gerenciando.
* Não é possível exibir Marcas do Adobe GenStudio conectadas a tipos de registro do Planning.
Para obter informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).
* Você só pode exibir tipos de registro associados a pelo menos dois campos de data.
* Os campos de data para os tipos de registro que você deseja exibir na exibição de linha do tempo devem estar visíveis na exibição de tabela do tipo de registro selecionado, como campos de pesquisa.
* As datas de Início e Término dos tipos de registro que você deseja exibir na exibição de linha do tempo devem estar em ordem cronológica. Por exemplo, se um registro tiver uma data de início de 31 de janeiro e uma data de término de 1º de janeiro, ele não será exibido na exibição de linha do tempo. Para obter mais informações, consulte a seção [Gerenciar uma exibição de linha do tempo](#manage-a-timeline-view) neste artigo.
* Há um limite de 5 tipos de registro que você pode incluir no detalhamento de um registro.

#### Analisar registros conectados

1. Crie uma exibição de linha do tempo para um tipo de registro, conforme descrito no artigo [Gerenciar exibições de registros](/help/quicksilver/planning/views/manage-record-views.md).
1. No modo **Padrão** ou **Compacto**, clique em **Detalhamento** no canto superior direito do modo de exibição de linha do tempo.
1. Expanda a caixa **Select um tipo de registro vinculado** e selecione um tipo de registro conectado. <!--add a new screen shot - submitted a bug to remove the "the"-->

   ![Seletor de detalhamento e botão na exibição de linha do tempo](assets/breakdown-picker-and-button-on-timeline.png)

   >[!TIP]
   >
   >    Se você não tiver registros conectados ou se os registros conectados não tiverem pelo menos dois campos de data, a caixa **Select um tipo de registro vinculado** não estará disponível.

1. Escolha uma **Data de início** e um **Campo de data de término**.

   >[!TIP]
   >
   >    As datas de início e término devem ser sequenciais. Se a Data final for anterior à Data inicial, nenhum registro será exibido na linha do tempo.

   Uma seta apontando para a direita é exibida na barra do registro selecionado na linha do tempo, caso eles estejam conectados a outros registros.
1. Clique na seta à direita para expandir um tipo de registro e exibir suas conexões. <!--update screen shot at production-->

   ![Campanhas detalhadas por programas na exibição de linha do tempo](assets/campaigns-broken-down-by-programs-in-timeline-highlighted.png)

   >[!IMPORTANT]
   >
   >    Quando você exibe vários registros conectados no detalhamento, eles não estão em ordem hierárquica.
   >
   >Por exemplo, se você estiver visualizando a linha do tempo das campanhas e adicionar Produtos e Programas ao detalhamento, os Programas não serão necessariamente conectados aos Produtos primeiro.
   >
   >Tanto os Produtos quanto os Programas devem estar conectados às campanhas para serem exibidos como opções para a opção de detalhamento, e você pode adicioná-los ao detalhamento em qualquer ordem.

1. (Condicional) Se você estiver exibindo a linha do tempo no modo Compacto, clique em **Alternar exibição**. O detalhamento não está visível no modo **Compacto**.

   >[!TIP]
   >
   >Select **Não mostrar novamente** no **Alternar para o modo de exibição Padrão?** antes de alternar a exibição.
   >
   >Esta preferência é lembrada somente para o navegador atual. Se você alterar navegadores ou computadores, terá que selecionar esta preferência novamente.
   >
   >Você não pode reverter para o modo Compacto depois de alternar a exibição para Padrão e exibir registros conectados na exibição.
1. (Opcional) Repita as etapas acima para adicionar mais registros conectados.



