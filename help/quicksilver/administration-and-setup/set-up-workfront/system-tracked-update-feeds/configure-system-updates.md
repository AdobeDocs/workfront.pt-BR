---
user-type: administrator
product-area: system-administration;setup
navigation-topic: system-tracked-update-feeds
title: Configurar atualizações do sistema
description: O Workfront gera atualizações automáticas do sistema na área [!UICONTROL Atualizações] de um objeto para registrar as alterações que os usuários executam no objeto. Como administrador do [!DNL Workfront], você pode configurar quais campos de objeto e ações [!DNL Workfront] rastreia para registrar atualizações do sistema.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 54fc3f77-57d1-47f1-8e16-73626a6733ec
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/xucBhD4dm4gA-BJt-mqb3Lstxgc5NFGd49rJhX1MGRk'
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '1036'
ht-degree: 9%
---
# Configurar atualizações do sistema

<!-- Audited: 08/2025 -->


<span class="preview">As informações nesta página se referem a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

O [!DNL Adobe Workfront] gera atualizações automáticas do sistema na área [!UICONTROL Atualizações] de um objeto para registrar os seguintes eventos:

* Alterações feitas pelos usuários em um campo de objeto
* Ações executadas por usuários em um objeto

Essas atualizações do sistema incluem o seguinte tipo de informação:

* A alteração que foi feita
* O nome do usuário que fez a alteração
* A hora e a data da alteração

Para obter mais informações sobre atualizações do sistema, consulte [Atualizações rastreadas pelo sistema](../system-tracked-update-feeds/system-tracked-update-feeds.md).

Como administrador do [!DNL Workfront], você pode configurar quais campos de objeto e ações [!DNL Workfront] rastreia para registrar atualizações do sistema.

Por exemplo, você pode fazer com que o [!DNL Workfront] rastreie todas as alterações que os usuários fazem nos nomes de problemas em todo o sistema. Qualquer alteração no nome do problema aparece como uma atualização do sistema na área [!UICONTROL Atualizações] do problema.

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] pacote</td> 
   <td><p>Qualquer</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] licença</td> 
   <td><p>[!UICONTROL Padrão]</p>
   <p>[!UICONTROL Plan]</p>
   </td> 
  </tr>  
  <tr> 
   <td role="rowheader">Configurações de nível de acesso</td> 
   <td><p>[!UICONTROL Administrador do Sistema]</p></td>
  </tr> 
 </tbody> 
</table>

*Para obter mais detalhes sobre as informações nesta tabela, consulte [Requisitos de acesso na documentação da Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:
<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] plan</td> 
   <td>Any</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] license*</td> 
   <td><p>New: [!UICONTROL Standard]</p>
   Or
   <p>Current: [!UICONTROL Plan]</p>
   </td> 
  </tr>  
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td>[!UICONTROL System Administrator]</td>
  </tr> 
 </tbody> 
</table>
-->

## Determinar quais campos [!DNL Workfront] rastreia um tipo de objeto

Você pode determinar quais informações [!DNL Workfront] rastreia quando os usuários alteram as informações associadas a um determinado tipo de objeto em toda a interface [!DNL Workfront]. Para fazer isso, adicione ou remova os campos que você deseja que [!DNL Workfront] rastreie para esse tipo de objeto.

>[!NOTE]
>
>* [!DNL Workfront] não pode acompanhar e registrar atualizações sobre campos personalizados calculados.
>* Você pode personalizar a atualização do sistema para projetos, tarefas, problemas, portfólios, programas e usuários. Você não pode personalizar a atualização do sistema para modelos, documentos ou folhas de horas, mas [!DNL Workfront] registra atualizações do sistema para esses objetos.
>


### Adicionar campos que você deseja que [!DNL Workfront] acompanhe {#add-fields-you-want-workfront-to-track}

Você pode adicionar campos que você deseja que [!DNL Workfront] rastreie para um tipo específico de objeto em toda a interface [!DNL Workfront]. Quando os usuários alteram informações nesse campo, o [!DNL Workfront] registra informações sobre a alteração como uma atualização do sistema na área [!UICONTROL Atualizações] do objeto.

