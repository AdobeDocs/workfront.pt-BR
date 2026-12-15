---
navigation-topic: get-started-with-workfront
title: Usar listas aprimoradas
description: As listas aprimoradas usam um formato de tabela para exibir os itens de lista e têm uma aparência diferente das listas padrão.
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0765c0f585fe3ac1f055d601ce2aa21fbe2da3d1
workflow-type: tm+mt
source-wordcount: '4295'
ht-degree: 1%
---
# Usar listas aprimoradas

{{preview-fast-release-general}}

As listas aprimoradas estão disponíveis em algumas áreas do Adobe Workfront. Essas listas usam um formato de tabela para exibir os itens de lista e têm uma aparência diferente das listas padrão. O gerenciamento de visualizações também é aprimorado, incluindo filtragem, agrupamento, gerenciamento de colunas e pesquisa.

Para obter informações sobre as listas padrão, consulte [Introdução a listas no Adobe Workfront](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md).

>[!NOTE]
>
>Cada lista aprimorada pode ser configurada de forma diferente para ajudar a exibir os dados necessários. Todas as listas não usarão todos os recursos descritos neste artigo e algumas listas podem ter recursos especializados que se aplicam somente a essa lista.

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
   <td>
   <p>Colaborador ou posterior</p>
   <p>Solicitação ou posterior</p></td>
  </tr>
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Objetos que usam listas aprimoradas

Abaixo estão alguns tipos de listas de objetos do Workfront que usam o formato de lista aprimorado e algumas das áreas em que eles são exibidos por padrão quando você tem direitos para visualizar o objeto.

>[!NOTE]
>
>Esta lista não é abrangente. Cada uma dessas listas de objetos também pode aparecer em um relatório ou painel. Por exemplo, um relatório de Solicitação ou um painel que contém um relatório de Solicitação também exibe uma lista de solicitações.

| lista do Workfront | Local da lista de objetos |
| --- | --- |
| Prioridades | <ul><li>Início > selecione o ícone Prioridades no menu esquerdo</li><li>Menu principal > Prioridades</li></ul> |
| Lista de solicitações | <ul><li>Menu principal > Solicitações (somente nova experiência)</li><li>Widget Minhas solicitações na página inicial</li></ul> |
| Listas de status, prioridades, severidades, condições e taxas de câmbio em Configuração | <ul><li>Configuração > Preferências do Projeto > Status</li><li>Configuração > Preferências do Projeto > Prioridades</li><li>Configuração > Preferências do Projeto > Severidades</li><li>Configuração > Preferências do Projeto > Condições</li><li>Configuração > Preferências do Projeto > Taxas de Câmbio</li></ul> |
| Listas de ações e campos rastreados nos Feeds de atualização | <ul><li>Configuração > Interface > Atualizar feeds > guia Campos rastreados</li> <li>Configuração > Interface > Atualizar feeds > guia Ações</li></ul> |
| Lista de cartões de pontuação | Configuração > Scorecards |
| Lista de tipos de risco | Configuração > Tipos de Risco |
| Lista de funções e taxas de trabalho em um cartão de taxa | Configuração > Cartões de Taxa > selecione um cartão de taxa > Funções e Taxas de Ordem de Produção |
| Lista de localizações | Configuração > Locais |
| Lista de traduções | Configuração > Localização |
| Listas de integrações | <ul><li>Configuração > Documentos > Integração do SharePoint</li><li>Configuração > Documentos > Integração personalizada</li><li>Configuração > Documentos > Experience Manager Assets</li></ul> |
| <span class="preview">Lista de modelos de layout</span> | <span class="preview">Configuração > Interface > Modelos de Layout</span> |
| <span class="preview">Lista de notificações de eventos</span> | <ul><li><span class="preview">Configuração > Email > Notificações > Notificações de Eventos</span></li><li><span class="preview">Página de Detalhes do Grupo > Notificações de Eventos</span></li></ul> |
| Lista de relatórios | Menu Principal > Relatórios (**Usar pastas compartilháveis** deve estar ativado) |
| Listas de tópicos da fila, grupos de tópicos e regras de roteamento | <ul><li>Projeto ou modelo > Tópicos da fila</li><li>Projeto ou modelo > Grupos de tópicos</li><li>Projeto ou Modelo > Regras de Encaminhamento</li></ul> |
| Lista de instantâneos | Projeto > Instantâneos |
| Lista de recursos para faturamento | Projeto > Recurso para Faturamento |
| Lista de predecessores | Configuração > Tarefa ou Modelo de Tarefa > Predecessoras |
| Novas atribuições avançadas em uma tarefa | Tarefa > Atribuições > Avançado |
| Exibição de um documento em todas as versões | Projeto > Documentos > Detalhes do documento > Todas as versões |
| Exibição do administrador dos painéis | Quadros > Exibição do administrador |
| Documentos no armazenamento em nuvem do Adobe | Projeto, tarefa, problema, portfólio, programa, modelo, tarefa de modelo > Documentos |
| Listas de planos de cenário <!--and initiatives--> | Menu Principal > Cenários |
| Listas de perfis de planilha de horas e tipos de horas | <ul><li>Configuração > Horas e planilhas de horas > Perfis de planilhas de horas</li><li>Configuração > Horas e planilhas de horas > Tipos de horas</li></ul> |

