---
title: Criar e Gerenciar um Formulário de Solicitação no Adobe Workfront Planning
description: Depois de selecionar um tipo de registro na área Adobe Workfront Planning, você pode criar um formulário de solicitação e associá-lo a esse tipo de registro. Em seguida, você pode compartilhar um link com outros usuários internos ou externos. Os usuários com um link para o formulário podem preencher os valores de campo nele e, ao enviá-lo, podem adicionar um novo registro para o tipo de registro associado a ele.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 49f25b03-90bb-4317-9e48-289fd61df791
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/j4ZFzyPot9XkML8u1-kmO6x4lRR3X2SGBwfthepmir0'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3468'
ht-degree: 2%
---
# Criar e gerenciar um formulário de solicitação no Planejamento do Adobe Workfront

<!--update the metadata with real information when making this available in TOC and in the left nav-->

<!--this article needs to be re-built - the structure is odd; some of the information needs to move to other articles - like the approval information - there is a standalone approval article - move there-->

<!--take Preview and Production references at Production time-->


<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Você pode criar um formulário de solicitação e associá-lo a um tipo de registro no Adobe Workfront Planning. Em seguida, você pode compartilhar o formulário com outras pessoas, que podem enviar solicitações para criar registros desse tipo.

Este artigo descreve como um gerenciador de espaço de trabalho pode criar um formulário de solicitação associado a um tipo de registro.

Para obter informações sobre como enviar uma solicitação a um tipo de registro para criar um registro, consulte [Enviar solicitações do Adobe Workfront Planning para criar registros](/help/quicksilver/planning/requests/submit-requests.md).

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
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
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>licença do Adobe Planning</p></td> 
   <td><p>Planejamento padrão</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Configuração do nível de acesso</p></td> 
   <td> <p>Você deve adicionar um Workflow e um tipo de licença do Planning ao nível de acesso quando tiver um Workflow e um pacote do Planning</p>   
</td> 
  </tr>  
  <tr> 
   <td role="rowheader"><p>Permissões de objeto</p></td> 
   <td>   <p>Gerenciar permissões para um espaço de trabalho ou tipo de registro</p>  
   <p>Os administradores do sistema têm permissões para todos os espaços de trabalho, incluindo aqueles que não criaram</p>  </td> 
  </tr>  
</tbody> 
</table>

Para obter mais informações sobre requisitos de acesso do Workfront, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Limitações de exibição de campo e valor em formulários de solicitação

Há limitações na forma como determinados campos são exibidos no formulário de solicitação e em como seus valores serão exibidos posteriormente nos registros ou na página de detalhes da solicitação, após o envio de uma solicitação.

Para obter informações sobre como enviar solicitações do Workfront Planning, consulte [Enviar solicitações do Adobe Workfront Planning para criar registros](/help/quicksilver/planning/requests/submit-requests.md).

* Veja a seguir as limitações de como determinados campos são exibidos em formulários de solicitação, registros criados por um formulário de solicitação ou na página de detalhes da solicitação:

  * Não é possível adicionar campos dos seguintes tipos a um formulário de solicitação:

    * Criado por, Última modificação por, Aprovado por
    * Data de criação, Data da última modificação, Data de aprovação
    * ID do registro
    * Campos de pesquisa de objetos do Workfront
    * Campos de pesquisa de registros conectados do Workfront Planning

* Veja a seguir as diferenças entre como os formatos de campo são exibidos no construtor de formulários de solicitação e como os valores dos campos são formatados no registro ou na página de detalhes da solicitação:

  * Os campos Moeda, Número e Porcentagem são exibidos como um tipo de campo de texto de linha única no construtor de formulários.

    No entanto, o formato do campo é preservado e os valores do campo serão exibidos como moeda, números e percentuais após o envio da solicitação, no tipo de registro e na página de detalhes da solicitação.

* A seguir, descrevemos como alguns valores de campo são exibidos nos formulários de solicitação e nas páginas de detalhes da solicitação:

  * A formatação especial dos campos Moeda, Número e Porcentagem não é preservada. Por exemplo, a precisão decimal não é preservada para os valores desses campos nessas áreas.
  * Os valores do campo Pessoas são exibidos como IDs.
  * Os campos de fórmula que não se referem a outros campos ou cálculos não exibem valores. Por exemplo, um campo com uma fórmula `STRING` exibe um valor &quot;N/A&quot;.
  * Os campos de fórmula que se referem aos campos Moeda exibem os valores sem contabilizar taxas de câmbio.
  * Os valores dos campos de parágrafo exibem um valor &quot;N/A&quot; no formulário de solicitação e exibem tags html em vez do texto formatado na página de detalhes da solicitação.

