---
title: Editar espaços de trabalho
description: É possível editar as informações de um espaço de trabalho existente, como renomeá-lo.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 374b6d9c-69a9-4a73-8708-51c14a78c7c9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/krlFOQ-FeaEJt6oJgGp6FuE-6OaOxeW7sz48WmmuRbE'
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
source-git-commit: 578d30796b90bde9123847cc231e1a7948de4d52
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 3%
---
# Editar espaços de trabalho


<span class="preview">As informações nesta página se referem a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



{{planning-important-intro}}

No Adobe Workfront Planning, os espaços de trabalho são locais centralizados para as equipes planejarem o trabalho.

Um espaço de trabalho é uma coleção de tipos de registro usados por uma equipe e representa o ciclo de vida do trabalho da equipe. Você pode personalizar totalmente os espaços de trabalho no Adobe Workfront Planning.

Para obter informações sobre como criar espaços de trabalho, consulte [Criar espaços de trabalho](/help/quicksilver/planning/architecture/create-workspaces.md).

Todas as alterações feitas em um espaço de trabalho ficam visíveis para todos aqueles que têm pelo menos permissões de Exibição para o espaço de trabalho.

Você pode editar um espaço de trabalho das seguintes maneiras:

* Manualmente.

  Este artigo descreve como editar manualmente um espaço de trabalho.

* Uso da Designer do Planning habilitada por IA. No momento, esse recurso está disponível apenas em um programa Beta limitado.

  Para obter informações, consulte [Introdução ao Adobe Workfront Planning Designer](/help/quicksilver/planning/general/planning-ai-designer.md).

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
   <td role="rowheader"><p>Configuração do nível de acesso</p></td> 
   <td> <p>Você deve adicionar um Workflow e um tipo de licença do Planning ao nível de acesso quando tiver um Workflow e um pacote do Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Permissões de objeto</p></td> 
   <td>   <p>Gerenciar permissões em um espaço de trabalho</p>  
   <p>Os administradores do sistema têm permissões para todos os espaços de trabalho, incluindo aqueles que não criaram</p>  </td> 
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
   <td><p> Standard</p>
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
   <td>  <p>Manage permissions to the workspace </p>   </td> 
  </tr> 
</tbody> 
</table>
-->

## Editar um espaço de trabalho

{{step1-to-planning}}

1. (Condicional) Se você for um administrador do Workfront, clique em uma das seguintes opções:

   * **Estou** no(a) espaço(s) de trabalho para acessar espaços de trabalho criados por você
   * **Todos os espaços de trabalho** para acessar espaços de trabalho compartilhados com você ou com espaços de trabalho que você criou

   >[!NOTE]
   >
   >Não é possível editar os espaços de trabalho na guia **Espaços de trabalho de amostra**. Recomendamos usar o pacote de modelos de vários espaços de trabalho para criar espaços de trabalho semelhantes aos da guia Espaço de trabalho de amostra e editar os seus próprios. Para obter informações, consulte [Criar espaços de trabalho](/help/quicksilver/planning/architecture/create-workspaces.md).
1. (Opcional) Clique em **Mostrar tudo** para exibir espaços de trabalho adicionais. O link **Mostrar tudo** é exibido somente quando há mais de duas linhas de cartões de espaço de trabalho.
1. (Opcional) Clique em K **Mostrar menos** para limitar o número de espaços de trabalho exibidos na tela.
1. <span class="preview">(Opcional e condicional) Na guia **Espaços de Trabalho em que estou**, passe o mouse sobre um cartão de espaço de trabalho, clique no menu **Mais** e clique em **Fixar**.</span>

   <span class="preview">O espaço de trabalho está fixado na parte superior da guia. Todos os outros espaços de trabalho são exibidos depois dos espaços de trabalho fixados, em ordem alfabética.</span>

1. <span class="preview">(Opcional e condicional) Clique no ícone ![](assets/pin-icon.png) do **Pin** em um espaço de trabalho fixado ou no menu **Mais** e em **Desfixar** para remover um espaço de trabalho da área de espaços de trabalho fixados na parte superior da guia.</span>