<!--
| Lists of goals and progress indicators | <ul><li>Main Menu > Goals</li><li>Main Menu > Goals > Progress Indicators</li></ul> |
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## Adicionar itens a uma lista aprimorada

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Dependendo da lista aprimorada que você estiver visualizando, execute um dos procedimentos a seguir:

1. Clique no botão azul **Novo** ou **Adicionar** no canto superior direito da lista. Essa opção abre uma caixa de diálogo onde você pode inserir informações. Os dados são salvos como uma nova linha na tabela.

   Ou

1. Clique em **Nova linha** na parte inferior da lista. Essa opção adiciona uma nova linha à tabela. Clique duas vezes em uma célula para inserir informações nela. Cada célula representa um campo para o item de lista. Os campos devem existir antes de você vê-los na lista.

   As listas aprimoradas são compatíveis com estes tipos de campo:

   * Texto de linha única: Você pode especificar informações alfanuméricas limitadas.
   * Número: Você deve especificar informações em um formato de número.
   * Moeda: Você deve especificar informações em um formato de número precedido por um símbolo de moeda.
   * Data: use o calendário para selecionar uma data.
   * Data e hora: use o calendário para selecionar uma data e hora.
   * Seleção única ou múltipla: Select uma ou várias opções de um menu suspenso. Se suportado em uma lista, você pode criar novas opções diretamente na lista suspensa quando nenhum resultado for encontrado.
   * Digitação antecipada: digite o nome de um objeto existente (por exemplo, o nome de um grupo ou um projeto) e escolha o nome na lista de sugestões.
   * Parágrafo: Você pode informar várias linhas de informações alfanuméricas.
   * Destinatário (um ou vários): Select um ou mais usuários como o destinatário do item de lista.
   * Seletor de cores: escolha uma cor no seletor ou digite um código, como hexadecimal ou RGB.

   Os campos Destinatário, Lista suspensa de seleção única e Lista suspensa de seleção múltipla são compatíveis com os seguintes comandos de teclado:

   * Use as setas para cima e para baixo do teclado para percorrer a lista de itens.
   * Pressione a barra de espaço para selecionar um item.
   * Pressione a tecla Delete para remover um item selecionado.

   >[!NOTE]
   >
   >Cada tipo de campo tem suas próprias opções de edição. Alguns campos podem ser somente leitura.
   >
   >Observe que nem todas as listas suportam todos os tipos de campo.

![Exemplo de lista aprimorada](assets/glist-exchange-rates.png)

## Editar itens em linha

Algumas listas aprimoradas permitem editar objetos em linha. Quando você edita as informações nos objetos exibidos em uma lista, o objeto é atualizado imediatamente.

Na lista:

1. Localize o item que deseja editar e clique dentro de qualquer campo na lista.
1. Edite as informações dentro dessa célula e pressione Enter.
1. Pressione Tab para ir para a próxima célula editável.
1. Depois de terminar de modificar todas as células, pressione Enter para salvar as alterações.

