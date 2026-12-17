---
user-type: administrator
product-area: system-administration;setup
title: Gerenciador de metadados
description: Saiba como o Gerenciador de metadados, um Colaborador de IA pré-criado, sugere metadados de imagem pesquisáveis e os aplica após a aprovação do usuário.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 6%
---
# Gerenciador de metadados

<div class="preview">As informações nesta página se referem a funcionalidades ainda não disponíveis no geral. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes.</div>

O Gerenciador de metadados é um Colaborador de IA pré-criado que ajuda as equipes de marketing a encontrar, marcar e rotular documentos enquanto o trabalho está em andamento, em vez de posteriormente, no processo. Ele sugere metadados de imagem pesquisáveis e os aplica após a aprovação do usuário.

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
   <td><p>Você precisa ser um [!UICONTROL Administrador do Sistema] ou um Administrador de Grupo para configurar o Gerenciador de Metadados.</p><p>Nenhum nível de acesso específico é necessário para usar o Gerenciador de metadados.</p></td> 
  </tr> 
  </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Pré-requisitos

* O Gerenciador de metadados deve ser ativado por um administrador do Workfront antes de ser usado.
* Sua organização deve usar a nova experiência Documentos. Para obter mais informações, consulte [visão geral do armazenamento na nuvem do Adobe](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Sua organização deve ter o Adobe CX Coworker habilitado. Para obter mais informações, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Você deve ter créditos suficientes do CX Enterprise Coworker para executar as operações usadas pelo Gerenciador de metadados.

## Configurar o Gerenciador de metadados

Para ativar o Gerenciador de metadados:

{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. Na página **Adicionar Colaborador**, na área **Pronto para usar**, ative o **Gerenciador de Metadados**.

Para obter mais informações sobre a página Adicionar Colaborador, consulte [Configurar um colaborador no ambiente de Visualização](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Usar o Gerenciador de metadados

O Gerenciador de metadados está disponível ao fazer upload de um documento. Os usuários devem acioná-lo na barra de ferramentas.

Para gerar metadados:

1. Vá para a lista de documentos que contém os documentos para os quais deseja gerar metadados.
1. Clique em para selecionar cada documento para o qual deseja gerar metadados.
1. Na barra azul próxima à parte inferior da tela, clique em **Gerar metadados**.

   Os metadados são gerados para os documentos. O gerenciador de metadados anexa um formulário personalizado ao documento e adiciona uma atualização ao documento descrevendo os metadados que foram adicionados.

   Além disso, um comentário é postado na área Atualizações do objeto principal ao qual os documentos pertencem. Essa atualização lista links para os documentos afetados e marca o usuário que executou a geração de metadados.

1. Visualize os metadados publicados na atualização do documento.

1. Para ajustar ou refinar metadados, responda à atualização publicada no documento. O gerenciador de metadados executará ações com base em sua resposta.

