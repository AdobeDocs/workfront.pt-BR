---
user-type: administrator
product-area: system-administration;setup
title: Comparador de versão
description: Saiba como o Comparador de versões, um Colaborador de IA pré-criado, compara a versão mais recente de um documento com a versão anterior e comenta com um resumo das alterações.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 7%
---
# Comparador de versão

<div class="preview">As informações nesta página se referem a funcionalidades ainda não disponíveis no geral. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes.</div>

O Comparador de versões é um colaborador de IA pré-criado que compara duas versões de um documento para que as equipes de projeto possam mover o conteúdo mais rapidamente, em vez de detectar diferenças manualmente. Ele compara a versão mais recente do documento com a versão anterior e comenta com um resumo das alterações.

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
   <td><p>Você precisa ser um [!UICONTROL Administrador do Sistema] ou um Administrador de Grupo para configurar o Comparador de Versões.</p><p>Nenhum nível de acesso específico é necessário para usar o Comparador de versões.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Pré-requisitos

* O Version Comparer deve ser ativado por um administrador do Workfront antes de ser usado.
* Sua organização deve usar a nova experiência Documentos. Para obter mais informações, consulte [visão geral do armazenamento na nuvem do Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Sua organização deve ter o Adobe CX Coworker habilitado. Para obter mais informações, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Você deve ter créditos suficientes do CX Enterprise Coworker para executar as operações usadas pelo Comparador de versões.

## Configurar o comparador de versão

**Requisito:** o documento deve ter mais de uma versão.

Para ativar o Comparador de Versões:

{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. Na página **Adicionar Colaborador**, na área **Pronto para usar**, ative o botão de alternância **Comparador de Versões**.

Para obter mais informações sobre a página Adicionar Colaborador, consulte [Configurar um colaborador no ambiente de Visualização](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Usar o Comparador de Versões

Para comparar versões de um documento:

1. Em uma lista de documentos, selecione o documento cujas versões você deseja comparar.
1. Na barra azul na parte inferior da tela, clique em **Comparar versões**.

   >[!NOTE]
   >
   >Talvez seja necessário clicar no ícone **Mais** (três pontos) na barra para ver a opção **Comparar versões**.

O Comparador de Versões comenta na área **Atualizações** com um breve resumo do que foi alterado.
