---
product-area: documents
navigation-topic: create-proofs-within-workfront
title: Criar uma prova para um documento
description: Você pode gerar uma prova para um documento no momento em que estiver fazendo upload para o Workfront. Você também pode gerar uma prova para um documento já carregado no Adobe Workfront ou para uma nova versão de uma prova já no Workfront.
author: Courtney
feature: Digital Content and Documents
exl-id: 609e95fa-1fb3-4cc4-9ee8-403fd2f30e10
TQID: 'https://experienceleague.adobe.com/Pn0eWLEK9gi1eqztoZCg-aR9s7zm60M-SLkRudYGdnU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9405aecd5043a8e626e5999461c28f08f81ae249
workflow-type: tm+mt
source-wordcount: '651'
ht-degree: 10%
---
# Criar uma prova para um documento

<!-- Audited: 1/2024 -->

Você pode gerar uma prova para um documento no momento em que estiver fazendo upload para o Workfront.

Você também pode gerar uma prova para um documento já carregado no Adobe Workfront ou para uma nova versão de uma prova já no Workfront.

<!--
If a proof fails to generate after following the steps described in the following sections, see [Troubleshoot proof creation failures](../../../review-and-approve-work/proofing/tips-tricks-and-troubleshooting/troubleshooting-proof-creation-failures.md).
-->

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront</td> 
   <td> 
   <p>Qualquer </p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licença do Adobe Workfront</td> 
   <td> 
   <p>Padrão</p>
   <p>Trabalho ou Plano</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Perfil de Permissões de Prova </td> 
   <td>Gerente ou superior</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurações de nível de acesso</td> 
   <td> <p>Editar acesso a documentos</p> </td> 
  </tr> 
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Carregar um documento e criar uma prova

1. Vá para o projeto, tarefa ou problema em que deseja criar uma nova prova.
1. Clique na guia **Documentos**.
1. Clique no ícone Documentos ![Documentos](assets/document-icon.png) no painel esquerdo.
1. Clique em **Adicionar novo** e em **Prova** no menu exibido.

   >[!TIP]
   >
   >Você pode habilitar a configuração **Gerar provas automaticamente ao carregar documentos** no seu perfil de usuário para automatizar esse processo. Para obter mais informações, consulte [Configurar minhas configurações](../../../workfront-basics/manage-your-account-and-profile/configuring-your-user-profile/configure-my-settings.md). <br>
   >Essa configuração não funcionará se o documento for carregado para uma pasta vinculada ao Adobe Experience Manager Assets. Para obter mais informações, consulte [Criar prova de um ativo vinculado do Experience Manager Assets ou do Assets Essentials](/help/quicksilver/documents/adobe-workfront-for-experience-manager-assets-essentials/proof-linked-asset-aem.md).

1. Na página **Nova prova** exibida, você pode

   * [Criar uma prova avançada com um fluxo de trabalho Básico](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [Criar uma prova avançada com um fluxo de trabalho automatizado](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## Carregar um documento e criar uma nova versão de uma prova

1. Vá para o projeto, tarefa ou problema em que deseja criar uma nova versão de uma prova existente.
1. Clique na guia **Documentos**.
1. Select o documento ao qual você deseja adicionar uma nova versão.
1. Clique em **Adicionar novo** > **Versão** > **Prova**.
1. Na página **Nova versão da prova** exibida, você pode

   * [Criar uma prova avançada com um fluxo de trabalho Básico](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [Criar uma prova avançada com um fluxo de trabalho automatizado](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## Usar o arrastar e soltar para gerar uma prova simples para uma nova versão

Você pode arrastar e soltar um documento do seu sistema de arquivos (como a área de trabalho) para criar uma nova prova ou uma nova versão de uma prova existente. A prova contém as seguintes configurações, dependendo se você está criando uma nova prova ou uma nova versão:

* **Nova prova:** cria uma prova simples que é compartilhada apenas com você. Você poderá modificar as configurações de compartilhamento depois que a prova for criada conforme descrito em [Editar configurações de prova](../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md).

* **Nova versão da prova existente:** cria uma nova versão com as mesmas configurações de prova da versão anterior.

Para usar o arrastar e soltar a fim de gerar uma nova prova ou nova versão de prova:

1. Verifique se as provas estão configuradas para serem geradas automaticamente, conforme descrito em .
1. Continue com [Adicionar documentos ao Adobe Workfront a partir do seu sistema de arquivos](../../../documents/adding-documents-to-workfront/add-documents-from-file-system.md), o que explica o método de arrastar e soltar para adicionar documentos. 

## Criar uma prova para um documento existente

1. Vá para o projeto, tarefa ou problema em que deseja a prova e clique na seção **Documentos**.
1. Passe o mouse sobre o documento e clique no link **Criar prova**, que aparece abaixo do nome do documento.

   >[!NOTE]
   >
   >Se você tiver o **Gerar provas automaticamente ao carregar documentos** habilitado no seu perfil de usuário, o sistema criará automaticamente uma prova simples.

1. Escolha uma das seguintes opções:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Prova simples</td> 
      <td>Essa opção cria uma prova sem fluxo de trabalho anexado e aplica as configurações de prova padrão. Você pode atualizar as configurações de prova padrão ou adicionar um fluxo de trabalho depois de criar a prova. Para obter mais informações sobre configurações de prova, consulte <a href="../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md" class="MCXref xref">Editar configurações de prova</a>.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Prova avançada</td> 
      <td> <p>Essa opção permite configurar um fluxo de trabalho Básico ou Avançado e modificar configurações de prova para a prova criada. Para obter mais informações, consulte </p> 
       <ul> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md" class="MCXref xref">Criar uma prova avançada com um fluxo de trabalho Básico</a> </p> </li> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md" class="MCXref xref">Criar uma prova avançada com um fluxo de trabalho automatizado</a> </p> </li> 
       </ul> </td> 
     </tr> 
    </tbody> 
   </table>