>[!NOTE]
>
>É possível rastrear até 300 campos incorporados e personalizados nos feeds de atualização. Se você estiver rastreando o número máximo de campos e quiser rastrear campos adicionais que não são exibidos na subguia [!UICONTROL Todos os campos], remova primeiro alguns dos campos rastreados para rastrear novos campos. Para obter mais informações sobre como remover campos dos campos de atualização, consulte [Remover campos que você não deseja rastrear](#remove-fields-you-don-t-want-tracked).

{{step-1-to-setup}}

1. No painel à esquerda, clique em **[!UICONTROL Interface]** e depois em **[!UICONTROL Feeds de Atualização]**.
1. (Opcional) Na guia **Campos rastreados**, dependendo dos tipos de campos que você deseja rastrear no feed de atualização, selecione uma das seguintes opções no menu suspenso:

   * **Todos os campos**: exibe uma lista de campos internos e personalizados.
   * **Campos internos**: exibe uma lista de campos internos.
   * **Campos personalizados**: exibe uma lista de campos personalizados. Você deve criar os campos personalizados antes que eles estejam disponíveis na lista.

1. Clique em **[!UICONTROL Adicionar campos]** e selecione o objeto que deseja rastrear no menu suspenso.

   Selecionar campos manualmente não está disponível para todos os objetos que têm uma área Atualizações.

   Select de campos para os seguintes objetos:

   * Projeto
   * Tarefa
   * Problema
   * Portfólio
   * Programa
   * Usuário

   A caixa **Adicionar campos** é aberta para cada objeto selecionado.
1. Na caixa **Adicionar campos**, comece digitando um campo interno (padrão) ou um campo personalizado para o objeto e, em seguida, selecione-o quando ele aparecer na lista.

   >[!NOTE]
   >
   >Se [!DNL Workfront] já estiver rastreando o campo, você não poderá adicioná-lo uma segunda vez na lista.

1. Depois de adicionar todos os campos que você deseja que [!DNL Workfront] rastreie, clique em **[!UICONTROL Adicionar]**.
Os campos internos adicionados aparecem na subguia **[!UICONTROL Campos internos]**, e os campos personalizados aparecem na subguia **[!UICONTROL Campos personalizados]**.
A subguia **[!UICONTROL Todos os campos]** mostra os campos internos e personalizados que [!DNL Workfront] rastreia.

### Remova os campos que você não quer rastrear {#remove-fields-you-don-t-want-tracked}

Você pode remover campos que não deseja que o sistema rastreie para um tipo específico de objeto em toda a interface [!DNL Workfront].

{{step-1-to-setup}}

1. Clique em **[!UICONTROL Interface]** e depois em **[!UICONTROL Feeds de Atualização]**.

1. Na guia **[!UICONTROL Campos Rastreados]**, selecione a subguia **[!UICONTROL Todos os campos]**. Os campos integrados e personalizados que estão sendo rastreados no momento são exibidos.

1. Select o campo que você deseja interromper o rastreamento e clique no ícone **[!UICONTROL Remover]** ![Ícone Remover](assets/remove-icon.png).

1. Na caixa **[!UICONTROL Remover Campo]** exibida, clique em **[!UICONTROL Sim, Remova-o]** para confirmar.

   Quaisquer atualizações sobre os campos rastreados anteriormente são preservadas na área [!UICONTROL Atualizações] onde foram gravadas.

## Determinar quais ações [!DNL Workfront] rastreia um tipo de objeto

Você pode ter [!DNL Workfront] ações de rastreamento que os usuários executam em objetos na interface [!DNL Workfront].

Por exemplo, você pode fazer com que [!DNL Workfront] registre uma atualização sempre que um usuário alterar uma atribuição para uma tarefa ou problema.

A alteração aparece como uma atualização do sistema na área [!UICONTROL Atualizações] para a tarefa ou problema.

Quando você desabilita uma ação, qualquer atualização gravada anteriormente sobre essa ação é preservada na área [!UICONTROL Atualizações] onde ela foi gravada. [!DNL Workfront] para de gravar as novas atualizações para a ação desabilitada.

A tabela a seguir descreve as ações que você pode rastrear em objetos em [!DNL Workfront]:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <col> 
 <thead> 
  <tr> 
   <th><strong>Ação</strong> </th> 
   <th><strong>Objetos aos quais a ação se aplica</strong> </th> 
   <th><strong>Status padrão</strong> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td>A atribuição foi alterada</td> 
   <td>Tarefas, Problemas</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
  <tr> 
   <td>A Linha de Base foi excluída</td> 
   <td>Projetos</td> 
   <td> <p>Desabilitado</p> </td> 
  </tr> 
  <tr> 
   <td>Registro de cobrança criado ou excluído</td> 
   <td>Projetos</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
  <tr> 
   <td>Documento criado ou excluído</td> 
   <td>Projetos, tarefas, problemas, portfólios, programas</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
  <tr> 
   <td>Despesa criada ou excluída</td> 
   <td>Projetos, tarefas</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
  <tr> 
   <td>Hora registrada ou excluída</td> 
   <td>Projetos, tarefas, problemas</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
  <tr> 
   <td>Problema excluído</td> 
   <td>Projetos</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
  <tr> 
   <td>Tarefa excluída</td> 
   <td>Projetos</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
  <tr> 
   <td>O acesso de alguém foi alterado</td> 
   <td>Projetos, Tarefas, Problemas, Portfólios, Programas</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
  <tr> 
   <td>Assinar o objeto com comentário</td> 
   <td>Projetos, tarefas, problemas</td> 
   <td> <p>Habilitado</p> </td> 
  </tr> 
 </tbody> 
</table>

Para configurar quais ações você deseja que [!DNL Workfront] rastreie:

{{step-1-to-setup}}

1. Clique em **[!UICONTROL Interface]** e depois em **[!UICONTROL Feeds de Atualização]**.

1. Clique na guia **[!UICONTROL Ações]**.

1. Marque a caixa de seleção de uma ação no Select para ativá-la ou desmarque-a para desativá-la.
1. Clique em **[!UICONTROL Salvar]**.

   <span class="preview">O botão **Salvar** foi removido do ambiente de Visualização e as alterações são salvas automaticamente. </span>


