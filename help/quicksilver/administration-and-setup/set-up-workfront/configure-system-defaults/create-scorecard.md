---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: Criar um Scorecard
description: Um scorecard mede o alinhamento de um projeto com os critérios estabelecidos anteriormente de um portfólio. Um cartão de pontuação geralmente reflete a missão, os valores e os objetivos estratégicos de uma organização.Os gerentes do Portfolio geralmente definem as perguntas e respostas do cartão de pontuação para garantir que sejam significativas e valiosas durante a priorização e a seleção do projeto. Um administrador do [!DNL Adobe Workfront] cria os scorecards com base nas recomendações dos gerentes de portfólio.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 89c9b450-72a6-4b72-98d1-22956696543a
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Moddac2gKcXbmssSrzrMMcxuj-7al8Md76Vkjw-CSoY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '868'
ht-degree: 4%
---
# Criar um cartão de pontuação

<!--Audited: 11/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->


<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



Um scorecard mede o alinhamento de um projeto com os critérios estabelecidos anteriormente de um portfólio. Um cartão de pontuação geralmente reflete a missão, os valores e os objetivos estratégicos de uma organização.

Como gerente de portfólio, você pode definir as perguntas e respostas do cartão de pontuação para garantir que sejam significativas e valiosas durante a priorização e a seleção do projeto.

Como administrador do [!DNL Adobe Workfront], você pode criar scorecards com base nas recomendações dos gerentes de portfólio.

As perguntas e respostas escolhidas para um cartão de pontuação devem ser quantificáveis para fornecer um valor de alinhamento para comparar projetos diferentes.

Você pode criar um cartão de pontuação da seguinte maneira:

* Do zero
* Copiando um existente

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Workfront</td> 
   <td><p>Workfront ou Workflow Prime ou superior</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licença do Adobe Workfront</td> 
   <td><p>Padrão</p> <p>Plano</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurações de nível de acesso</td> 
   <td>Você deve ser um administrador do Workfront. </td> 
  </tr> 
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Criar um cartão de pontuação do zero

{{step-1-to-setup}}

1. Clique em **[!UICONTROL Scorecards]** e em **[!UICONTROL Novo scorecard]**.

   A caixa **Novo Scorecard** é aberta.

   ![Nova caixa de scorecard](assets/new-scorecard-350x173.png)

1. Especifique um **[!UICONTROL Nome do Scorecard]** e uma **[!UICONTROL Descrição]**.

   O nome é exibido ao associar o cartão de pontuação ao projeto. A descrição é exibida ao lado do nome do cartão de pontuação na lista do cartão de pontuação.

1. Clique no menu suspenso **[!UICONTROL Adicionar pergunta]** para abrir a seção [!UICONTROL pergunta de scorecard] e especifique as seguintes informações para a pergunta:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Pergunta]</td> 
      <td>Digite a pergunta que deseja incluir no cartão de pontuação.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Pontos]</td> 
      <td>Digite o máximo de pontos possível para esta pergunta.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Pontos Negativos]</td> 
      <td>Select esta opção para indicar que [!DNL Workfront] deve subtrair do total de pontos possíveis. Pontuações negativas não podem ser adicionadas ao máximo de pontos possível de um cartão de pontuação.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Tipo de Exibição]</td> 
      <td>Select <strong>[!UICONTROL Value(0-100)]</strong> se desejar exibir um campo numérico no scorecard onde os usuários podem especificar qualquer valor entre 0-100.<p>Ou selecione <strong>[!UICONTROL Suspenso]</strong> ou <strong>[!UICONTROL Botões de Opção]</strong> para criar uma resposta que os usuários possam especificar usando esse controle. Clique em <strong>[!UICONTROL Adicionar resposta]</strong> e digite o <strong>[!UICONTROL Valor]</strong> em pontos percentuais para esta resposta, caso ela seja atendida. Se você escolher 100%, o número de pontos atribuídos para essa pergunta será totalmente atingido. Se você quiser indicar que esta resposta contém apenas uma parte do total de pontos atribuídos a esta pergunta, selecione um valor percentual mais baixo. Por exemplo, se a sua pergunta for avaliada em 10 pontos e você quiser que essa resposta tenha 5 desses pontos, escolha 50% para o seu valor.</p>
      <p>Select <strong>[!UICONTROL Padrão]</strong> se você quiser indicar que esta é a resposta padrão.</strong></p>
     </tr> 
    </tbody> 
   </table>

1. Clique em **[!UICONTROL Adicionar pergunta]** para adicionar mais perguntas e respostas ao cartão de pontuação, seguindo as mesmas etapas.

   >[!NOTE]
   >
   >Você pode reordenar as perguntas no cartão de pontuação arrastando e soltando as perguntas na ordem correta.

1. Clique em **[!UICONTROL Salvar]**.

   Isso cria o cartão de pontuação e os gerentes de projeto agora podem anexá-lo ao business case do projeto.


1. <span class="preview">(Opcional) Para editar um cartão de pontuação, selecione-o na lista de cartões de pontuação e clique em **Editar** ![Editar cartão de pontuação](assets/edit-scorecard-icon.png) na parte inferior da lista. </span>

1. <span class="preview">(Opcional) Para excluir um cartão de pontuação, selecione-o na lista de cartões de pontuação e clique em **Excluir** ![Excluir cartão de pontuação](assets/delete-scorecard-icon.png) na parte inferior da lista. </span>

## Copiar um scorecard existente

Você pode criar um cartão de pontuação copiando e editando um existente.

{{step-1-to-setup}}

1. Clique em **[!UICONTROL Scorecards]** no painel esquerdo.
1. Select um scorecard na lista e clique em **Copiar** na parte superior da lista do scorecard <span class="preview"> ou **Copiar** ![Ícone Copiar scorecard](assets/copy-scorecard-icon.png) na parte inferior da lista</span>.

   A caixa de scorecard **Copiar** é aberta.

   ![Copiar caixa de scorecard](assets/copy-scorecard-box.png)

   >[!TIP]
   >
   >O nome do cartão de pontuação é exibido no título da caixa.

1. Especifique as seguintes informações:

   * **Scorecard**: atualize o nome do scorecard.  Por padrão, o nome é atualizado automaticamente de acordo com o seguinte formato:

     `Original scorecard name (Copy)`
   * **Descrição**: digite informações adicionais sobre o cartão de pontuação.
1. Clique em **Salvar**.

   Isso cria um novo cartão de pontuação com as mesmas informações que o original. Os gerentes de projeto agora podem anexá-lo ao seu caso de negócios de projeto.
1. (Opcional) Clique em **Exportar** e escolha **CSV** ou **XLSX** para exportar uma lista de scorecards para um arquivo do Excel ou separado por vírgula.

## Aplicar um cartão de pontuação a um projeto

Um usuário com permissões de [!UICONTROL gerenciar] para um projeto pode aplicar um scorecard a um projeto depois que o scorecard tiver sido criado pelo administrador [!DNL Workfront].

Um cartão de pontuação é adicionado a um projeto como parte da criação de um business case para o projeto. Para obter mais informações sobre como adicionar um cartão de pontuação a um projeto, consulte [Aplicar um cartão de pontuação a um projeto e gerar uma Pontuação de Alinhamento](../../../manage-work/projects/define-a-business-case/apply-scorecard-to-project-to-generate-alignment-score.md).

Para obter mais informações sobre permissões de projeto, consulte [Compartilhar um projeto em [!DNL Adobe Workfront]](../../../workfront-basics/grant-and-request-access-to-objects/share-a-project.md).


