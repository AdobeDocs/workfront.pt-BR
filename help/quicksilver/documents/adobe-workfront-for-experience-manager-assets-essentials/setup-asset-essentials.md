---
product-area: documents;workfront-integrations
navigation-topic: adobe-workfront-for-experince-manager-asset-essentials
title: Configurar a integração do Experience Manager Assets Essentials
description: Conecte seu trabalho ao seu conteúdo no Experience Manager Assets Essentials.
author: Courtney
feature: Digital Content and Documents, Workfront Integrations and Apps
exl-id: abaa76e2-bbf1-47d0-8bdc-4e950df4f7ea
TQID: 'https://experienceleague.adobe.com/4ZNz4MKc5hvipk8bFpnPZIuWMrDLHjH-UdNiaJuY5WA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '689'
ht-degree: 5%
---
# Configurar a integração do Experience Manager Assets Essentials

Conecte seu trabalho ao seu conteúdo no Experience Manager Assets Essentials&#x200B;:

* Enviar ativos e metadados do Adobe Workfront para o Experience Manager Assets Essentials&#x200B;
* Vincule ativos do Experience Manager Assets Essentials aos seus projetos e tarefas na Workfront&#x200B;
* Facilitar workflows de controle de versão para ativos enviados para o Experience Manager Assets Essentials

>[!NOTE]
>
>Você também pode conectar vários repositórios Experience Manager Assets a um ambiente Workfront, ou vários ambientes Workfront a um repositório Experience Manager Assets em IDs de organização. Siga as instruções de configuração neste artigo para cada integração que você deseja configurar.<br>
>Essa funcionalidade não está disponível na nova área Documentos.

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table>
  <tr>
   <td><strong>Pacote do Adobe Workfront</strong>
   </td>
   <td>Qualquer
   </td>
  </tr>
  <tr>
   <td><strong>licenças do Adobe Workfront</strong>
   </td>
   <td>
   <p>Padrão</p>
   <p>Plano</p>
   </td>
  </tr>
  <tr>
   <td><strong>Produtos adicionais</strong>
   </td>
   <td>Você deve ter o Experience Manager Assets as a Cloud Service ou o Assets Essentials e deve ser adicionado ao produto como usuário.
   </td>
  </tr>
  <tr>
   <td><strong>Permissões do Experience Manager</strong>
   </td>
   <td>Você deve ter acesso de gravação à pasta de destino na integração do Experience Manager.
   </td>
  </tr>
  <tr>
   <td><strong>Configurações de nível de acesso</strong>
   </td>
   <td>Você deve ser um administrador do Workfront para configurar uma integração com o Experience Manager. Após a configuração, os usuários com uma licença Padrão ou Plano podem configurar pastas vinculadas em projetos individuais.
   </td>
  </tr>
</table>

Para obter mais detalhes sobre as informações contidas nesta tabela, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).



+++

## Configurar a integração

{{step-1-to-setup}}

1. Ícone **Documentos** ![documentos](assets/document-icon.png) do Select no painel esquerdo e selecione **Experience Manager Assets**.
1. Clique em **Adicionar integração com o Experience Manager**.

A caixa **Experience Manager Assets** é aberta.

1. Especifique o seguinte:

   <table>
   <tr>
      <td><strong>Nome</strong>
      </td>
      <td>Insira o nome que você deseja que os usuários vejam no botão Adicionar novo na área Documentos.
      </td>
   </tr>
   <tr>
      <td><strong>URL de Navegação</strong>
      </td>
      <td>O sistema preenche automaticamente o URL de navegação. Esse URL é usado para vincular à instância do Assets Essentials da sua organização a partir do menu principal para acesso rápido.
      </td>
   </tr>
   <tr>
      <td>
      <strong>Repositório do Experience Manager Assets</strong>
      </td>
      <td>
      O sistema preenche automaticamente o repositório do Experience Manager associado à ID da organização.
      </td>
   </tr>
   </table>

1. Clique em **Salvar** ou vá para a seção [Configurar metadados (opcional)](#set-up-metadata-optional) neste artigo.


## Configurar metadados (opcional)

Mapeie dados de objetos do Workfront para campos de mídia de ativos no Experience Manager Assets. Os metadados são mapeados quando um ativo é enviado por push do Workfront pela primeira vez.


### Pré-requisitos

Antes de começar, você deve

* Configure um esquema de metadados no Experience Manager Assets Essentials conforme explicado em [Configurar o mapeamento de metadados de ativos entre o Adobe Workfront e o Experience Manager Assets](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/assets/integrations/configure-asset-metadata-mapping).
* (Opcional) Configure campos de formulário personalizados no Workfront. O Workfront tem muitos campos personalizados internos que você pode usar. No entanto, você também pode criar seus próprios campos personalizados. Para obter mais informações, consulte [Criar um formulário personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Campos Workfront e Experience Manager Assets compatíveis

### Palavra-chave do AEM

Você pode mapear qualquer campo compatível com o Workfront para uma palavra-chave no Experience Manager Assets Essentials.

Para vincular um campo a uma palavra-chave, selecione `xcm:keywords` na lista suspensa de campos do Experience Manager Assets na área de mapeamento de metadados.

Para mapear vários campos de texto de linha única para palavras-chave, insira uma lista separada por vírgulas dos valores de palavra-chave no lado do Workfront do mapeamento de metadados e `xcm:keywords` no lado do Experience Manager Assets. Cada valor de campo mapeia para uma palavra-chave separada. Você pode usar um campo calculado para combinar vários campos do Workfront em um único campo de texto separado por vírgulas.

<!--
Look for essentials article
For more information on keywords in Experience Manager Assets, including how to create and manage keywords, see [Administering Tags]( https://experienceleague.adobe.com/docs/experience-manager-64/administering/contentmanagement/tags.html?lang=pt-BR).
-->


### Ativos

Os metadados são mapeados quando um ativo é enviado por push do Workfront pela primeira vez. Documentos com campos incorporados ou personalizados são mapeados automaticamente para os campos especificados na primeira vez que um ativo é enviado ao Experience Manager Assets Essentials.

1. Na coluna **Campo do Workfront**, escolha um campo interno ou personalizado do Workfront.

   >[!NOTE]
   >
   >Você pode mapear um único campo do Workfront para vários campos do Experience Manager Assets. Não é possível mapear vários campos do Workfront para um único campo do Experience Manager Assets.

1. No campo **Experience Manager**, escolha um campo do Experience Manager Assets.

   Para mapear um campo do Workfront para uma marca Experience Manager Assets, selecione `xcm:keywords`.

1. Repita as etapas 1 e 2 conforme necessário.
   ![habilitar metadados](assets/metadata-assets-essentials.png)
1. Clique em **Salvar** ou vá para a seção [Configurar pastas vinculadas (opcional)](#set-up-linked-folders-optional) neste artigo.


## Configurar pastas vinculadas (opcional)

{{setup-linked-folder}}
