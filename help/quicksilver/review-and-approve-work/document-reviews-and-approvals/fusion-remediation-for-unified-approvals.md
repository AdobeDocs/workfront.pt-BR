---
product-area: documents
navigation-topic: approvals
title: Atualizar cenários do Workfront Fusion para revisão e aprovação unificadas
description: Inventarie, classifique e corrija cenários do Workfront Fusion criados na revisão herdada do Workfront, à medida que sua organização adota o armazenamento em nuvem da Adobe e a revisão e aprovação unificadas.
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 0%
---
# Atualizar cenários do Workfront Fusion para revisão e aprovação unificadas

Quando sua organização muda para o Adobe Cloud Storage, alguns cenários do Workfront Fusion precisam de atualizações para funcionar com projetos que usam o Adobe Cloud Storage. Cenários que usam o Workfront Proof, criam projetos ou trabalham com documentos são os mais susceptíveis de serem afetados. Os cenários que funcionam somente com projetos no armazenamento Workfront herdado continuam funcionando como atualmente.

A habilidade de avaliação da migração do Fusion lê seus cenários por meio do servidor MCP do Adobe Workfront Fusion e informa quais precisam de alterações e o que fazer em seguida. Você o usa em uma plataforma de agente de IA compatível, como Claude, ChatGPT ou Copilot.

Execute a avaliação antes que o administrador do Workfront ative o armazenamento em nuvem do Adobe para os grupos cujos projetos seus cenários usam. Isso dá tempo para atualizar primeiro os cenários afetados.

Para obter um resumo das alterações feitas quando sua organização muda para o Adobe Cloud Storage, consulte [Mover para o Workfront no Adobe Cloud Storage](/help/quicksilver/review-and-approve-work/workfront-storage.md).

## Pré-requisitos

Antes de usar a habilidade, você deve:

* Conecte o Fusion à sua plataforma de IA usando o servidor MCP do Adobe Workfront Fusion. Para obter informações, consulte [Configurar o servidor MCP do Adobe Workfront Fusion](https://experienceleague.adobe.com/pt-br/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server) na documentação do Workfront Fusion.
* Ter uma licença ativa do Adobe Workfront Fusion e acesso à organização do Fusion que deseja revisar.
* Ter uma função de usuário e funções de equipe do Fusion que concedem acesso aos cenários que você deseja revisar.
* Ter acesso a uma plataforma de agente de IA compatível com MCP que ofereça suporte a habilidades, como Claude, ChatGPT ou Copilot.

>[!IMPORTANT]
>
>A habilidade só lê os seus cenários. Ele não os cria, executa, atualiza ou exclui.


## Instalar a habilidade

Instale a habilidade uma vez em sua plataforma de IA Agent e, em seguida, inicie uma nova conversa para usá-la.

* **Claude**: carregue o arquivo de habilidades em Personalizar > Habilidades. Para obter mais informações, consulte [Usar habilidades em Claude](https://support.claude.com/en/articles/12512180-use-skills) na documentação do Claude.
* **ChatGPT**: carregar a habilidade em Plug-ins > Habilidades. Para obter mais informações, consulte [Habilidades no ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) na documentação do ChatGPT.
* **Copilot**: adicione a habilidade ao seu agente ou espaço de trabalho do Copilot. Para obter mais informações, consulte os seguintes artigos:
  * [Adicionar habilidades existentes ao seu agente](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) na documentação do Microsoft Copilot Studio
  * [Adicionando habilidades do agente para o GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) na documentação do GitHub Copilot

Para confirmar se a habilidade está instalada, peça ao agente para listar suas habilidades disponíveis.

## O que você pode fazer com a habilidade

Depois de instalar a habilidade, peça ao agente para revisar seus cenários em linguagem natural. Você pode usar a habilidade para:

* **Revise um único cenário.** Descubra se um cenário é afetado, por que e como corrigi-lo. Recomendamos começar com um cenário.
* **Revise todos os seus cenários.** Obtenha um resumo que agrupa seus cenários com a atenção necessária para que você possa planejar o trabalho.
* **Localizar cenários que usam o Workfront Proof.** Esses cenários são os mais propensos a precisarem de uma reconstrução.
* **Esvaziar as próximas etapas.** Para cada cenário afetado, a habilidade explica se deve ser atualizada, recriada ou substituída por um recurso nativo, como modelos de aprovação.
* **Verifique novos cenários à medida que os cria.** Analise os cenários que você criar no futuro para garantir que eles funcionarão com o armazenamento em nuvem da Adobe e com a análise e aprovação unificadas.

### Exemplo de prompts

* *Use a habilidade de avaliação da migração do Fusion para revisar meus cenários ativos e me informar quais deles precisam ser alterados antes de migrarmos para o armazenamento na nuvem da Adobe.*
* *Qual dos meus cenários usa o Workfront Proof?*
* *O que este cenário precisa antes de poder funcionar com projetos de armazenamento na nuvem da Adobe?*

Se você tiver acesso a mais de uma organização do Fusion, poderá alternar organizações durante a conversa. Peça ao agente para listar suas organizações e, em seguida, solicite que ele alterne para a que deseja revisar. Por exemplo: _Alterne para a organização de Operações de Marketing_.

Ao recriar um cenário, recomendamos usar o conector de Revisão unificada e aprovações do Adobe Workfront. Para obter mais informações, consulte os [módulos de Revisão Unificada e Aprovações do Adobe Workfront](https://experienceleague.adobe.com/pt-br/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules) na documentação do Workfront Fusion.

>[!NOTE]
>
>Às vezes, a habilidade não pode determinar as próximas etapas de um cenário. Quando isso acontecer, entre em contato com o Suporte ao cliente da Workfront. Informe-os de que você usou a habilidade de avaliação da migração do Fusion e inclua as descobertas da habilidade para esse cenário.

## Baixar a habilidade

[Baixar a habilidade de avaliação da migração do Fusion](assets/fusion-acs-ura-migration.zip)

## Artigos relacionados

* [Configurar o servidor MCP do Adobe Workfront Fusion](https://experienceleague.adobe.com/pt-br/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [Migrar para o Workfront no Adobe Cloud Storage](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [Visão geral unificada de revisão e aprovação](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [Introdução à revisão e aprovação unificadas](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