![Editar lista aprimorada em linha](assets/edit-enhanced-list-inline.png)

## Editar itens usando a barra de ação

Você pode usar a barra de ações em uma lista aprimorada para editar itens na lista. Nem todas as barras de ação incluem as mesmas opções. Além disso, algumas listas podem não permitir a seleção de itens e a barra de ação não está disponível.

1. Marque a caixa de seleção ao lado de um item em uma lista aprimorada.

   A barra de ação aparece na parte inferior da tela.

   >[!NOTE]
   >
   >Dependendo da lista editada, é possível selecionar um ou vários itens para usar a barra de ação.

1. Clique em uma ação na barra para editar itens. Exemplos de ações que você pode escolher são:

   * Exibir
   * Editar
   * Excluir
   * Copiar
   * Mover para a pasta
   * Compartilhar

   Se nenhuma ação estiver disponível para o item selecionado, a barra de ação exibirá &quot;Nenhuma ação disponível&quot;.

   ![Exemplo da barra de ações](assets/glist-action-bar-statuses.png)

1. Passe o mouse sobre o campo principal de um item de lista, em seguida, clique no ícone de menu **Mais** ![Mais](assets/more-icon.png) para ver ações adicionais. Algumas ações podem ser específicas dessa lista.

   >[!TIP]
   >
   >O campo principal é exibido na primeira coluna da lista.

   ![Mais exemplo de menu](assets/glist-more-menu-priorities.png)

## Personalizar colunas

Dependendo dos objetos que você está visualizando em uma lista aprimorada, é possível ocultar, mostrar ou reordenar colunas na lista.

1. Clique em **Colunas** acima da lista.

   ![Exibir exemplo de colunas](assets/display-columns-090126.png)

1. Use os botões para exibir ou ocultar colunas na lista.

   Você pode pesquisar uma coluna na caixa de pesquisa.

1. Para reordenar as colunas, clique no ícone **Arrastar** ![Ícone Arrastar](assets/drag-icon.png) e mova uma coluna para o local desejado. Mover colunas altera a lista automaticamente.

   >[!NOTE]
   >
   >O campo principal é a primeira coluna na lista. Ela é fixada na primeira posição e não é possível alterar sua coluna. Se o número de colunas for grande, o campo principal é congelado à esquerda e, ao rolar a tela horizontalmente, você sempre o verá.
   >
   >O ícone ao lado de um nome de campo mostra o tipo de campo, como texto ou campo de data.

   Um indicador é exibido no botão **Colunas** quando as colunas estão ocultas. O indicador não aparece ao reordenar as colunas.

   ![Indicador para colunas ocultas](assets/glist-columns-hidden-indicator.png)

   Algumas listas também permitem arrastar e soltar as próprias colunas na ordem preferencial.

### Renomear colunas

Algumas colunas permitem salvar um nome personalizado para o título da coluna.

1. Passe o mouse sobre a coluna, clique na seta para baixo e selecione **Renomear**.

   ![Renomear Select na coluna](assets/glist-rename-or-sort-column.png)

1. Na caixa de diálogo **Renomear**, digite o nome da coluna no campo **Rótulo personalizado** e clique em **Salvar**.

   O novo nome da coluna aparece na lista.

### Adicionar e remover colunas com o Gerenciador de colunas

Você pode usar o **Gerenciador de colunas** em algumas listas aprimoradas para adicionar e remover facilmente colunas na lista. Você pode adicionar ou remover campos personalizados e do sistema que já existem no Workfront como colunas para uma lista aprimorada.

Para adicionar e remover colunas:

