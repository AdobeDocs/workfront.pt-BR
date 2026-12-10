---
product-area: projects
navigation-topic: update-work-items-and-view-updates
title: Resumir atualizações com o Assistente de IA
description: As Atualizações são de um objeto que inclui um botão que usa o AI Assistant para resumir as atualizações.
author: Becky
feature: Get Started with Workfront
exl-id: d0c26f90-a01b-4226-b6a0-647808f71e08
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/mn2wjOObMJ62DCpZNOEX3jvqPNA-kN7-vukY9E4-KHM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 9%
---
# Resumir atualizações com o Assistente de IA

O Assistente de IA do Workfront pode resumir o conteúdo do fluxo de atualização, permitindo que você entenda rapidamente os comentários e as discussões que ocorrem em torno de um objeto do Workfront.

Você pode usar o botão Resumir conteúdo para gerar um resumo ou pode inserir um prompt no Assistente do AI.


>[!IMPORTANT]
>
>A partir de setembro de 2026, o Assistente de IA está fazendo a transição para o CX Enterprise Coworker, uma interface conversacional para concluir o trabalho.
>Atualmente, o colaborador não está disponível para organizações de assistência médica, finanças ou alguns outros setores com dados confidenciais.
>
>O Assistente de IA está disponível para essas organizações, se elas aceitarem o contrato de IA antes do lançamento da CX Enterprise Coworker.
>
>O Assistente de IA não estará disponível após 15 de abril de 2027.
>
>Para obter informações sobre o Colaborador, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).


## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront</td> 
   <td><p>Qualquer pacote de fluxo de trabalho</p>
      </td>
  </tr> 
  <tr> 
   <td role="rowheader">Licença do Adobe Workfront</td> 
   <td><p>Padrão</p>
   </td>
  </tr>

<tr> 
   <td role="rowheader">Permissões de objeto</td> 
   <td><p>Exibir ou ter permissões mais altas para os objetos cujas atualizações você deseja exibir</p>
   </td>
  </tr>

</tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:
<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td><p>New: Any</p>
       <p>or</p>
       <p>Current: Not available</p></td>
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license</td> 
   <td><p>New: Standard</p>
       <p>or</p>
       <p>Current: Not available</p></td>
  </tr> 
 </tbody> 
</table>
-->

## Pré-requisitos

As configurações a seguir devem ter sido ativadas antes do lançamento do CX Coworker em setembro de 2026. As configurações abaixo não estão mais disponíveis. Se quiser ativá-los em sua organização, entre em contato com o representante de conta da Workfront:

* O administrador do Workfront deve ativar o Assistente de IA para sua organização.

  Para obter mais informações, consulte [Pré-requisitos do Assistente de IA](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant) no artigo Visão geral do Assistente de IA.
* O administrador do Workfront deve ativar o Assistente de IA no seu nível de acesso.

  Para obter mais informações, consulte [Habilitar ou desabilitar o Assistente de IA](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md).

## Resumir usando o botão Resumir comentários

>[!NOTE]
>
>A funcionalidade de resumo do Assistente de IA é diferente do painel Resumo.
>
>Para obter informações sobre o painel Resumo no Workfront, consulte [Resumo geral](/help/quicksilver/workfront-basics/the-new-workfront-experience/summary-overview.md).

1. Vá para o objeto cujas atualizações você deseja resumir.
1. Clique em **Atualizações** no painel esquerdo.
1. Clique no botão **Resumir comentários** na parte superior da área **Atualizações**.

   O Assistente de IA é aberto, com um prompt para resumir os últimos 7 dias de comentários no fluxo de atualização.

   O Assistente de IA pode levar alguns minutos para gerar o resumo, dependendo do tamanho ou da complexidade do objeto.

1. Exibir o resumo de IA no painel Assistente de IA.
1. (Opcional) Refine o prompt para garantir que ele forneça as informações necessárias.

   Por exemplo, você pode refinar o prompt Resumir conteúdo para resumir comentários dos últimos 14 dias, em vez dos últimos 7.

## Resumir um objeto no Assistente de IA

Para ver um resumo de um objeto:

1. Navegue até o objeto para o qual deseja ver um resumo.
1. Clique no ícone do **Assistente de IA** ![ícone do Assistente de IA](assets/ai-assistant-icon.png) próximo ao canto superior direito da tela.
1. No painel Assistente do AI, insira um prompt como:

   * Forneça um resumo em três frases
   * Resumir isso

   O Assistente de IA pode levar alguns minutos para gerar o resumo, dependendo do tamanho ou da complexidade do objeto.

1. Exibir o resumo de IA no painel Assistente de IA.
