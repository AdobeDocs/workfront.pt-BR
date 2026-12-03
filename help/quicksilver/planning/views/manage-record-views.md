---
title: Gerenciar Visualizações de Registro
description: É possível exibir registros em uma exibição de tabela, linha do tempo ou calendário ao usar o Adobe Workfront Planning. Este artigo descreve como criar uma visualização e editar uma existente.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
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
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '1653'
ht-degree: 5%
---
# Gerenciar exibições de registro

<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Depois de selecionar um tipo de registro na área Adobe Workfront Planning, você pode exibir todos os registros desse tipo de várias maneiras.

Você pode visualizar registros em visualizações de vários formatos que oferecem a flexibilidade de explorar e entender informações da melhor maneira para você. Se você quiser uma visão geral estruturada, uma história cronológica, um layout baseado em data ou uma lista simples rolável, cada exibição oferece uma perspectiva exclusiva.

É possível exibir registros nas seguintes exibições:

* Tabela

  Para obter mais informações, consulte [Gerenciar a exibição de tabela](/help/quicksilver/planning/views/manage-the-table-view.md).

* Linha do tempo

  Para obter mais informações, consulte [Gerenciar a exibição da linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md).

* Calendário

  Para obter mais informações, consulte [Gerenciar a exibição de calendário](/help/quicksilver/planning/views/manage-the-calendar-view.md).