1. Clique no ícone + no canto superior direito da tabela para abrir a caixa **Gerenciador de colunas**.
1. Procure um campo de objeto existente na coluna **Disponível** e clique em + à direita do nome do campo para adicioná-lo à coluna **Selecionado**.
1. Clique em - à direita de um campo na coluna **Selecionado** para removê-lo da lista.

   >[!NOTE]
   >
   >Alguns campos podem ser corrigidos e não podem ser removidos.

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. (Opcional) Para reordenar as colunas, passe o mouse sobre um nome de coluna na seção **Selecionado** e clique no ícone **Arrastar** ![Ícone Arrastar](assets/drag-icon.png). Mova as colunas verticalmente para colocá-las em ordem.
1. Clique em **Salvar**.

   ![Gerenciador de colunas](assets/glist-column-manager.png)

   A lista atualiza as colunas de acordo com as escolhas feitas.

## Personalizar linhas

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Para exibir o número total de itens em uma lista, siga um destes procedimentos:

* No ambiente de produção:

  1. Abra uma lista aprimorada.
  1. Role para o final da lista.

     O número total de itens, levando em conta os filtros aplicados, é exibido no canto inferior direito da lista.

<div class="preview">

* No ambiente de Pré-visualização:

  1. Abra uma lista aprimorada.
  1. Quando disponível, exiba o número total de itens à esquerda da caixa de pesquisa rápida, no canto superior direito da lista.
  1. (Condicional) Se houver itens que não sejam exibidos na tela por padrão, role a página para exibir mais.

</div>

Para alterar a altura da linha em uma view:

1. Clique no ícone **Altura da linha** ![Ícone de altura da linha](assets/row-height-icon.png) em uma lista aprimorada.

   Isso atualiza o comprimento vertical de uma linha. Escolha entre as seguintes opções:
   * Pequena
   * Padrão. Esta é a opção padrão.
   * Médio
   * Alta

Para alterar a ordem das linhas:

1. Arraste e solte linhas na ordem preferida.

   >[!NOTE]
   >
   >Se você tiver uma classificação aplicada, não poderá alterar a ordem das linhas manualmente.

## Atualizar elementos de lista aprimorados

Os seguintes elementos são componentes de uma lista aprimorada:

* **Exibir**: define as colunas, os filtros e os agrupamentos na lista com as configurações predefinidas
* **Filtros**: limita a quantidade de informações exibidas na lista
* **Agrupamentos**: organizar os itens da lista de acordo com campos comuns
* **Classificar**: organiza os itens em uma lista de acordo com a ordem que você identifica para um determinado campo
* **Pesquisa**: encontra rapidamente um item usando uma palavra-chave de pesquisa

### Aplicar e criar visualizações

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Para aplicar ou criar uma view:

1. Clique na lista suspensa **Exibições** e selecione uma exibição existente para aplicá-la à lista

   Ou

   Clique em **Novo modo de exibição** para criar um.

