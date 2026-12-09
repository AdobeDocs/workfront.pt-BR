---
user-type: administrator
product-area: system-administration;projects
navigation-topic: configure-system-defaults
title: Converter portfólios herdados em armazenamento em nuvem do Adobe
description: Converta portfólios herdados existentes de armazenamento do Workfront para o armazenamento em nuvem do Adobe na área Preferências de armazenamento, em Preferências do sistema.
author: Courtney
feature: System Setup and Administration
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 473ca817dc86415a268b95428abe20f34539c8c9
workflow-type: tm+mt
source-wordcount: '357'
ht-degree: 9%
---
# Converter portfólios herdados em armazenamento em nuvem do Adobe

Como administrador do Workfront, você pode converter portfólios herdados do armazenamento Workfront em armazenamento em nuvem do Adobe na área Preferências de armazenamento, em Preferências do sistema. Depois que um portfólio é convertido, ele se comporta como qualquer outro portfólio de armazenamento em nuvem da Adobe.

Para obter mais informações sobre como os portfólios convertidos se comportam e como seus objetos filho são afetados, consulte [Portabilidade de objetos](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) em [O que há de diferente no armazenamento na nuvem do Adobe](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront</td> 
   <td><p>Qualquer pacote de fluxo de trabalho</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licença do Adobe Workfront</td> 
   <td><p>Padrão</p> <p>Plano</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurações de nível de acesso</td> 
   <td>Você deve ser um administrador do Workfront. </td> 
  </tr> 
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Antes de converter um portfólio

Antes de converter um portfólio de armazenamento Workfront herdado, considere o seguinte:

* A conversão afeta apenas o próprio portfólio. Os projetos e programas secundários que usam o armazenamento herdado do Workfront permanecem no armazenamento herdado.

  >[!NOTE]
  >
  >Um programa herdado secundário converte automaticamente para o Adobe Cloud Storage somente quando alguém adiciona manualmente um projeto do Adobe Cloud Storage a ele.
* Os documentos e as pastas de documentos no portfólio permanecem no armazenamento herdado do Workfront após a conversão.
* Após a conversão, não é possível adicionar projetos de armazenamento herdados do Workfront ao portfólio.

## Converter portfólios herdados em armazenamento em nuvem do Adobe

Para converter um ou mais portfólios de armazenamento herdados do Workfront em armazenamento em nuvem do Adobe:

{{step-1-to-setup}}

1. Select **System** na navegação à esquerda e selecione **Preferences**.

1. Role para baixo até a seção **Preferências de Armazenamento**.

1. No campo **Portfólios do Select a serem convertidos para o Adobe Cloud Storage**, selecione um ou mais portfólios herdados do Workfront Storage.

1. Clique em **Salvar**.

   Uma mensagem de confirmação é exibida descrevendo o que acontece quando um portfólio é convertido:

   * Não é mais possível mover projetos de armazenamento herdados do Workfront para o portfólio.
   * Todos os novos projetos criados no portfólio usam o Adobe Cloud Storage.
   * O Frame.io é o visualizador de documentos nos projetos de armazenamento em nuvem do Adobe do portfólio.
   * Os projetos secundários que usam o armazenamento Workfront herdado permanecem no armazenamento herdado.
   * Os programas secundários permanecem no armazenamento herdado.

1. Clique em **Converter** para confirmar.

   Os portfólios selecionados são convertidos para o Adobe Cloud Storage.
