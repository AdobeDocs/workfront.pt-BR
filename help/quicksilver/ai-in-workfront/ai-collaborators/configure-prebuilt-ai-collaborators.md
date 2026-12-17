---
user-type: administrator
product-area: system-administration;setup
title: Configurar colaboradores de IA pré-criados
description: Como administrador do Adobe Workfront, você pode configurar Colaboradores de IA pré-criados da Adobe, como o Revisor da solicitação, como Agentes de trabalho que os usuários podem atribuir a tarefas e problemas.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 4%
---
# Configurar colaboradores de IA pré-criados

<div class="preview">As informações destacadas nesta página se referem a funcionalidades ainda não disponíveis no geral. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes.</div>

## Visão geral

Os Colaboradores de IA pré-criados são Agentes de trabalho prontos da Adobe configurados para executar um trabalho específico, como verificar solicitações de informações ausentes. Eles estão disponíveis como Agentes de trabalho nativos do Adobe, portanto, você não precisa configurar um agente em uma plataforma externa ou fornecer credenciais de plataforma externa.

Ao configurar um Agente de Trabalho, você seleciona um Colaborador pré-criado como a origem do agente. Em seguida, você pode nomear o Agente de trabalho, definir seu nível de acesso e escolher as ações que ele pode realizar. Os usuários atribuem o Agente de trabalho configurado a tarefas ou problemas da mesma forma que atribuem qualquer outro Agente de trabalho. Os usuários não precisam saber que o agente é um Collaborator pré-criado.

Para obter mais informações sobre os Agentes de trabalho e outros tipos de Colaboradores de IA, consulte [Configurar Colaboradores de IA](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md).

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
   <td>[!UICONTROL Administrador do Sistema] ou Administrador de Grupo</td> 
  </tr> 
  </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## Pré-requisitos

Sua organização deve ter o Adobe CX Coworker habilitado. Para obter mais informações, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

## Configurar um colaborador de IA pré-criado

### No ambiente de produção

Você configura um Colaborador de IA pré-criado ao configurar um Agente de trabalho. Na área **Escolher origem do agente**, selecione **Adobe Nativo** e selecione o Colaborador pré-criado que deseja usar na lista abaixo.

Para obter as etapas completas, consulte [Configurar um Agente de Trabalho no ambiente de Produção](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront).

### No ambiente de Pré-visualização

<div class="preview">

Você ativa um Colaborador de IA pré-criado na página **Adicionar Colaborador**. Em **Colaboradores Nativos da Adobe**, clique no colaborador que você deseja configurar, como **Solicitar revisor** ou **CX Enterprise Coworker**. Alguns colaboradores pré-criados estão listados em **Pronto para uso**, onde você os ativa com um botão de alternância.

Para obter as etapas das áreas Detalhes e Acionadores, consulte [Configurar um colaborador no ambiente de Visualização](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

</div>

Depois que o Collaborator é configurado, os usuários podem atribuí-lo a tarefas ou problemas. Para obter mais informações, consulte [Usar Agentes de Trabalho](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

## Colaboradores de IA pré-criados disponíveis

### CX Enterprise Coworker {#cx-enterprise-coworker}

Usa o Adobe CX Enterprise Coworker para atender a solicitações de trabalho.

Para obter mais informações, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

### Revisor da solicitação {#request-reviewer}

O Revisor da solicitação verifica os detalhes, formulários personalizados e anexos de solicitações quanto a informações ausentes ou inconsistentes. Ele publica feedback ou faz alterações com a aprovação do usuário.

Para obter mais informações, consulte [Solicitar Revisor](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md).

>[!NOTE]
>
>Você poderá atribuir o Revisor da Solicitação a uma regra de roteiro quando a regra for criada, mas não poderá atribuí-la posteriormente.

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## Pronto para usar os colaboradores de IA

<div class="preview">

Os seguintes colaboradores de IA estão prontos para uso. Na página **Adicionar Colaborador**, na área **Pronto para usar**, ative o botão de alternância para o colaborador que deseja usar.

### Resumidor de contexto {#context-summarizer}

O Summarizer de Contexto resume as alterações em um registro do Workfront Planning e publica o sumário nos projetos conectados desse registro. Ele mantém informações breves fluindo downstream para que o contexto não seja espalhado. Isso ajuda os gerentes de registro e os gerentes de projeto a manterem a equipe de projeto atualizada sem escrever relatórios.

Requisitos: Um projeto do Workfront e um projeto do Workfront Planning devem estar conectados a um registro do Planning. O Context Summarizer deve ser acionado para execução.

Para obter mais informações, consulte [Context Summarizer](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md).

### Especialista em produção {#production-specialist}

O Especialista em produção produz imagens em todos os tamanhos necessários, portanto, os designers não precisam redimensioná-las manualmente. Ele redimensiona as imagens carregadas de acordo com as especificações na descrição da tarefa.

Requisito: Os usuários devem atribuir o Especialista de produção a uma tarefa ou problema.

Para obter mais informações, consulte [Especialista em produção](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md).

### Comparador de versão {#version-comparer}

O Comparador de versões compara duas versões de um documento para que as equipes de projeto possam mover o conteúdo mais rapidamente, em vez de detectar diferenças manualmente. Ele compara a versão mais recente do documento com a versão anterior e comenta com um resumo das alterações.

Requisito: O documento deve ter mais de uma versão.

Para obter mais informações, consulte [Comparador de Versões](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md).

### Gerenciador de metadados {#metadata-manager}

O Gerenciador de metadados ajuda as equipes de marketing a localizar, marcar e rotular documentos enquanto o trabalho está em andamento, em vez de posteriormente. Ele sugere metadados de imagem pesquisáveis e os aplica após a aprovação do usuário.

Requisito: o Gerenciador de metadados está disponível ao fazer upload de um documento. Os usuários devem acioná-lo na barra de ferramentas.

Para obter mais informações, consulte [Gerenciador de Metadados](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md).

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
