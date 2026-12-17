---
product-area: documents
navigation-topic: approvals
title: Gerenciar modelos de aprovação
description: Você pode editar, compartilhar e excluir modelos de aprovação após serem criados.
author: Courtney
feature: Work Management, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4ba3c56fa21597952e3b9a13afa373e51b659772
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 10%
---
# Gerenciar modelos de aprovação

Após criar um modelo de aprovação, você pode editá-lo, compartilhá-lo ou excluí-lo. Os administradores do sistema também podem editar, excluir e excluir qualquer modelo em massa na conta, independentemente de quem o criou ou compartilhou.

>[!IMPORTANT]
>
>O conteúdo deste artigo se refere à funcionalidade atualizada de aprovação de documentos, disponível somente para contas específicas. Para obter informações sobre processos de aprovação padrão, consulte os artigos listados em [Aprovações de trabalho](/help/quicksilver/review-and-approve-work/manage-approvals/manage-approvals.md).

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront</td> 
   <td><p>Qualquer pacote do Workfront para gerenciar aprovações usando o armazenamento herdado do Workfront</p>
<p>Qualquer pacote de fluxo de trabalho para gerenciar aprovações usando o Adobe Cloud Storage</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licença do Adobe Workfront</td> 
   <td> <p>Padrão</p> 
   <p>Plano</p>
   </td> 
  </tr> 
 </tbody> 
</table>

Para obter mais detalhes sobre as informações contidas nesta tabela, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Editar um modelo

Para editar um modelo:

1. No painel esquerdo, clique em **Revisar e aprovar** > **Modelos de Aprovação**.
1. Marque a caixa de seleção ao lado do modelo que você deseja editar. Uma barra é exibida na parte inferior da página.
1. Na barra, clique em **Editar**.
1. Atualize o modelo conforme necessário.
1. Clique em **Salvar**.

É possível editar os modelos criados. Os administradores do sistema podem editar qualquer modelo na conta, independentemente de quem o criou.

## Compartilhar um modelo

Por padrão, um modelo fica visível somente para você, o criador. Você pode compartilhá-lo com usuários específicos ou com todos em sua organização para que eles possam exibi-lo, editá-lo e usá-lo ao solicitar uma aprovação.

Para compartilhar um modelo:

1. No painel esquerdo, clique em **Revisar e aprovar** > **Modelos de Aprovação**.
1. Marque a caixa de seleção ao lado do modelo que você deseja compartilhar. Uma barra é exibida na parte inferior da página.
1. Na barra, clique em **Compartilhar**. A caixa de diálogo **Compartilhar modelo de aprovação** é aberta.
1. Clique na lista suspensa compartilhamento e selecione uma das seguintes opções:

   <table>
   <tr>
   <td><strong>Compartilhado com todos</strong></td>
   <td>Todos os usuários em sua organização podem exibir e usar o modelo.</td>
   </tr>
   <tr>
   <td><strong>Somente pessoas convidadas podem acessar</strong></td>
   <td>Somente você e os usuários adicionados podem exibir, editar e usar o modelo. Este é o padrão para novos modelos.</td>
   </tr>
   </table>

1. Se você selecionou **Somente pessoas convidadas podem acessar**, em **Conceder acesso ao modelo de aprovação**, use o campo **Pesquisar pessoas** para adicionar os usuários aos quais você deseja conceder acesso.
1. Clique em **Compartilhar**.

A coluna **Compartilhado com** na lista de Modelos de Aprovação mostra quem tem acesso a cada modelo. Você sempre está listado como o criador do modelo e não pode ser removido.

## Excluir um modelo

É possível excluir um modelo criado. Os administradores do sistema podem excluir ou excluir qualquer modelo em massa na conta, incluindo modelos criados por outros administradores do sistema, independentemente das configurações de compartilhamento.

Para excluir um ou mais modelos:

1. No painel esquerdo, clique em **Revisar e aprovar** > **Modelos de Aprovação**.
1. Marque a caixa de seleção ao lado de um ou mais modelos.
1. Na barra na parte inferior da página, clique em **Excluir** e confirme a exclusão.

>[!WARNING]
>
>A exclusão de um template é permanente. Se você for um Administrador do sistema, sua seleção pode incluir modelos que não possui. Revise a lista com cuidado antes de confirmar, especialmente ao excluir vários modelos de uma só vez.
