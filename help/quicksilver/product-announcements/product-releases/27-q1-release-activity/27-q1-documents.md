---
title: Aprimoramentos nos documentos do primeiro trimestre de 2027
description: Aprimoramentos nos documentos do primeiro trimestre de 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: ff4e9e992a9f0cb216bc788a5811e7a34fb51f1b
workflow-type: tm+mt
source-wordcount: '624'
ht-degree: 1%
---

# Aprimoramentos nos documentos do primeiro trimestre de 2027

Esta página descreve as melhorias de Documentos feitas com a versão do Primeiro trimestre de 2027 para o ambiente de Pré-visualização. Essas melhorias serão disponibilizadas no ambiente de produção, conforme indicado.

Para obter uma lista de todas as alterações disponíveis neste momento no ciclo de lançamento do Primeiro trimestre de 2027, consulte [Visão geral da versão do Primeiro trimestre de 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Delegar aprovações de documento unificado

>[!NOTE]
>
>Visualização: 3 de dezembro de 2026
>Versão rápida de produção: 17 de dezembro de 2026
>Produção para todos: 21 de janeiro de 2027

Agora você pode delegar as aprovações dos documentos unificados a outro usuário, que pode aprovar, rejeitar ou marcar as revisões como concluídas em seu nome durante o período de delegação. As decisões delegadas mostram ambos os nomes no fluxo de trabalho de aprovação, portanto, fica claro quem tomou cada decisão.

As aprovações de documentos e provas herdadas permanecem sem suporte.

Para obter mais informações, consulte [Delegar solicitação de aprovação](/help/quicksilver/review-and-approve-work/manage-approvals/delegate-approval-requests.md).

## Avalie cenários do Workfront Fusion para o armazenamento em nuvem do Adobe e revisão e aprovação unificadas

>[!NOTE]
>
>Esta é uma ferramenta de avaliação de migração de autoatendimento. Ela não é uma funcionalidade lançada do Workfront e não altera o Workfront nem seus cenários.


Agora você pode usar a habilidade de avaliação de migração do Fusion para descobrir quais dos seus cenários do Workfront Fusion precisam de atualizações antes de migrar para uma versão do Workfront compatível com o armazenamento em nuvem do Adobe e com a revisão e aprovação unificadas.

A habilidade é executada em uma plataforma de IA compatível, como Claude, ChatGPT ou Copilot, e lê seus cenários por meio do servidor MCP do Adobe Workfront Fusion. Para cada cenário afetado, explica o que precisa ser alterado e o que fazer a seguir.

Importante: a habilidade é uma ferramenta de migração e não altera o Workfront ou seus cenários.

Para obter mais informações, consulte [Atualizar cenários do Workfront Fusion para revisão e aprovação unificadas](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/fusion-remediation-for-unified-approvals.md).

## Novos recursos no Adobe Cloud Drive v1.2.0

>[!NOTE]
>
>Visualização: 25 de novembro de 2026
>Versão rápida de produção: 25 de novembro de 2026
>Produção para todos: 25 de novembro de 2026
>[!BADGE Versão simultânea]{type=Neutral}
>[!BADGE Fluxo de trabalho Ultimate]{type=Informative}

O Adobe Cloud Drive v1.2.0 apresenta novas maneiras de fazer upload de arquivos, gerenciar a sincronização e trabalhar com o conteúdo em nuvem:

* **Carregar para a Nuvem (Carregamento Direto):** Clique com o botão direito do mouse em um arquivo no Localizador ou no Explorador de Arquivos para carregá-lo diretamente para um projeto no Adobe Cloud Storage, sem primeiro copiá-lo para a pasta da Unidade de Nuvem da Adobe. Monitore o progresso na seção Upload direto da Atividade de sincronização.
* **Pausar e retomar a sincronização:** pausar o Adobe Cloud Drive em uma conexão lenta ou limitada e retomar quando estiver pronto.
* **Histórico de Versões:** Procure versões de nuvem salvas de um arquivo, edite nomes e descrições de versões e reverta para uma versão anterior.
* **Gerenciar Armazenamento Local:** Monitore o uso do disco local, defina um limite de armazenamento e exiba arquivos marcados como Sempre neste dispositivo.
* **Atividade de Sincronização:** Examine carregamentos, downloads e alterações recentes e identifique itens que não puderam ser sincronizados.
* **Abrir no Workfront:** Abra o local do Workfront de um item diretamente do Localizador, do Explorador de Arquivos ou da Atividade de Sincronização.

Para obter mais informações, consulte [Usar a Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md) e [Solucionar Problemas da Adobe Cloud Drive](/help/quicksilver/documents/adobe-cloud-drive/troubleshoot-adobe-cloud-drive.md).

<!--

## Consistent review and approval buttons across documents

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Review and approval buttons now look and work the same everywhere you review documents: My approvals widget in Home, Document summary panel, the Document Details page, and the document preview page.

In addition to a new look and feel, some buttons have new names:

| Previous name | New name |
| --- | --- |
| Open proof | Open viewer |
| Review and approve | Make decision |
| Complete my review | Complete review |
| Open in Frame.io | Open viewer |

For more information, see [Review and approve documents](/help/quicksilver/documents/review-and-approve-documents.md).

-->

<!--

## Turn the Approved with changes decision on or off

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

If your organization uses Adobe cloud storage, System Administrators can now turn the "Approved with changes" decision on or off for document approvals. When it's on, reviewers see three decisions (Approved, Approved with changes, and Needs Work) in both the Workfront approval interface and the Frame.io viewer. When it's off, reviewers see only Approved and Needs Work.

The setting lives on the Approval Settings page in Setup, and a live preview on that page shows exactly which decisions reviewers currently see.

For more information, see [Configure the Approved with changes decision](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/configure-approved-with-changes.md).

-->

## Configurar notificações por email de revisão e aprovação unificadas


>[!NOTE]
>
>Visualização: 5 de novembro de 2026
>Versão rápida de produção: 12 de novembro de 2026
>Produção para todos: 21 de janeiro de 2027

Agora você pode configurar notificações por email unificadas para revisão e aprovação. O Workfront sempre enviou esses emails, mas até agora você não podia configurá-los. Agora há 18 notificações agrupadas como Aprovações unificadas e ativas por padrão. Os administradores do Workfront podem ativá-los ou desativá-los para qualquer pessoa na Configuração e os usuários podem gerenciá-los em seus perfis.

Como parte dessa atualização, as linhas de assunto do email para essas notificações estão mudando ligeiramente. As linhas de assunto agora apresentam o resultado, como &quot;Sua aprovação é necessária em {Document}.&quot; As notificações sobre o resultado geral de uma aprovação começam com &quot;Decisão final&quot;: para que você possa diferenciá-las da decisão de um aprovador individual.

Para obter mais informações, consulte [Configurar notificações de eventos para todos no sistema](/help/quicksilver/administration-and-setup/manage-workfront/emails/configure-event-notifications-for-everyone-in-the-system.md).
