---
title: Melhorias no gerenciamento financeiro do primeiro trimestre de 2027
description: Melhorias no gerenciamento financeiro do primeiro trimestre de 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 3%
---

# Melhorias no gerenciamento financeiro do primeiro trimestre de 2027

Esta página descreve os aprimoramentos do Financial Management feitos com a versão do Primeiro Trimestre de 2027 para o ambiente de Pré-visualização. Essas melhorias serão disponibilizadas no ambiente de produção, conforme indicado.

Para obter uma lista de todas as alterações disponíveis neste momento no ciclo de lançamento do Primeiro trimestre de 2027, consulte [Visão geral da versão do Primeiro trimestre de 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Funções de trabalho de data efetiva para usuários

>[!NOTE]
>
>Visualização: 3 de dezembro de 2026
>Versão rápida de produção: 17 de dezembro de 2026
>Produção para todos: 21 de janeiro de 2027

Agora você pode atribuir a um usuário diferentes funções de trabalho para diferentes períodos de tempo. Ao editar o perfil de um usuário, clique em **Definir funções por data**, selecione a Função principal e Outras funções, insira a porcentagem de alocação para cada função e selecione a data em que as funções se tornarão ativas. Você pode definir a data de início no futuro, visualizar as funções anteriores do usuário e remover a definição de data.

O Workfront usa as funções de trabalho que estão ativas na data do trabalho quando calcula as informações financeiras. Por exemplo, as horas que um usuário registrou enquanto era um Designer Junior são custeadas e cobradas na taxa do Designer Junior, mesmo depois que o usuário é promovido para o Designer Senior. Funções de trabalho com data efetiva são usadas em custo e receita reais, custo e receita planejados, planos de pessoal e custo por hora no Planejador de Recursos.

Uma taxa de custo ou taxa de faturamento definida diretamente no perfil do usuário ainda tem prioridade sobre uma taxa de função de trabalho.

Para obter mais informações, consulte [Editar perfil de usuário](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md) e [Visão geral da hierarquia de receita e custo](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md).

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## Desativar taxas de câmbio

>[!NOTE]
>
>Visualização: 3 de dezembro de 2026
>Versão rápida de produção: 17 de dezembro de 2026
>Produção para todos: 21 de janeiro de 2027

Os administradores do sistema agora podem desativar moedas da lista de taxas de câmbio.

Desativar uma moeda em vez de excluí-la permite que você a ative novamente mais tarde.

As moedas desativadas não são exibidas como opções de lista. Por exemplo, uma moeda desativada não pode ser definida como a moeda padrão em um projeto. Se um projeto for definido com essa moeda e taxa de câmbio antes da desativação, a moeda permanecerá no projeto.

Para obter informações, consulte [Configurar taxas de câmbio](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).
