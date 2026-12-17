---
title: Aprimoramentos do administrador no primeiro trimestre de 2027
description: Aprimoramentos do administrador no primeiro trimestre de 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 2%
---

# Aprimoramentos do administrador no primeiro trimestre de 2027

Esta página descreve as melhorias de Administrador feitas com a versão do Primeiro trimestre de 2027 no ambiente de Pré-visualização. Essas melhorias serão disponibilizadas no ambiente de produção, conforme indicado.

Para obter uma lista de todas as alterações disponíveis neste momento no ciclo de lançamento do Primeiro trimestre de 2027, consulte [Visão geral da versão do Primeiro trimestre de 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Nova preferência de sistema para aplicar lógica de exibição avançada em edições em massa

>[!NOTE]
>
>Visualização: 3 de dezembro de 2026
>Versão rápida de produção: 17 de dezembro de 2026
>Produção para todos: 21 de janeiro de 2027
>[!BADGE Fluxo de trabalho Prime ou superior]{type=Informative}

Agora é possível configurar se a lógica de exibição avançada funcionará ao editar objetos em massa, usando uma nova configuração nas preferências do sistema.

Quando **Habilitar lógica de exibição avançada na edição em massa** é selecionado, a lógica de exibição avançada é avaliada e aplicada durante a edição em massa de objetos. A visibilidade e o comportamento dos campos são controlados dinamicamente com base nas regras e condições configuradas.

Quando a opção não está selecionada, a lógica não é aplicada aos campos em objetos selecionados em massa.

No momento, a opção é apenas para lógica de exibição avançada e não para outros tipos de lógica.

Para obter mais informações, consulte [Configurar preferências do sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md) e [Adicionar regras de lógica a formulários e campos personalizados](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Converter lógica de exibição básica em lógica de exibição avançada

>[!NOTE]
>
>Visualização: 3 de dezembro de 2026
>Versão rápida de produção: 17 de dezembro de 2026
>Produção para todos: 21 de janeiro de 2027
>[!BADGE Fluxo de trabalho Prime ou superior]{type=Informative}

Quando você tem a lógica de exibição básica aplicada a um campo em um formulário personalizado e ativa a opção de lógica avançada, a lógica básica existente é convertida automaticamente em uma fórmula de lógica de exibição avançada. Não é necessário recriar a lógica.

Para obter mais informações, consulte [Adicionar regras de lógica a formulários e campos personalizados](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Adicionar aplicativos personalizados como páginas fixadas em modelos de layout

>[!NOTE]
>
>Visualização: 3 de dezembro de 2026
>Versão rápida de produção: 17 de dezembro de 2026
>Produção para todos: 21 de janeiro de 2027

Atualmente, os usuários do sistema têm a capacidade de ir para um aplicativo personalizado no Workfront e configurá-lo como uma página pessoal fixa. Esse aprimoramento permite que os administradores adicionem um aplicativo personalizado como uma página fixada em um modelo de layout.

Os aplicativos personalizados devem ser criados separadamente antes de se tornarem disponíveis como opções de página fixa no modelo de layout.

Para obter mais informações, consulte [Personalizar páginas fixadas usando um modelo de layout](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md) e [Criar aplicativos personalizados para o Workfront com o Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## Alterações nos trimestres personalizados

>[!NOTE]
>
>Visualização: 3 de dezembro de 2026
>Versão rápida de produção: 17 de dezembro de 2026
>Produção para todos: 21 de janeiro de 2027

A área Trimestres personalizados em Configuração foi renomeada para Datas e eventos.

Dependendo dos pacotes que sua empresa adquiriu, você pode experimentar o seguinte como administrador do sistema:

* Para clientes com um pacote do Workfront, a área Trimestres personalizados em Configuração foi renomeada para Datas e eventos. A funcionalidade nessa área não foi alterada para esses clientes.
* Para clientes com um pacote Workfront e Planning, além de renomear a área Trimestres personalizados como Datas e eventos, as três seções a seguir também foram adicionadas à nova área:
  * Trimestres personalizados
  * Feriados regionais
  * Eventos personalizados

Agora você pode configurar um calendário personalizado nas áreas adicionais que incluem feriados ou eventos personalizados. Feriados e eventos personalizados são exibidos nas exibições de linha do tempo e calendário no Workfront Planning. Elas não estão visíveis no Workfront.

Para obter mais informações, consulte [Configurar trimestres, datas e eventos personalizados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

## Constantes da fórmula

>[!NOTE]
>
>Visualização: 2 de dezembro de 2026
>Versão rápida de produção: a ser definida
>Produção para todos: a ser definida

Agora, os administradores podem criar constantes de fórmula: expressões reutilizáveis definidas globalmente que podem ser referenciadas em campos calculados. Defina uma expressão uma vez em **Configuração** > **Forms Personalizado** > **Constantes de fórmula** e faça referência a ela com a sintaxe {CONST:constantName} em campos calculados em vários formulários personalizados sem duplicar a lógica de cálculo. As constantes da fórmula também podem fazer referência a outras constantes da fórmula.

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## Atualização de interface para perfis de planilha de horas e listas de tipos de horas

>[!NOTE]
>
>Visualização: 19 de novembro de 2026
>Versão rápida de produção: 19 de novembro de 2026
>Produção para todos: 19 de novembro de 2026
>[!BADGE Fora do cronograma]{type=Neutral}

Atualizamos a aparência das listas de Perfis de Planilha de Horas e Tipos de Horas na seção Configuração e as convertemos em listas aprimoradas.

Para obter informações, consulte [Usar listas aprimoradas](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

## Promoção do ambiente disponível para o Workfront Planning

>[!NOTE]
>
>Lançamento rápido de produção e sandboxes: 12 de novembro de 2026
>Produção, visualização, sandboxes para todos: 17 de dezembro de 2026
>[!BADGE Fora do cronograma]{type=Neutral}

>[!NOTE]
>
>A Promoção de Ambiente do Workfront Planning está disponível somente para clientes que compraram um pacote do Workfront Planning além de um pacote do Workflow. Não está disponível para clientes que compraram o Workfront Planning como um produto independente.

Agora, os administradores do Workfront podem promover espaços de trabalho do Workfront Planning e seus objetos de um ambiente para outro, de modo que não seja mais necessário recriar as configurações manualmente. Isso economiza tempo e reduz os erros que vêm com a configuração manual.

Registros, automações e campos que não pertencem aos espaços de trabalho exportados não podem ser promovidos.

Esse recurso exige pacotes do Prime ou do Ultimate Workflow and Planning, uma licença Standard e acesso de administrador do Workfront.

Para obter informações, consulte [Usar Promoção de Ambiente para o Workfront Planning](/help/quicksilver/planning/general/planning-environment-promotion.md).

## Permissões para remover um formulário personalizado anexado

>[!NOTE]
>
>Visualização: 29 de outubro de 2026
>Versão rápida de produção: 12 de novembro de 2026
>Produção para todos: 21 de janeiro de 2027

Ao compartilhar um formulário personalizado, agora é possível definir permissões para usuários com acesso de Gerenciamento ao formulário para remover o formulário dos objetos aos quais ele está anexado.

Para obter mais informações, consulte [Compartilhar um formulário personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md).

## Marcar um campo personalizado como um campo em destaque

>[!NOTE]
>
>Visualização: 29 de outubro de 2026
>Versão rápida de produção: 17 de dezembro de 2026
>Produção para todos: 21 de janeiro de 2027

Agora é possível marcar um campo personalizado como um campo em destaque, na lista de campos ou no designer de formulário personalizado. Quando você trabalha em determinadas listas e relatórios (como listas de projetos, tarefas e problemas) e cria filtros, visualizações e agrupamentos, esses campos aparecem na parte superior da lista de campos disponíveis na seção **Campos de destaque**.

Os campos marcados como em destaque também aparecem na parte superior da biblioteca de campos no designer de formulário.

Para obter mais informações, consulte [Criar um formulário personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Valores verificados em campos personalizados ao alterar o formato

>[!NOTE]
>
>Visualização: 29 de outubro de 2026
>Versão rápida de produção: 12 de novembro de 2026
>Produção para todos: 21 de janeiro de 2027

O sistema agora verifica se há valores incompatíveis ao alterar um formato de campo personalizado Texto existente para Número ou Moeda.

Se os valores existentes para o campo forem numéricos, o sistema simplesmente atualizará o formato do campo. No entanto, se qualquer um dos valores existentes for não numérico, o sistema mostrará uma mensagem de aviso de que valores incompatíveis serão apagados quando você salvar o campo.

Para obter mais informações, consulte [Criar um formulário personalizado](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Alterar histórico agora rastreia objetos do Canvas Dashboard

>[!NOTE]
>
>Visualização: 29 de outubro de 2026
>Versão rápida de produção: 29 de outubro de 2026
>Produção para todos: 29 de outubro de 2026
>[!BADGE Fora do cronograma]{type=Neutral}

O Histórico de alterações agora registra alterações nos Painéis da tela de desenho. Você pode ver quem criou, atualizou ou excluiu um painel ou relatório, quando o fez e o que mudou.

Para começar a rastrear as alterações no Painel da Tela, você deve configurar os objetos **Painel**, **Relatório** e **Configuração de Relatório** em Configuração > Controle de Alterações > Configuração.

Para obter mais informações, consulte [Exibir e gerenciar o histórico de alterações](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md).
