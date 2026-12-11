---
user-type: administrator
product-area: system-administration;setup
title: Resumidor de contexto
description: Saiba como o Context Summarizer, um Colaborador de IA pré-criado, resume um registro do Workfront Planning e publica o resumo como uma atualização em seus objetos conectados do Workfront.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 7%
---
# Resumidor de contexto

<div class="preview">As informações nesta página se referem a funcionalidades ainda não disponíveis no geral. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes.</div>

O Summarizer de Contexto é um Colaborador de IA pré-criado que resume um registro do Workfront Planning e publica o resumo como uma atualização em seus objetos conectados do Workfront. Cada vez que você resume o registro do Planning, o objeto conectado recebe uma atualização sobre as alterações. Isso mantém informações breves fluindo para baixo para que o contexto não seja perdido entre o Workfront Planning e o Workfront.

Para obter mais informações sobre Colaboradores de IA pré-criados, consulte [Configurar Colaboradores de IA pré-criados](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacote</td> 
   <td><p>Qualquer pacote de fluxo de trabalho e qualquer pacote de planejamento</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licença</td> 
   <td><p>[!UICONTROL Padrão]</p></td> 
  </tr> 
  <tr> 
   <td>Configurações de nível de acesso</td> 
   <td><p>Você deve ser um [!UICONTROL Administrador do Sistema] ou um Administrador de Grupo para habilitar o Context Summarizer.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Pré-requisitos

* O Context Summarizer deve ser ativado antes de ser usado.

  Para obter instruções, consulte [Conectar registros](/help/quicksilver/planning/records/connect-records.md)
* Um objeto do Workfront deve estar conectado a um registro do Workfront Planning para que o Context Summarizer possa atualizar esse objeto com alterações no registro.
* Sua organização deve ter o Adobe CX Coworker habilitado. Para obter mais informações, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Você deve ter créditos de CX Enterprise Coworker suficientes para executar as operações usadas pelo Context Summarizer.

## Ativar o Context Summarizer

Para ativar o Context Summarizer:

{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. Na página **Adicionar Colaborador**, na área **Pronto para usar**, ative a opção **Summarizer de Contexto**.

Para obter mais informações sobre a página Adicionar Colaborador, consulte [Configurar um colaborador no ambiente de Visualização](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Usar o Context Summarizer

{{step1-to-planning}}

1. Clique no espaço de trabalho cujos registros você deseja conectar.

   O espaço de trabalho é aberto e os tipos de registro são exibidos como cartões.
1. Clique no cartão de um tipo de registro para abrir a página do tipo de registro.
1. Clique na caixa de seleção ao lado do registro que deseja resumir.
1. Clique em **Resumir atualizações** na barra azul na parte inferior da tela.

O resumo, incluindo todas as alterações feitas desde o último resumo, é exibido na área Atualizações do objeto do Workfront.