* Não é possível adicionar formulários de solicitação a tipos de registro global em seu espaço de trabalho secundário.

  Para obter mais informações, consulte [Visão geral do tipo de registro entre espaços de trabalho](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

## Criar um formulário de solicitação

Para criar um formulário de solicitação, você deve preencher o seguinte:

* Adicionar um novo formulário e configurar seus campos e elementos de conteúdo
* Definir as configurações do formulário para adicionar opções de aprovação e preenchimento para solicitações futuras
* Publicar formulário

### Adicionar um novo formulário

{{step1-to-planning}}

1. Clique no espaço de trabalho ao qual deseja adicionar registros.

   O espaço de trabalho é aberto e os tipos de registro são exibidos como cartões.

1. Clique em um cartão de tipo de registro. Para obter informações sobre como criar um tipo de registro, consulte [Criar tipos de registro](/help/quicksilver/planning/architecture/create-record-types.md).

   A página do tipo de registro é aberta na exibição acessada pela última vez. Por padrão, uma página de tipo de registro é aberta na exibição em lista.

1. Clique no menu **Mais** ![Mais menu](assets/more-menu.png) à direita do nome do tipo de registro no cabeçalho da página e clique em **Criar formulário de solicitação** se estiver criando o formulário pela primeira vez. Clique em **Solicitar formulários**.

   A página **Formulários de solicitação** é aberta e as solicitações são exibidas na exibição de lista.

   ![Solicitar página de formulários](assets/request-forms-in-list-view.png)

1. Clique em **Novo formulário de solicitação** para adicionar um novo formulário.

   A caixa **Criar formulário de solicitação** é aberta.

1. Na caixa **Criar formulário de solicitação**, atualize o nome do formulário de solicitação. Por padrão, o nome do formulário é **Formulário sem título**. <!--check this; you logged a bug to rename it to 'Untitled request form' but was it fixed?-->
1. (Recomendado) Clique no menu **Mais** ao lado do nome do formulário de solicitação e clique em **Renomear** para atualizar seu nome

   Ou

   <span class="preview">No ambiente de Visualização, clique dentro do campo de nome do formulário no formulário de solicitação para atualizar o nome.</span>
1. (Opcional) Adicione uma **Descrição** para o formulário de solicitação.

   <!--Not possible yet: The Description is visible when you access the request form from the Requests area of Workfront.-->

1. Clique em **Criar**.

   O construtor de formulários de solicitação para o tipo de registro selecionado é aberto na guia **Formulário**.

   ![Modo de edição do formulário de solicitação de campanhas](assets/campaigns-request-form-edit-mode.png)

   O formulário de solicitação contém as seguintes informações, por padrão:

   * Campos de registro disponíveis na exibição de tabela do tipo de registro selecionado.

     Os campos contidos no formulário de solicitação estarão visíveis para todos que enviarem uma solicitação para esse tipo de registro.

   * **Seção padrão**: esta é a quebra de seção padrão que o Workfront aplica ao formulário de solicitação. Todos os campos de registro são exibidos na área **Seção padrão**.
   * Campo **Assunto**: o campo que identificará a solicitação no Workfront. A configuração e o valor do campo **Assunto** não são editáveis.

     >[!NOTE]
     >
     >* O campo **Assunto** exige um valor quando está visível no formulário de solicitação. No entanto, você pode remover o campo **Assunto**, se necessário, e os solicitantes não o verão no formulário quando enviarem a solicitação.
     >* Quando o campo **Assunto** está ausente em um formulário de solicitação, mas há um campo Nome para o nome do registro futuro, o nome da solicitação é automaticamente atribuído ao mesmo nome do registro criado.
     >* Quando os campos **Assunto** e **Nome** estão ausentes no formulário de solicitação, a solicitação é nomeada usando o seguinte padrão: `< Request form name > < Entry date of the request >`; o registro é nomeado como **Sem Título**.
     >* Para exibir as informações do campo **Assunto** no Workfront Planning, é possível adicionar o campo de conexão **Solicitação original** ao tipo de registro associado ao formulário de solicitação. Para obter informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).