* Lista

  É possível exibir registros em uma página de registro Conectado em uma exibição de lista.

  >[!IMPORTANT]
  >
  >Não é possível aplicar uma exibição de lista a uma lista de registros em uma página de tipo de registro. Você só pode aplicar uma exibição de lista em uma página Registro conectado de um registro a uma lista de projetos conectados. <!--this will change-->

  Para obter mais informações, consulte os seguintes artigos:

  * [Adicionar uma página de registros conectados a um registro](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
  * [Gerenciar a exibição de lista](/help/quicksilver/planning/views/manage-the-list-view.md)

Este artigo descreve as seguintes informações sobre visualizações de registro:

* [Criar e editar um modo de exibição](#create-or-edit-record-views)
* [Habilitar os indicadores de presença em tempo real em uma exibição](#enable-the-real-time-presence-indicator-in-a-view)
  <!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

Para obter mais informações sobre o gerenciamento de exibições de registros do Workfront Planning, consulte também os seguintes artigos:

* [Excluir exibições de registros](/help/quicksilver/planning/views/delete-record-views.md)
* [Duplicar exibições de registros](/help/quicksilver/planning/views/duplicate-record-views.md)
* [Compartilhar exibições](/help/quicksilver/planning/access/share-views.md)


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
  <tr> 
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

## Considerações ao trabalhar com visualizações de registro

* As exibições no Workfront Planning são específicas do tipo de registro. Não é possível aplicar a mesma exibição a dois tipos de registro diferentes.
* As exibições criadas estão visíveis somente para você e os usuários com os quais você compartilha as exibições.
* Quando você modifica ou exclui uma exibição, ela é modificada e excluída para todos os usuários que têm permissões para a exibição.
* Cada usuário pode criar no máximo 100 visualizações. Você pode exibir mais de 100 visualizações para um tipo de registro, mas um usuário pode criar apenas 100 visualizações.
* Embora alguns elementos de exibição possam ser aplicados a várias exibições para o mesmo registro, eles são exclusivos para cada exibição de registro:

  * Filtro
  * Classificar (para a exibição de tabela)
  * Cores da linha (para a exibição de tabela)
  * Campos (para a exibição de tabela)
  * Detalhamento (para a exibição de linha do tempo)
  * Agrupamento (para as exibições de tabela e linha do tempo)
  * Aparência da barra (para as visualizações de linha do tempo e calendário)
  * Altura da linha (para a tabela e a exibição mensal do calendário)

  Por exemplo, ao criar um filtro em uma exibição de tabela, os resultados do filtro ficam visíveis somente na exibição selecionada (a exibição de tabela) e não em todas as exibições associadas ao tipo de registro.

  >[!TIP]
  >
  >Alguns elementos de visualização não estão disponíveis para todas as visualizações.

<div class="preview">

* Por padrão, as exibições de registros são organizadas nas seguintes seções:

  * **Minhas Exibições**: Exibições que você criou.
  * **Exibições compartilhadas**: exibições compartilhadas com você por outras pessoas.
  * **Exibições do Sistema**: Exibições criadas pelo sistema. As exibições do sistema estão disponíveis somente para exibições de lista.

  Não é possível renomear seções de exibição padrão de modificação.

* É possível criar seções personalizadas para suas exibições e movê-las ou as exibições compartilhadas com você para as seções personalizadas. Não é possível mover exibições do sistema para uma exibição personalizada.

</div>


## Semelhanças e diferenças entre visualizações de registro

A tabela a seguir mostra as semelhanças e diferenças entre as exibições de tabela, linha do tempo e calendário:

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| Recurso | Exibição em tabela | Exibição da linha do tempo | Visualização de calendário | Visualização em lista |
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| Exibir registros em um formato de tabela | ✓ |              | | ✓ |
| Exibir todos os campos como colunas em uma tabela ou lista | ✓ |              |    | ✓ |
| Ocultar ou mostrar campos (ou colunas) | ✓ |               |    | ✓ |
| Editar valores de campo para cada registro | ✓ |               |             | ✓ |
| Adicionar registros como novas linhas na exibição | ✓ |               |        | ✓ |
| Adicionar campos como novas colunas na exibição | ✓ |               |         | ✓ |
| Copiar linhas de uma lista externa e colá-las em uma tabela | ✓ |               |          | ✓ |
| Exibir registros em uma linha do tempo |            | ✓ |             |  |
| Filtrar registros | ✓ | ✓ | ✓ | ✓ |
| Exibir registros em um calendário |           |              | ✓ |  |
| Registros de grupo | ✓ | ✓ |  |  |
| Classificar registros | ✓ |              |  | ✓ |
| Registros de código de cores | ✓ | ✓ | ✓ |  |
| Agrupamentos de código de cores |           | ✓ |  |  |
| Pesquisar registros específicos | ✓ | ✓ |  | ✓ |
| Compartilhar a exibição com outras pessoas | ✓ | ✓ | ✓ | ✓ |
| Abrir a página do registro na exibição | ✓ | ✓ |    | ✓ |
| Exibir registros por ano e trimestre |           | ✓ |    |  |
| Exibir registros por mês |           | ✓ | ✓ |  |
| Exibir registros por semana |           |               | ✓ |  |
| Exportar informações de uma visualização | ✓ |               |    |  |
| Exibir em tela inteira | ✓ | ✓ | ✓ |  |
| Criar registros na exibição | ✓ | ✓ | ✓ | ✓ |
| Dividir registros por suas conexões |          | ✓ |    |  |
| Copiar ou duplicar exibição | ✓ | ✓ | ✓ | ✓ |
| <span class="preview">Exibir seções personalizadas</span> | ✓ | ✓ | ✓ | ✓ |

## Criar ou editar exibições {#create-or-edit-views}

As informações desta seção se aplicam aos seguintes tipos de exibição:

* Tabela
* Linha do tempo
* Calendário

Para obter informações sobre exibições de lista, consulte [Gerenciar a exibição de lista](/help/quicksilver/planning/views/manage-the-list-view.md).

{{step1-to-planning}}


1. Clique no cartão de um espaço de trabalho.

   O espaço de trabalho é aberto e os tipos de registro são exibidos como cartões.

1. Clique em um cartão de tipo de registro.

   A página de tipo de registro é aberta.

   Por padrão, todos os registros do tipo selecionado são exibidos na exibição de tabela.

1. Clique no ícone suspenso ![Ícone suspenso](assets/drop-down-icon.png) ao lado do nome do modo de exibição atual e clique em **+Novo modo de exibição**.

1. Selecione entre os seguintes tipos de exibições:

   * Tabela
   * Linha do tempo
   * Calendário

1. Escolha um tipo de exibição e clique em **Criar**. Uma nova exibição é adicionada ao menu suspenso <span class="preview">na **seção Minhas exibições**</span>.

   <span class="preview">As exibições compartilhadas estão listadas na seção **Exibições compartilhadas**. </span>

   >[!TIP]
   >
   >Quando você cria um tipo de registro, a exibição de tabela também é criada por padrão.
   >
   >Para criar uma exibição de linha do tempo ou calendário, o tipo de registro para o qual você cria a exibição deve ter pelo menos dois campos de data.
   >
   >Caso contrário, as opções Linha do tempo e Calendário estarão esmaecidas.
   >  

   ![Criar caixa de exibição](assets/create-view-box.png)


1. <span class="preview">(Opcional) A partir de uma exibição criada ou compartilhada com você, passe o mouse sobre o nome da exibição e clique no menu **Mais** ![Mais menu](assets/more-menu.png) > **Mover para a seção** > escolha uma seção para mover a exibição para outra seção</span>

   <span class="preview">Ou</span>

   <span class="preview">Clique em **Nova seção** para criar uma seção.</span>

   <span class="preview">A caixa **Nova seção** é aberta.</span>

1. <span class="preview">(Condicional) Na caixa **Nova seção**, adicione um nome à seção e clique em **Criar**.</span>

   <span class="preview">![Nova caixa de seção para exibições](assets/new-section-box-with-create-button.png)</span>

   <span class="preview">O modo de exibição selecionado está posicionado sob a nova seção. Você pode mover exibições entre seções a qualquer momento.</span>

   <span class="preview">As seções que você criar estarão visíveis somente para você. Outros usuários podem criar suas próprias seções.</span>

1. <span class="preview">(Opcional) Passe o mouse sobre o nome de uma seção, clique no menu **Mais** ![Mais menu](assets/more-menu.png) e clique em **Renomear** para renomear uma seção.</span>

1. (Opcional) Para editar um modo de exibição existente, clique no menu suspenso à direita do nome do modo de exibição atual, digite o nome de um modo de exibição no campo **Pesquisa** e pressione Enter no teclado.

   >[!TIP]
   >
   >Você pode usar a seguinte combinação de teclado para abrir a caixa de pesquisa global em qualquer página do Workfront Planning e pesquisar exibições:
   >
   >* CTRL+K para Windows
   >* ⌘+K para Mac
   >
   >![Caixa de pesquisa global](assets/global-search-box.png)

1. (Opcional) No menu suspenso Exibir, arraste e solte as exibições na ordem de sua preferência.

   ![Menu suspenso de tipos de visualização da lista de tipos de registros](assets/view-types-drop-down-from-record-type-list.png)

1. (Condicional) Clique em **Avançar** ao criar uma exibição de linha do tempo ou calendário.

   Por padrão, o Workfront atribui à exibição um dos seguintes nomes:

   * `Table < number >`
   * `Timeline < number >`
   * `Calendar < number >`

   O número é um incremento gerado automaticamente.

1. (Condicional) Selecione as **Datas de início** e **datas de término** para os registros que serão exibidos na exibição de linha do tempo ou calendário.

   >[!NOTE]
   >
   >    Você pode selecionar entre campos de data de registro ou campos de data de pesquisa a partir de tipos de objeto ou registro conectados.
   >
   >Você deve usar agregadores para campos de data (MAX ou MIN) ao selecionar campos de pesquisa ao conectar tipos de registro. Apenas a adição dos agregadores permite usar as datas das conexões como datas de Início e Término para as exibições de linha do tempo e calendário.
   >
   >Para obter informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).

1. Clique em **Criar**.

   A visualização é exibida como uma nova guia. As exibições são exibidas na ordem cronológica de quando foram criadas ou compartilhadas com você.
1. (Opcional) Clique no menu **Mais** ![Mais exibições de ícones de seta para baixo](assets/more-caret-down-icon-views.png) ao lado da última exibição para exibir todas as exibições do tipo de registro selecionado.

1. (Opcional) Para renomear uma exibição depois de sua criação, clique no menu suspenso exibição e no menu **Mais** ![Mais menu](assets/more-menu.png) > **Renomear** para atualizar o nome da exibição

   Ou

   Clique duas vezes no nome da exibição e comece a digitar o novo nome.  <!--ensure there is not another saving step here?!-->

1. (Opcional) Clique no ícone **Tela cheia** ![Abrir ícone de tela cheia](assets/open-full-screen-icon.png) para abrir qualquer modo de exibição em tela cheia, em seguida no ícone **Sair da tela cheia** ![Sair do ícone de tela cheia](assets/exit-full-screen-icon.png) ou em Escape no teclado para sair da tela cheia.

1. (Opcional) Para gerenciar um tipo específico de visualização, consulte os seguintes artigos:

   * [Gerenciar a exibição de tabela](/help/quicksilver/planning/views/manage-the-table-view.md)
   * [Gerenciar a exibição de linha do tempo](/help/quicksilver/planning/views/manage-the-timeline-view.md)
   * [Gerenciar a exibição de calendário](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## Ativar o indicador de presença em tempo real em uma exibição

Você pode ver se outros usuários estão editando registros ao mesmo tempo que você seguindo os indicadores de presença em tempo real na exibição.

>[!NOTE]
>
>Não é possível exibir indicadores de presença em tempo real em uma exibição de lista.

Os avatares de outros usuários que estão editando informações de registro ao mesmo tempo que você exibe no canto superior direito de todas as visualizações de registro, por padrão.

Ao exibir a visualização de tabela, você também pode visualizar qual campo outro usuário está editando no momento em que você está visualizando o registro.

Para obter mais informações, consulte [Gerenciar a exibição de tabela](/help/quicksilver/planning/views/manage-the-table-view.md).



<!--## Add a view as a favorite - this is not possible yet-->
