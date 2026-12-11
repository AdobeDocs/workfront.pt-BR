---
user-type: administrator
product-area: system-administration;setup
title: Revisor da solicitação
description: Saiba como o Revisor da solicitação, um Colaborador de IA pré-criado, verifica solicitações em busca de informações ausentes, não claras ou inconsistentes.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 5%
---
# Revisor da solicitação

<div class="preview">As informações nesta página se referem a funcionalidades ainda não disponíveis no geral. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes.</div>

O Revisor da solicitação é um AI Collaborator pré-criado que verifica os detalhes, formulários personalizados e anexos de solicitações quanto a informações ausentes, confusas ou inconsistentes. Ele publica feedback ou faz alterações com a aprovação do usuário.

Para obter mais informações sobre Colaboradores de IA pré-criados, consulte [Configurar Colaboradores de IA pré-criados](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacote</td> 
   <td><p>Select, Prime ou Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licença</td> 
   <td><p>[!UICONTROL Padrão]</p></td> 
  </tr> 
  <tr> 
   <td>Configurações de nível de acesso</td> 
   <td><p>Você precisa ser um [!UICONTROL Administrador do Sistema] ou um Administrador de Grupo para configurar o Revisor da Solicitação.</p><p>Nenhum nível de acesso específico é necessário para usar o Revisor da solicitação.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Pré-requisitos

* Sua organização deve ter o Adobe CX Coworker habilitado. Para obter mais informações, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Você deve ter créditos CX Enterprise Coworker suficientes para executar as operações usadas pelo Revisor da Solicitação.

## Configurar o Revisor da Solicitação

{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. Na página **Adicionar Colaborador**, em **Colaboradores Nativos da Adobe**, clique em **Solicitar Revisor**.
1. No campo **Nome do Colaborador da IA**, digite um nome para o colaborador. Esse é o nome que aparece na lista de responsáveis disponíveis em uma tarefa.
1. No campo **Descrição do AI Collaborator**, insira uma descrição da finalidade do colaborador ou das ações que ele executa.
1. No campo **Nível de Acesso**, selecione um nível de acesso para este colaborador. Esse nível de acesso controla o que o colaborador pode fazer, da mesma forma que um nível de acesso controla o que um usuário pode fazer.
1. (Opcional) No campo **Grupos**, selecione os grupos aos quais o colaborador será associado.

   >[!NOTE]
   >
   >Se você for um administrador de grupo, este campo exibirá somente os grupos para os quais você é um administrador. Os administradores de grupo devem selecionar pelo menos um grupo.

1. Na área **Triggers**, analise quando o colaborador inicia nas tarefas ou problemas aos quais está atribuído. Por padrão, o colaborador é iniciado quando é atribuído e o trabalho está pronto para ser iniciado. Para alterar isso, clique no ícone **Editar** e selecione um acionador. Para obter mais informações, clique em **Como esses acionadores funcionam**.
1. Clique em **Salvar**.

   >[!NOTE]
   >
   >Você não precisa fornecer credenciais de plataforma externa para o Revisor da solicitação. Após ligá-lo, leva cerca de 30 segundos para ser provisionado. Um ponteiro é exibido até que o colaborador esteja pronto.

Para obter mais informações sobre a página Adicionar Colaborador e os outros tipos de colaboradores, consulte [Configurar um colaborador no ambiente de Visualização](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Usar o Revisor da solicitação

Para fazer com que o Revisor da Solicitação marque uma solicitação:

1. Vá para a solicitação que deseja revisar.
1. Atribua o Revisor da Solicitação à solicitação. Para obter informações sobre como atribuir um colaborador, consulte [Usar Agentes de Trabalho](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

   O Revisor da Solicitação publica seus resultados na área **Atualizações** da solicitação. As informações da lista de resultados que estão ausentes ou não correspondem.
1. (Opcional) Responda à mensagem do Revisor da solicitação na área **Atualizações**.

   O Revisor da solicitação atualiza a solicitação de acordo com sua resposta.
