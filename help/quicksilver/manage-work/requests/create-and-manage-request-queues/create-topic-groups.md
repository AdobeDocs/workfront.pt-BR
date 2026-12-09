---
product-area: requests
navigation-topic: create-and-manage-request-queues
title: Criar grupos de tópicos
description: Grupos de Tópicos estão associados a Filas de solicitações. Eles permitem criar camadas das Filas de solicitações em várias categorias, dependendo da natureza das solicitações.
author: Alina
feature: Work Management, Requests
topic: Collaboration
role: User, Admin
exl-id: 7c5959f4-f33f-4f5e-b031-748dbe1a24a5
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/7odH8kf-VPRXoOVlMEiX3dWFLTsDDuy-f4TJgHAUsk8
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '514'
ht-degree: 9%
---
# Criar grupos de tópicos

<!-- Audited: 2/2024 -->

Grupos de Tópicos estão associados a Filas de solicitações. Você pode criar camadas das Filas de solicitações em várias categorias, dependendo da natureza das solicitações usando grupos de tópicos.

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront</td> 
   <td> <p>Qualquer </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p role="rowheader">Licença do Adobe Workfront</p> </td> 
   <td>   
      <p>Padrão</p>
      <p>Plano</p>
 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurações de nível de acesso</td> 
   <td> <p>Editar acesso a projetos</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Permissões de objeto</td> 
   <td> <p> Gerenciar permissões do projeto</p> </td> 
  </tr> 
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Visão Geral de Grupos de Tópicos

Por exemplo, se você tiver uma Fila de solicitações para solicitações de marketing, poderá ter um Grupo de tópicos &quot;Campanha do dia das mães&quot;, com um Grupo de tópicos de segundo nível de &quot;Mídia digital&quot; e um Grupo de tópicos de segundo nível adicional de &quot;Mídia impressa&quot;. Em seguida, você pode ter vários Tópicos de fila dentro de cada Grupo de tópicos. Por exemplo, &quot;Anúncio de banner&quot; e &quot;Blog&quot; podem ser tópicos da fila do grupo de tópicos &quot;Mídia digital&quot;.

Para obter mais informações sobre como criar Filas de solicitações, consulte [Criar uma fila de solicitações](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

Considere o seguinte ao trabalhar com grupos de tópicos:

* Você pode criar até 10 camadas de Grupos de tópicos em uma Fila de solicitações.
* Não há limite para o número de Tópicos da Fila que podem ser associados a um grupo de tópicos.
* Grupos de tópicos são um objeto reportável.
* Não é possível mover grupos de tópicos de um projeto para outro.

## Criar grupos de tópicos

Recomendamos que você crie Grupos de Tópicos antes de criar um Tópico da Fila. No entanto, um Grupo de tópicos pode ser criado no Construtor de tópicos da fila. Para obter mais informações sobre como criar Tópicos da Fila, consulte [Criar Tópicos da Fila](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md).

Para criar um Grupo de Tópicos:

1. Vá para o projeto publicado como uma Fila de solicitação de ajuda.\
   Para obter mais informações sobre como publicar um projeto como uma Fila de solicitação de ajuda, consulte [Criar uma Fila de solicitação](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

1. Clique em **Grupos de Tópicos** no painel esquerdo.
1. Clique em **Novo grupo de tópicos**.

   A caixa **Novo Grupo de Tópicos** é aberta.

   <!--   ![New topic group box](assets/new-topic-group-box-nwe-350x306.png) -->

1. Especifique as seguintes informações:

   * **Nome**: o nome está visível para usuários que enviam solicitações para esta fila de solicitações.
   * **Descrição**: a descrição é exibida quando os usuários selecionam o grupo de tópicos no processo de envio de uma nova solicitação.
   * **Adicionar ao Grupo de Tópicos**: Você pode adicionar o novo Grupo de Tópicos a um Grupo de Tópicos existente ou pode adicioná-lo diretamente ao projeto publicado como uma Fila de Solicitação de Ajuda.

1. Clique em **Salvar**.\
   Isso cria um novo Grupo de Tópicos na sua Fila de solicitações. Agora é possível selecionar categorias adicionais no primeiro menu suspenso em uma Fila de solicitações.\
   Para obter mais informações sobre o envio de solicitações, consulte [Criar e enviar solicitações do Adobe Workfront](../../../manage-work/requests/create-requests/create-submit-requests.md).

1. Para editar um Grupo de Tópicos existente, marque a caixa de seleção ao lado de Grupo de Tópicos na lista Grupos de Tópicos, clique em **Editar** na barra de ações na parte inferior da tela e edite os detalhes na janela que é aberta. Clique em **Salvar** para salvar as alterações.

1. (Opcional) Clique em **Exportar** no canto superior direito de uma lista de grupos de tópicos para exportar a lista para os seguintes tipos de arquivos:

   * CSV
   * XLSX