1. (Opcional) Passe o mouse sobre qualquer campo no formulário que deseja remover, em seguida, clique no ícone **x** para removê-los. Eles são adicionados à guia **Campos** à esquerda do formulário.

1. (Opcional) Para remover a **Seção padrão** do formulário, faça o seguinte:

   1. Remover todos os campos da **Seção Padrão**.
   1. Clique na guia **Elementos de conteúdo**, adicione uma nova seção e adicione um nome para a seção.
   1. Adicione campos à nova seção.
   1. Clique no ícone **x** para remover a **Seção padrão**.
1. Clique em qualquer campo e use os controles no painel direito no formulário para definir seu tamanho ou qualquer uma das seguintes informações:

   * **Size**: controla o espaço que o campo ocupa no formulário. Não disponível para todos os tipos de campo.
   * **Rótulo**: este é o nome do campo como ele aparecerá no formulário de solicitação. Isso não altera o nome do campo de registro.
   * **Instruções**: adicione mais informações sobre o campo.

   * **Opções**: está disponível somente para campos selecionados. Siga um destes procedimentos:

     * Clique em **Classificar opções de A a Z** para ordená-las automaticamente.
     * Arraste e solte as opções ou ordene-as manualmente.
     * Clique no ícone **Configurações** ![Ícone Configurações](assets/settings-icon.png) e **Select por Padrão** para indicar qual opção é a padrão ou **Ocultar opção** para ocultá-la.

   >[!TIP]
   >
   >Não é possível renomear ou remover opções em um formulário de solicitação do Planning. Você deve editar as opções de campo na exibição de tabela do tipo de registro.

