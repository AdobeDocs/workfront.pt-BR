---
user-type: administrator
product-area: system-administration;setup
title: Especialista em produção
description: Saiba como o Especialista em produção, um Colaborador de IA pré-criado, redimensiona imagens carregadas de acordo com as especificações na descrição da tarefa.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 7%
---
# Especialista em produção

<div class="preview">As informações nesta página se referem a funcionalidades ainda não disponíveis no geral. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes.</div>

O Especialista em produção é um Colaborador de IA pré-criado que produz imagens em todos os tamanhos necessários, de modo que os designers não precisam redimensioná-las manualmente. Ele redimensiona as imagens carregadas de acordo com as especificações na descrição da tarefa.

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
   <td><p>Você precisa ser um [!UICONTROL Administrador do sistema] ou um Administrador de grupo para configurar o Especialista em produção.</p><p>Nenhum nível de acesso específico é necessário para usar o Especialista de produção.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Pré-requisitos

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* O especialista em produção deve ser ativado por um administrador do Workfront antes de ser usado.
* Sua organização deve usar a nova experiência Documentos. Para obter mais informações, consulte [visão geral do armazenamento na nuvem do Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Sua organização deve ter um direito à Adobe Firefly e créditos da Adobe Firefly.
* Sua organização deve ter o Adobe CX Coworker habilitado. Para obter mais informações, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Você deve ter créditos suficientes do CX Enterprise Coworker para executar as operações usadas pelo Especialista de produção.

## Configurar o especialista em produção

Para ativar o Especialista de produção:

{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. Na página **Adicionar Colaborador**, na área **Pronto para usar**, ative a opção **Especialista em Produção**.

Para obter mais informações sobre a página Adicionar Colaborador, consulte [Configurar um colaborador no ambiente de Visualização](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Usar o especialista em produção

Para fazer com que o Especialista em produção crie versões redimensionadas de uma ou mais imagens:

1. Crie uma tarefa.
1. No campo **Descrição** da tarefa, insira as dimensões para cada imagem e quaisquer outros detalhes que o Especialista de Produção precise.
1. Na área **Documentos** da tarefa, anexe a imagem ou as imagens que deseja redimensionar.
1. Siga um destes procedimentos:

   * Atribua o especialista em produção à tarefa. Para obter informações sobre como atribuir um colaborador a uma tarefa, consulte [Usar Agentes de Trabalho](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).
   * Na área **Atualizações** da tarefa, digite **@**, selecione o Especialista em Produção e envie a atualização.

   O Especialista em produção leva de 3 a 5 minutos para ser executado e publica seu status na área Atualizações.

1. (Condicional) Se o Especialista em produção precisar de mais informações, ele publicará na área Atualizações. Responda à publicação com as informações solicitadas.

   Os especialistas em produção listam as alterações planejadas nas imagens na área Atualizações.

   O Especialista em produção cria versões redimensionadas da imagem anexada nos tamanhos listados na tarefa.