1. (Condicional) Para adicionar um novo modo de exibição, insira um nome para o modo de exibição e clique em **Criar**.
1. (Opcional) Oculte, exiba ou reorganize as colunas. Para obter mais informações, consulte [Personalizar colunas em uma lista aprimorada](#customize-columns-in-an-enhanced-list).
1. (Opcional) Filtre a lista. Para obter mais informações, consulte [Filtrar itens em uma lista aprimorada](#filter-items-in-an-enhanced-list).
1. (Opcional) Agrupe os itens na lista. Para obter mais informações, consulte a seção [Agrupar itens em uma lista aprimorada](#group-items-in-an-enhanced-list) neste artigo.

   As alterações nas exibições são salvas automaticamente. Na próxima vez que você aplicar essa visualização, as configurações de coluna e filtro permanecerão da maneira definida.

### Compartilhar uma exibição

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Na lista suspensa **Exibições**, você pode ver exibições organizadas em três seções:

* **Exibições do Sistema**: exibições que o administrador do sistema atribuiu a você. Não é possível compartilhar visualizações do sistema.
* **Exibições compartilhadas**: exibições que foram compartilhadas com você por outros usuários.
* **Minhas Exibições**: Exibições que você criou e pode compartilhar com outras pessoas. Você pode compartilhar visualizações com outros usuários, equipes ou grupos.

Quando você compartilha uma exibição, todos os elementos de exibição (colunas, filtros e agrupamentos) são incluídos.

<span class="preview">Você também pode criar seções personalizadas. Para obter informações, consulte a seção [Criar seções personalizadas para exibições](#create-custom-sections-for-views) neste artigo.</span>

Para compartilhar uma exibição:

1. Na lista suspensa **Exibições**, passe o mouse sobre a exibição em **Minhas Exibições** que você deseja compartilhar, clique no menu **Mais** ![Mais menu](assets/more-icon.png) e clique em **Compartilhar**.
1. Na caixa de diálogo Compartilhar, digite os nomes dos usuários, equipes, grupos, empresas ou funções de trabalho com os quais deseja compartilhar a exibição e selecione-os na lista quando eles forem exibidos.

   Você pode conceder as seguintes permissões aos recipients:

   * **Modo de exibição**: os usuários podem aplicar o modo de exibição à lista, mas não podem compartilhá-lo.

     Quando usuários com acesso de Visualização atualizam a visualização, essas alterações são salvas nas preferências pessoais do usuário. Um ponto azul no nome da exibição (nas **Exibições Compartilhadas** do usuário) mostra que atualizações pessoais são aplicadas à exibição.

   * **Gerenciar**: os usuários podem renomear, compartilhar ou excluir o modo de exibição e editar os seus elementos.

     Quando Gerenciar acesso de usuários fazem alterações na exibição, todos os usuários que têm a exibição compartilhada com eles verão essas atualizações quando a exibição for aplicada à lista.

1. Clique em **Salvar**.

   Se você compartilhar uma exibição com um usuário e, em seguida, remover esse acesso, a exibição será removida das **Exibições Compartilhadas** do usuário. Se a visualização compartilhada do usuário tiver sido aplicada à lista quando o acesso for removido, a visualização padrão do sistema será aplicada.

### Copiar uma exibição

Dependendo do ambiente usado para copiar uma visualização, execute uma das ações a seguir, descritas nas próximas duas seções.

#### Copiar uma exibição no ambiente de produção

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Quando uma exibição é compartilhada com você para a qual você não tem permissão para editar, é possível copiar a exibição e salvá-la com um novo nome. Você deve primeiro fazer alterações na exibição antes de copiá-la.

1. Na lista suspensa Exibições, passe o mouse sobre a exibição em **Exibições Compartilhadas** das quais você modificou as configurações e deseja copiar, clique no menu **Mais** ![Mais menu](assets/more-icon.png) e clique em **Copiar com preferências**.

   Uma nova visualização é criada automaticamente. O nome da exibição copiada segue o padrão `Original view name (copy)` e é exibido na seção de exibições **Minhas Exibições**.

   Você é o proprietário desta exibição e pode renomeá-la, editá-la, compartilhá-la ou excluí-la. Se o proprietário da exibição original remover o acesso compartilhado a essa exibição, você ainda terá acesso à exibição criada copiando o original compartilhado.

   >[!NOTE]
   >
   >A opção **Copiar com Preferências** só estará disponível depois que você fizer alterações em uma exibição que foi compartilhada com você.

<div class="preview">

#### Copiar uma exibição no ambiente de Visualização

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Há duas maneiras de copiar uma exibição:

* Copiar uma visualização com suas configurações originais. Esta opção de cópia está disponível para os modos de exibição que você gerencia, na seção **Meus Modos de Exibição**, bem como para os modos de exibição que você não tem permissão para editar, como os do sistema e os compartilhados com você.

  Essa opção remove todas as configurações alteradas na exibição e copia as configurações originais.

* Copie uma exibição modificada. Essa opção de cópia está disponível para exibições que você não tem permissão para editar, como exibições do sistema e exibições compartilhadas com você.

  Essa opção copia todas as modificações feitas nas configurações de exibição.

Para copiar uma visualização com suas configurações originais:

1. Na lista suspensa Exibições, passe o mouse sobre a exibição em **Exibições do Sistema**, **Exibições Compartilhadas** ou **Minhas Exibições** que você deseja copiar, clique no menu **Mais** ![Mais menu](assets/more-icon.png) e clique em **Copiar**.

   Uma nova visualização é criada automaticamente. O nome da exibição copiada segue o padrão `Original view name (copy)` e é exibido na seção de exibições **Minhas Exibições**.

   Você é o proprietário desta exibição e pode renomeá-la, editá-la, compartilhá-la ou excluí-la. Se a visualização original tiver sido compartilhada com você e seu proprietário remover o acesso compartilhado a ela, você ainda terá acesso à visualização criada ao copiar a original.

   >[!NOTE]
   >
   >A opção **Copiar** está disponível em todas as exibições.

Para copiar uma exibição com suas modificações:

1. Na lista suspensa Exibições, passe o mouse sobre a exibição em **Exibições do Sistema** ou **Exibições Compartilhadas** das quais você modificou as configurações e deseja copiar, clique no menu **Mais** ![Mais menu](assets/more-icon.png) e clique em **Copiar com minhas alterações**.

   Uma nova visualização é criada automaticamente. O nome da exibição copiada segue o padrão `Original view name (copy)` e é exibido na seção de exibições **Minhas Exibições**.

   Você é o proprietário desta exibição e pode renomeá-la, editá-la, compartilhá-la ou excluí-la. Se o proprietário da visualização original remover o acesso compartilhado a ela, você ainda terá acesso à visualização criada ao copiar a original.

   >[!NOTE]
   >
   >A opção **Copiar com minhas alterações** só estará disponível quando você tiver feito alterações em uma exibição do sistema ou em uma exibição compartilhada com você.

</div>

<!--
Old info - replaced - Dec 3, 2026: 
### Copy a view

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and which want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences** .

   A new view is created automatically. The name of the copied view follows the following pattern: `Original view name (copy)`and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences**  option is only available when you have made changes to a view that was shared with you.
-->


### Redefinir uma visualização

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Quando uma exibição é compartilhada com você e você não tem permissão para editar e atualiza essa exibição, é possível redefini-la para a exibição original.

1. Na lista suspensa **Exibições**, passe o mouse sobre a exibição em **Exibições Compartilhadas** que você deseja redefinir, clique no menu **Mais** ![Mais menu](assets/more-icon.png) e clique em **Redefinir para o padrão**.

   Os elementos de exibição (colunas, filtros e agrupamentos) são redefinidos para as configurações originais que foram compartilhadas com você.

   >[!NOTE]
   >
   >A opção **Redefinir para o padrão** só estará disponível depois que você fizer alterações em uma exibição compartilhada com você.

   ![Copiar e redefinir opções de exibição](assets/glist-copy-view-shared-with-you.png)

### Aplicar formatação condicional em uma exibição

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

A formatação condicional ajuda a realçar informações importantes na exibição com base em critérios comuns.

1. Clique no ícone **Formatar células** ![Ícone Formatar células](assets/format-cells-icon.png). A caixa **Formatar** é aberta.

1. Clique em **Adicionar condição**.
1. Na linha **If**, selecione um campo, escolha um valor de campo e adicione um modificador. Os modificadores mudam, dependendo do tipo de campo escolhido.

   >[!TIP]
   >
   >Somente os campos visíveis na lista aprimorada estão disponíveis para formatação condicional.

1. (Opcional) Em vez de adicionar um valor de campo, clique no ícone **Comparar com outro campo** ![Comparar com outro campo](assets/compare-to-another-field-icon.png) e escolha um campo cujo valor você deseja comparar ao valor do campo selecionado. Por exemplo, você pode comparar os campos Assunto e Descrição em itens de solicitação.

   >[!TIP]
   >
   >Somente os campos visíveis na exibição de lista estão disponíveis para formatação condicional. Os campos comparados devem ser do mesmo tipo.

1. (Opcional) Clique em **Adicionar condição** na linha **If** para adicionar mais condições à mesma regra.

   >[!TIP]
   >
   >É possível adicionar até 10 condições em uma regra de condição e até 20 regras para um campo.

1. Clique no conector **Or** entre as condições para alterar para **And** e indicar que várias condições devem ser atendidas ao mesmo tempo. **Or** é o conector padrão.
1. Na linha **Formatar**, selecione um campo para indicar qual coluna será formatada.
1. (Opcional) Clique no ícone **círculo de cores** ícone ![ícone de formato de cor](assets/color-format-icon.png) ao lado do campo selecionado, para expandi-lo e escolher outra cor na área **Preenchimento da célula** para alterar a cor do plano de fundo em uma célula ou escolha uma cor na área **Cor do texto** para alterar a cor do texto em uma célula.
1. Clique no ícone **Formato do texto** ![Ícone do formato do texto](assets/text-format-icon.png) e selecione uma das seguintes opções para formatar o texto em uma célula:
   * Negrito
   * Itálico

1. Ative a configuração **Aplicar à linha** para aplicar a formatação à linha inteira do campo que atende às condições.

1. (Opcional) Clique em **Adicionar condição** na caixa **Formatar** para adicionar outra regra a outro campo e repetir as etapas acima.
1. (Opcional) Clique em **Limpar tudo** para remover toda a formatação.
1. Clique fora da caixa **Formatar** para fechá-la.

   Isso retornará à exibição em lista.
   A formatação é aplicada imediatamente à exibição de lista.
   Há um ponto azul ao lado do ícone **Formatar células** para indicar que a exibição tem formatação especial aplicada.

### Filtrar itens em uma lista aprimorada

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Os filtros ajudam a reduzir a quantidade de informações exibidas na lista.

1. Clique em **Filtro** acima da lista.
1. Na caixa Filtro, clique em **Adicionar condição**.
1. Select um campo para filtrar.
1. O Select é um modificador de filtro, como &quot;É qualquer um de&quot;, &quot;Não é nenhum&quot;, &quot;É antes&quot; ou &quot;É depois&quot;. As opções do modificador são diferentes dependendo do tipo de campo pelo qual você está filtrando.

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
   >
   >    <div class="preview">
   >
   >   * **Is today**
   >   * **Is yesterday**
   >   * **Is tomorrow**
   >   * **Is this month**
   >   * **Is last month**
   >   * **Is next month**
   >
   >  </div>

   -->

1. Select o valor ou os valores do campo. Dependendo do tipo de campo pelo qual você está filtrando, talvez seja solicitado que você selecione o item em uma lista, pesquise por ele ou use um calendário para selecionar um intervalo de datas.

   ![Filtrar em listas aprimoradas](assets/glist-filter-with-options.png)

   O filtro é aplicado automaticamente à lista.

   >[!TIP]
   >
   >Para aplicar um filtro personalizado, selecione uma das seguintes opções para um valor de campo:
   >
   >* **Eu (usuário conectado)** para fazer referência ao usuário conectado nos campos que fazem referência aos usuários.
   >
   >* **Minhas equipes** ou **Minha equipe doméstica** para consultar suas equipes em campos referentes a equipes.
   >
   >* **Meus grupos** ou **Meu grupo doméstico** para fazer referência aos seus grupos em campos que fazem referência a grupos.
   >
   >* **Minha empresa** para fazer referência à sua empresa nos campos que fazem referência a empresas.
   > 
   >* **Minhas funções** ou **Minha função principal** para fazer referência às suas funções de trabalho em campos que fazem referência às funções.

1. Clique em **Adicionar condição** para adicionar outra condição ao filtro.

   É possível unir vários filtros por um conector AND ou OR.

1. Quando o filtro for aplicado, você poderá abrir as opções **Filtro** novamente para alterar as opções de filtro ou limpar todos os filtros.

   Um indicador é exibido no botão **Filtro** quando um filtro é aplicado à lista.

   ![Indicador aplicado de filtro](assets/glist-filter-applied-indicator.png)

### Agrupar itens em uma lista aprimorada

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Agrupamentos separam os objetos na lista em áreas com base em critérios específicos.

O Workfront fornece um número limitado de agrupamentos predefinidos e você não pode modificá-los.

1. Clique em **Agrupamento** acima da lista.
1. Select um agrupamento para organizar sua lista.

   ![Select a grouping](assets/glist-grouping-choose-a-group-by.png)

1. Clique em **Recolher tudo** para exibir a lista com todos os agrupamentos recolhidos. A opção padrão é exibir a lista com todos os agrupamentos expandidos.<!--Delete this line at January release-->
1. Quando o agrupamento é aplicado, você pode abrir as opções de Agrupamento novamente para recolher ou expandir todos os agrupamentos de uma vez, alterar o agrupamento para agrupar por um campo diferente ou limpar todos os agrupamentos.

   ![Agrupamento em listas aprimoradas](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   Um indicador é exibido no botão **Agrupamento** quando um agrupamento é aplicado à lista.

   ![Indicador de agrupamento aplicado](assets/glist-grouping-applied-indicator.png)

   <span class="preview">Para recolher ou expandir todos os agrupamentos na lista, clique na seta ao lado do título da primeira coluna.</span>

   <span class="preview">![Recolher todos os agrupamentos](assets/collapse-expand-all-groupings.png)</span>

### Classificar em uma lista aprimorada

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Para classificar colunas individuais:

1. Passe o mouse sobre a coluna, clique na seta para baixo e selecione **Classificar**.

   Um ícone ao lado de um nome de coluna indica que a lista é classificada pelos valores dessa coluna e a direção da classificação.

   >[!NOTE]
   >
   >Algumas colunas podem não ser classificáveis, dependendo da lista.

   ![Classificar por uma coluna](assets/glist-sort-by-column.png)

1. (Opcional) Para classificar seu trabalho em um agrupamento, clique em **Agrupamento**, vá para a linha do agrupamento aplicado, clique na lista suspensa classificador e selecione uma ordem crescente ou decrescente.

   ![Classificar em um agrupamento](assets/sort-in-groups.png)

   >[!TIP]
   >
   >A ordem de classificação é diferente com base no tipo de campo pelo qual você classifica.

## Pesquisar em uma lista aprimorada

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

1. Digite a palavra-chave pela qual você deseja pesquisar na caixa **Pesquisar**, no canto superior direito da lista.

   No ambiente de Produção, os resultados são destacados na lista à medida que você digita.

   <span class="preview">No ambiente de Visualização, a lista é filtrada para exibir somente os itens que correspondem aos critérios de pesquisa. O número total de registros à esquerda da caixa de pesquisa rápida é substituído pelo número de itens encontrados.</span>

   ![Termo de pesquisa destacado](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >A pesquisa procura em todas as colunas em todos os itens da lista. Se a lista for longa, a pesquisa incluirá itens que talvez você precise rolar para ver. Quando a lista é filtrada, a pesquisa só verifica o que está sendo exibido no momento.

## Exportar uma lista aprimorada

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

É possível exportar algumas das informações em uma lista aprimorada para um arquivo .CSV ou do Excel.

1. Em uma lista aprimorada, clique em **Exportar** no canto superior direito da página.
1. Selecione uma das seguintes opções:

   * CSV
   * XLSX
1. Procure um local para salvar o arquivo e salve-o.

<div class="preview">

## Criar seções personalizadas para exibições

>[!NOTE]
>
>Nem todas as listas aprimoradas têm todos os elementos descritos nesta seção.

Além das seções padrão pelas quais as exibições de lista são organizadas, você pode adicionar seções personalizadas.

1. (Opcional) Em uma exibição criada ou compartilhada com você, passe o mouse sobre o nome da exibição e clique no menu **Mais** ![Mais menu](assets/more-icon.png) > **Mover para a seção** > escolha uma seção para mover a exibição para outra seção

   Ou

   Clique em **Nova seção** para criar uma seção.

   A caixa **Nova seção** é aberta.
1. (Condicional) Na caixa **Nova seção**, adicione um nome à seção e clique em **Criar**.


   A exibição selecionada é colocada sob a nova seção. Você pode mover exibições entre seções a qualquer momento.
   As seções que você criar estarão visíveis somente para você. Outros usuários podem criar suas próprias seções.

1. (Opcional) Passe o mouse sobre o nome de uma seção, clique no menu **Mais** ![Mais menu](assets/more-icon.png) e clique em **Renomear** para renomear uma seção.

</div>