1. Na área **Configurações avançadas**, selecione uma das opções listadas abaixo. Nem todas as opções estão disponíveis para todos os tipos de campo.

   * **Criar um campo obrigatório**: quando selecionado, o campo deve ter um valor. Caso contrário, o formulário não poderá ser enviado.
   * **Adicionar lógica**: defina quais condições devem ser atendidas para que o campo seja exibido ou fique oculto. A lógica de adição está disponível somente quando os campos são, ou são precedidos por, campos de seleção única e múltipla. As regras de validação e valor padrão não estão disponíveis para todos os tipos de campo.

   Selecione entre as seguintes opções:

   * **Exibir**
   * **Ignorar**
   * **Valor padrão**
   * **Validação**
   * **Formatação**
   * **Capacidade de edição**

   Para obter mais informações, consulte [Adicionar regras de lógica a formulários e campos personalizados](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

   >[!TIP]
   >
   >O tipo de campo de cada campo é exibido na parte superior do painel direito, depois que você seleciona o campo no formulário.

1. (Opcional) Clique com o botão direito do mouse em um campo, arraste-o e solte-o em outra posição do formulário.
1. (Opcional) Clique na guia **Elementos de conteúdo** no lado esquerdo do formulário e adicione qualquer um dos seguintes elementos:

   * **Texto descritivo**: adicione instruções para uma nova seção, por exemplo.
   * **Quebra de seção**: esta é uma área do formulário que contém vários campos.

     >[!TIP]
     >
     >Criar um formulário de solicitação do Planning é semelhante a criar um formulário personalizado do Workfront. Para obter mais informações, consulte [Criar um formulário personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

1. (Opcional) Clique em **Visualizar** para ver como o formulário será exibido para outros usuários quando eles o usarem para enviar uma solicitação.
1. Prossiga para um dos seguintes:

   * [Definir configurações do formulário](#configure-form-settings) se desejar definir mais detalhes para o formulário
   * [Publicar formulário](#publish-form) para publicar o formulário de modo que os usuários possam enviar solicitações para ele
   * [Compartilhar um formulário de solicitação](#share-a-request-form) para compartilhar o formulário com outras pessoas ou publicamente

### Definir configurações de formulário

Na guia Configurações, é possível definir regras de aprovação, configurar quando uma solicitação criada a partir deste formulário será marcada como Concluída e atribuir permissões padrão a usuários que interajam com solicitações futuras enviadas usando o formulário.

As regras de aprovação definem o processo de aprovação com base nos valores dos campos nas solicitações enviadas.

Por exemplo, se um formulário de solicitação tiver o campo &quot;Tipo de campanha&quot;, poderá ser criada uma regra que envia a solicitação para uma pessoa quando o campo tem o valor &quot;Digital&quot; e outra pessoa quando ele tem o valor &quot;Imprimir&quot;.

Vários estágios são compatíveis com o processo de aprovação. Quando todas as decisões necessárias em um estágio são tomadas, o próximo estágio começa e os aprovadores do novo estágio recebem uma notificação por email.

Para obter mais informações sobre como adicionar aprovações, consulte [Adicionar aprovação a um formulário de solicitação](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

As opções de conclusão permitem definir se uma solicitação é marcada como concluída quando o objeto solicitado é criado ou quando o objeto criado é concluído. Você define quando o objeto é concluído com base em uma condição especificada.

Use a seção Permissões na área Configurações de um formulário de solicitação para definir as permissões padrão de solicitantes <span class="preview"> e não solicitantes</span> para as solicitações criadas usando o formulário.

Para definir configurações de formulário:

1. Comece a criar ou editar um formulário de solicitação, conforme descrito na seção [Começar a criar um formulário de solicitação](#begin-creating-a-request-form).

   O formulário de solicitação para o tipo de registro selecionado é aberto na guia Formulário.
1. (Opcional) Configure os detalhes do formulário, conforme descrito em [Configurar detalhes do formulário](#set-up-form-details).

1. Para começar a configurar as regras de aprovação, clique em **Aprovações** ![ícone Aprovações](assets/approvals-icon-on-form.png) no painel de navegação esquerdo.

   Você pode criar regras de aprovação de estágio único ou múltiplo e atribuir usuários ou equipes a uma aprovação.

   Para obter mais informações sobre como adicionar aprovações, consulte [Adicionar aprovação a um formulário de solicitação](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

1. Clique em **Solicitar opções de conclusão** no painel esquerdo.
1. Selecione entre as seguintes opções:

   * **A solicitação é concluída quando o objeto solicitado é criado**: isso concluirá a solicitação quando o registro for criado.
   * **A solicitação é concluída quando o objeto solicitado é concluído**: isso concluirá a solicitação quando o registro for marcado como concluído.

1. (Condicional) Se você selecionou que a solicitação seja marcada como concluída quando o objeto solicitado for concluído, selecione o campo e o valor que indica quando o objeto será concluído. Por exemplo, você pode selecionar o campo Status e o valor Concluído para concluir a solicitação quando o status do objeto criado for definido como Concluído.

1. Clique em **Permissões** no painel esquerdo para configurar as permissões que os usuários terão nas solicitações enviadas usando este formulário por padrão. As permissões concedidas aqui entrarão em vigor imediatamente para solicitações futuras e não afetarão solicitações existentes.
1. <span class="preview">Na seção **Acesso do solicitante**,</span> o Select definiu o nível de permissão para as solicitações enviadas a este formulário pelos usuários que enviam solicitações usando este formulário:

   * **Exibir**: todos os solicitantes podem comentar e compartilhar o formulário.
   * **Contribute**: todos os solicitantes podem comentar, compartilhar e editar o formulário.
   * **Gerenciar**: todos os solicitantes podem comentar, compartilhar, editar e excluir o formulário. Essa é a permissão padrão.

1. (Opcional) <span class="preview">Na seção **Acesso do solicitante**,</span> Desmarque qualquer uma das permissões granulares para cada nível de permissão para impedir que **Qualquer um que enviar esta solicitação** execute as seguintes ações:

   * Comentário
   * Compartilhar
   * Editar. Não disponível para Exibição.
   * Excluir. Não disponível para o Contribute e a Exibição.

     >[!TIP]
     >
     >A permissão granular que você desmarcar aqui ficará esmaecida ao compartilhar a solicitação com os usuários da página de solicitação.

1. <span class="preview">Na seção **Acesso de outros usuários**, selecione o nível de permissão para as solicitações enviadas a este formulário para **Todos neste espaço de trabalho**: </span>

   <div class="preview">

   * **Sem acesso**: nenhum usuário do espaço de trabalho pode acessar solicitações enviadas usando este formulário.
   * **Exibir**: os usuários do Workspace podem comentar e compartilhar o formulário. Essa é a permissão padrão.
   * **Contribute**: os usuários do Workspace podem comentar, compartilhar e editar o formulário.
   * **Gerenciar**: os usuários do Workspace podem comentar, compartilhar, editar e excluir o formulário.

   </div>

1. <span class="preview">(Opcional) Na lista de permissões possíveis, desmarque qualquer uma das permissões granulares de cada nível de permissão para impedir que os usuários do espaço de trabalho executem as seguintes ações:</span>

   <div class="preview">

   * Comentário
   * Compartilhar
   * Editar. Não disponível para Exibição.
   * Excluir. Não disponível para o Contribute e a Exibição.

   </div>

1. <span class="preview"> Adicione pessoas, grupos, equipes e funções de empresas na caixa fornecida na parte inferior desta seção, para indicar quais usuários que não enviaram a solicitação terão as permissões especificadas. </span>

1. <span class="preview"> No campo **Procurar pessoas, grupos, equipes, funções e empresas**, comece a adicionar entidades e conceda a elas permissões de Exibição, Contribute ou Gerenciamento.</span>
   >[!TIP]
   >
   ><span class="preview">A permissão granular que você desmarcar aqui ficará esmaecida ao compartilhar a solicitação com esses usuários na página de solicitação.</span>

1. <span class="preview">Clique em **Preenchimento de formulário de IA** para configurar um prompt personalizado ao usar a funcionalidade **Preencher formulário** ao enviar solicitações. </span>

   >[!TIP]
   >
   ><span class="preview">Você deve anexar um arquivo ao usar a IA para preencher o formulário de solicitação para que o prompt entre em vigor. </span>

1. <span class="preview">Ative a **configuração Habilitar prompt padrão** e adicione um prompt padrão. </span>

   <span class="preview">Torne o prompt o mais detalhado possível. Por exemplo, se você sempre usar arquivos com datas ao usar Preencher formulário, poderá adicionar &quot;Sempre armazenar datas no formato europeu&quot; ao prompt. </span>

   <span class="preview">Quando você usar o recurso **Preencher formulário** e anexar um arquivo ao enviar uma solicitação usando este formulário, a IA executará as edições que você está prescrevendo neste prompt padrão na nova solicitação. Você terá uma alteração para revisar as alterações antes de enviá-la. </span>

   ![Exemplo de prompt padrão de preenchimento de formulário de IA](assets/ai-form-fill-with-default-prompt-example.png)

1. Continue em [Publicar formulário](#publish-form).

1. Clique em **Salvar**.

### Publicar formulário

1. Depois de criar o formulário e salvá-lo, clique em **Publicar** para publicar o formulário e obter um link exclusivo para ele.

   As seguintes situações ocorrem:

   * O botão **Publicar** foi removido.

     O formulário fica disponível na área Solicitações do menu Principal do Workfront.
   * O botão **Cancelar publicação** substitui o botão **Publicar**. Clicar nele impedirá que o formulário seja acessível.
   * Um botão **Compartilhar** é adicionado ao formulário.

1. Clique em **Compartilhar** para compartilhar o formulário com outras pessoas.

   Para obter informações sobre como compartilhar um formulário de solicitação, consulte a seção [Compartilhar um formulário de solicitação](#share-a-request-form) neste artigo
1. Clique na seta à esquerda do nome do formulário no cabeçalho para fechar o formulário.

   A lista **Formulários de solicitação** é aberta e o formulário é exibido na lista.

## Compartilhar um formulário de solicitação

1. Vá para uma lista de formulários de solicitação e siga um destes procedimentos:

   * Clique no menu **Mais** ![Mais menu](assets/more-menu.png) à direita do nome do formulário de solicitação na página do tipo de registro.
   * Clique no nome de um formulário de solicitação na lista para abri-lo.

1. Clique em **Compartilhar** para compartilhar o formulário com outras pessoas.

1. Para compartilhar o formulário internamente, selecione a guia **Compartilhamento interno**, procure o nome de um usuário, equipe, função de trabalho, grupo ou empresa no campo **Conceder acesso para enviar este formulário** e selecione-o quando ele aparecer na lista. A permissão **Enviar** é selecionada por padrão para cada entidade.

1. (Opcional) Clique no menu suspenso após o nome de uma entidade e clique em **Remover** para removê-la da lista e parar de compartilhar o formulário com ela.

   >[!NOTE]
   >
   >Além de equipes, grupos, empresas e funções de trabalho, você pode compartilhar somente com usuários que foram adicionados à Adobe Admin Console. Não é possível adicionar usuários somente do Workfront. Para obter informações, consulte [Gerenciar usuários na Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

1. Na seção **Quem pode enviar solicitações por meio deste formulário**, selecione uma das seguintes opções para indicar quais tipos de usuários podem acessar este formulário:

   * Somente pessoas convidadas podem acessar
   * Qualquer pessoa com acesso de exibição ou superior ao espaço de trabalho
   * Qualquer pessoa com acesso de contribuição ou superior ao espaço de trabalho

   ![Compartilhar caixa para o formulário de solicitação](assets/share-box-for-request-form.png)

1. (Opcional) Clique em **Copiar link** para compartilhar o link para o formulário com pessoas que têm acesso ao formulário e enviar solicitações. O link é copiado para a área de transferência e pode ser compartilhado com outras pessoas.
1. Para compartilhar o formulário publicamente, selecione a guia **Compartilhamento público** e ative a configuração **Criar link público**. Está desativada por padrão.

   ![Compartilhamento público para o formulário de solicitação](assets/share-request-form-publicly-tab.png)

   >[!WARNING]
   >
   >* Quando você habilita a configuração **Criar link público**, qualquer pessoa pode acessar o formulário e enviar um novo registro, mesmo pessoas de fora da sua organização que não tenham uma conta do Workfront.
   >
   >* Um formulário que contém os seguintes tipos de campo não pode ser compartilhado publicamente:
   >
   >     * Conexões do Workfront ou Adobe Experience Manager
   >     * People
   >

1. Escolha uma **Data de expiração do link**.

   Você pode selecionar datas futuras dentro de 180 dias a partir da data atual.

   >[!TIP]
   >
   >Depois que a data de compartilhamento expirar, o formulário de solicitação não estará mais disponível na área Solicitações do Workfront e os links compartilhados com outros usuários não estarão mais acessíveis.

   As pessoas receberão um erro depois que o link expirar e você deverá atualizar a data do link e gerar um novo link para compartilhar antes que as pessoas possam acessar o formulário novamente.

1. (Opcional e condicional) Clique em **Salvar** para salvar os detalhes de compartilhamento do formulário.
1. (Condicional) Se o formulário foi salvo anteriormente, clique em **Copiar link**.

   As opções de compartilhamento de formulário são salvas e o link é copiado para a área de transferência. Agora você pode compartilhá-lo com outras pessoas.

   Para obter informações sobre como criar registros usando um link para um formulário de solicitação, consulte [Enviar solicitações do Adobe Workfront Planning](/help/quicksilver/planning/requests/submit-requests.md).

1. (Condicional) Se você abriu o formulário, clique em **Salvar** no canto inferior direito da guia **Formulário** para salvar o formulário.

## Gerenciar formulários de solicitação existentes

1. Clique no espaço de trabalho onde deseja gerenciar formulários de solicitação.

   O espaço de trabalho é aberto e os tipos de registro são exibidos como cartões.

1. Clique em um cartão de tipo de registro. Para obter informações sobre como criar um tipo de registro, consulte [Criar tipos de registro](/help/quicksilver/planning/architecture/create-record-types.md).

1. Clique no menu **Mais** ![Mais menu](assets/more-menu.png) à direita do nome do tipo de registro no cabeçalho da página e clique em **Solicitar formulários**.

   A página **Formulários de solicitação** é aberta e todos os formulários de solicitação associados ao tipo de registro são exibidos em uma exibição de lista.
1. (Opcional) Atualize os seguintes elementos de exibição na página **Formulários de solicitação** para alterar como as informações são exibidas na tabela:

   * Colunas
   * Agrupamento
   * Altura da linha

   Para obter mais informações, consulte [Gerenciar a exibição de lista](/help/quicksilver/planning/views/manage-the-list-view.md).

1. (Opcional) Passe o mouse sobre o nome de um formulário de solicitação na exibição de lista, em seguida, clique no menu **Mais** ![Mais menu](assets/more-menu.png) à direita do nome do formulário e clique em uma das seguintes opções:

   * **Editar formulário**: clique para editar mais informações sobre o formulário.
   * **Cancelar publicação**: clique para desfazer a publicação do formulário que o remove da área Solicitações no Workfront.
   * **Compartilhar**: clique aqui para modificar quem tem acesso ao formulário.
   * **Copiar link**: clique para copiar rapidamente o link do formulário de solicitação sem abrir o formulário.
   * **Excluir**: clique aqui para excluir o formulário. Todas as solicitações e registros adicionados usando o formulário não são excluídos. O formulário não pode ser recuperado.

   ![Mais menus no formulário de solicitação da lista de formulários de solicitação](assets/more-menu-on-request-form-from-request-forms-list.png)

1. Clique na seta à esquerda de **Formulários de solicitação** no cabeçalho para fechar a lista de formulários de solicitação.

   <!--
   Not possible anymore: 
      The record type page opens. 
   1. (Optional and conditional) Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record type name in the header, then do one of the following: 
      
      1. Click **Update request form** to make any changes to the request form, then click a request form to open and edit it.
      1. Click **Copy link to request form**  to share the link to the form with others. 
   -->

1. (Opcional) Vá para a área **Solicitações** no Workfront e localize o formulário compartilhado para enviar uma solicitação. Para obter informações, consulte [Enviar solicitações do Adobe Workfront Planning para criar registros](/help/quicksilver/planning/requests/submit-requests.md).

<!--

This information is for unified intake process: 

<div class="preview">

#### Create a request form from the Requests area of Workfront

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon.png) in the upper-right corner of Adobe Workfront, or (if available), click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **Requests**.
1. In the upper-right corner of the screen, click **Request forms**.
1. (Conditional) If you are editing an existing request form, select it from the list, then continue to [Configure the form](#confgure-the-form).
1. If you are creating a new request form, in the upper-right corner of the screen, click **New request form**.

   The Create request form box opens

1. In the Create request form box, update the name of the request form. By default, the name of the form is **Untitled form**. 
1. In the Object types field, select the record type that the request form will be associated with. Record types are grouped into the workspace that they exist within.
1. (Optional) Add a **Description** for the request form. 

1. Click **Create**. 

   The request form for the selected record type opens in the Form tab.
1. Continue to [Set up details for the request form](#set-up-details-for-the-request-form).

</div>

-->

<!--
#### Set up Configuration details

>[!NOTE]
>
>This tab is available only in the Production environment.

On the Configuration tab, you can set the approval process and configure when a request created from this form will be marked as Completed.

1. Begin creating or editing a request form, as described in the section [Begin creating a request form](#begin-creating-a-request-form).
   
    The request form for the selected record type opens in the Form tab. 
1. (Optional) Set up any form details, as described in [Set up Form details](#set-up-form-details).    

1. (Optional) If you want to add approvers, click the **Configuration** tab, then add at least one user or team to the **Approvers** field to approve new requests for this record form. 

   ![Configuration tab](assets/configuration-tab.png)

   (******)-below bullet list is duplicated in the Add approval to a request form article(****)

   * You can add one or several approvers to a request form.
   * If at least one approver rejects the request, the request is rejected and the record is not created. The request remains in the Requests area of Workfront.
   * If you add more than one approver, and the Only one decision is required option is not enabled, all approvers must make a decision before a request is either approved or rejected.
   * If a team is set as an approver, only one decision is required from the team.

   For more information about adding approvals to request forms, see [Add approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md). 

1. (Conditional) If you want the record to be created after any one of the approvers has approved it, check the **Only one decision is required** checkbox.

1. Select whether you want a request created from this form to be marked complete when the requested object is created, or when the requested object is completed.
1. (Conditional) If you have selected for the request to be marked complete when the requested object is completed, select the field and value that indicate when the object is complete. For example, you could select the field Status and the value Complete to complete the request when the created object's status is set to Complete.
1. Continue to [Set up Automations details](#set-up-configuration-details) if you want to configure more details for the form, or go to [Complete request form creation](#complete-request-form-creation).

-->

<!--
 
<div class="preview">

#### Set up Automations

You can configure automations in Adobe Workfront Planning that, when activated, create objects in Workfront or records in Workfront Planning when triggered from a Planning record. 

For information on creating automations in other areas of Workfront Planning, see [Configure Adobe Workfront Planning automations](/help/quicksilver/planning/records/configure-automations-to-create-records.md).

1. On the automation's details page, update the following fields in the **Triggers** section: 

   * **Trigger**: Select the action that will trigger the automation. Currently, the only available trigger for request form automation is `When request object status equals pending creation`.

1. Update the following fields in the **Actions** section: 

   * **Actions**: Select the action that you want Workfront to perform when triggering the automation. This is a required field. 
   Currently, the only available Action for request form automation is `Create record`.

     >[!TIP]
     >
     >After you saved the automation, you can no longer change the action selected in this field.
1. Continue to  [Complete request form creation](#complete-request-form-creation).


</div>

-->