1. Para editar um espaço de trabalho, siga um destes procedimentos:

   * Passe o mouse sobre o cartão de espaço de trabalho e clique no menu **Mais** ![Mais menu](assets/more-menu.png) no canto superior direito do cartão
     Ou
   * Clique no ícone **pesquisar** ![ícone Pesquisar](assets/search-icon.png) no canto superior direito da página Espaços de Trabalho para procurar um espaço de trabalho por nome e clique em um cartão de espaço de trabalho para abrir o espaço de trabalho e, em seguida, clique no menu **Mais** ![Mais menu](assets/more-menu.png) à direita do nome do espaço de trabalho.

   >[!TIP]
   >
   >Você pode usar a seguinte combinação de teclado para abrir a caixa de pesquisa global em qualquer página do Workfront Planning e pesquisar espaços de trabalho:
   >
   >* CTRL+K para Windows
   >* ⌘+K para Mac
   >
   >![Caixa de pesquisa global](assets/global-search-box.png)

1. Clique em **Edit**.

   A caixa **Editar espaço de trabalho** é exibida.

   ![Editar caixa de espaço de trabalho](assets/edit-workspace-box.png)

1. Atualize as seguintes informações na caixa **Editar espaço de trabalho**:

   * Adicione um nome ao espaço de trabalho. <!--did they add a label for this field?-->
   * **Descrição**: adicionar informações sobre o espaço de trabalho.
   * Select um ícone para associar ao espaço de trabalho.

1. Clique em **Salvar** para fechar a caixa Editar espaço de trabalho e aplicar as alterações.

1. (Opcional) Para adicionar uma nova seção do espaço de trabalho, siga um destes procedimentos:

   * Clique em **Adicionar seção** na parte inferior do espaço de trabalho.
   * Passe o mouse sobre o nome de uma seção e clique no menu **Mais** ![Mais menus](assets/more-menu.png), em seguida clique em **Adicionar seção acima** ou **Adicionar seção abaixo**.

1. (Opcional) Para alterar o local de uma seção, siga um destes procedimentos:

   * Passe o mouse sobre o nome de uma seção, clique no ícone **agarrar** ![Capturar ícone](assets/grab-icon.png) e arraste-o e solte-o no lugar certo.
   * Passe o mouse sobre o nome de uma seção e clique no menu **Mais** ![Mais menu](assets/more-menu.png), depois clique em **Mover para cima** ou **Mover para baixo**. A seção se move para cima ou para baixo dentro do espaço de trabalho.

1. (Opcional) Para excluir uma seção do espaço de trabalho, faça o seguinte:

   1. Passe o mouse sobre o nome de uma seção, em seguida, clique no menu **Mais** ![Mais menus](assets/more-menu.png) e clique em **Excluir**. <!--add screen shot when UI is final?-->
   1. Select uma nova seção para mover todos os tipos de registros para ela, em seguida, clique em **Excluir**. <!--check the button name; logged a bug to change it to "Delete" from "Delete section".-->

      Todos os tipos de registro são movidos para a seção de seleção, e a seção é excluída.

1. (Opcional) Clique em **Adicionar tipo de registro** para adicionar tipos de registro ao espaço de trabalho.

   Para obter informações, consulte [Criar tipos de registro](/help/quicksilver/planning/architecture/create-record-types.md).

1. (Opcional) Passe o mouse sobre um cartão de tipo de registro, clique no menu **Mais** ![Mais menu](assets/more-menu.png) no canto superior direito e clique em **Editar** para modificar a aparência de um tipo de registro.

   Para obter informações, consulte [Editar tipos de registros](/help/quicksilver/planning/architecture/edit-record-types.md).

1. (Opcional) Passe o mouse sobre um cartão de tipo de registro, clique no menu **Mais** ![Mais menu](assets/more-menu.png) no canto superior direito e clique em **Excluir** para excluir um tipo de registro.

   Para obter informações, consulte [Excluir tipos de registros](/help/quicksilver/planning/architecture/delete-record-types.md).

1. (Opcional) Pressione e clique em um cartão de tipo de registro para arrastá-lo e soltá-lo em um novo ponto. Você pode arrastar e soltar tipos de registro de uma seção do espaço de trabalho para outra.

   ![Arraste e solte tipos de registros em um espaço de trabalho](assets/drag-and-drop-record-types-in-a-workspace.png)

1. (Opcional) Clique em **Compartilhar** no canto superior direito do espaço de trabalho para compartilhá-lo com outras pessoas.

   Para obter informações, consulte [Compartilhar espaços de trabalho](/help/quicksilver/planning/access/share-workspaces.md).
