---
title: Visão Geral das Limitações de Objetos do Adobe Workfront Planning
description: O Adobe Workfront Planning tem limites para a quantidade de objetos que você pode criar em sua instância. Limites de objeto estão em vigor para melhorar o desempenho do produto e aprimorar sua experiência com o Workfront Planning.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 2a640cd5-f4a8-4ff3-81b6-32f85f6e4535
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/WmG-52JaTKD-0-bH2qKniwUBrpGyOKz5jJ3s9nwd12A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: fa658b5cb085e16da5c92763a0b5d5dcc778ea13
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 4%
---
<!--keep the 30 connection limit in yellow till Jan 2026-->

# Visão geral das limitações de objetos do Planejamento do Adobe Workfront

<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que habilitaram lançamentos rápidos.</span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}


O Adobe Workfront Planning tem limites para a quantidade de objetos que você pode criar em sua instância. Limites de objeto estão em vigor para melhorar o desempenho do produto e aprimorar sua experiência com o Workfront Planning.

A tabela a seguir mostra os limites para quantos objetos você pode criar no Workfront Planning. As limitações estão sujeitas a alterações.

| objeto do Adobe Workfront Planning | Limite |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
| Número de espaços de trabalho para uma instância do Workfront | Ilimitado* |
| Número de seções para um espaço de trabalho | 50 |
| Número de tipos de registro para um espaço de trabalho | 100 (isso inclui tipos de registro de todas as seções e aqueles que são criados ao usar um modelo de espaço de trabalho) |
| Número de registros de um tipo de registro na Produção | 25,000 |
| <span class="preview">Número de registros para um tipo de registro na Visualização</span> | <span class="preview">Planning Select: 25.000 <br> Planning Prime: 50.000 <br> Planning Ultimate: 100.000</span> |
| Número de registros de um espaço de trabalho | Planning Select: 25.000 <br> Planning Prime: 500.000 <br> Planning Ultimate: 1.000.000 |
| Número do total de registros para uma instância do Workfront Planning | Planning Select: 500.000 <br> Planning Prime: 2.000.000 <br> Planning Ultimate: Ilimitado |
| Número de campos para um tipo de registro ou taxonomia | 500 |
| Número de caracteres de um campo de texto de linha única | 1.000 caracteres |
| Número de caracteres para um campo de parágrafo | 10.000 caracteres |
| Número de campos de parágrafo para um tipo de registro | Campos de 20 parágrafos |
| Tamanho do arquivo que você pode usar para importar informações em uma tabela de tipo de registro | 1 MB |
| Tamanho do arquivo que você pode usar para importar informações em uma tabela de tipo de registro por meio da API | 1,5 MB |
| A velocidade com a qual as solicitações de API podem ser feitas | 200 solicitações por minuto |
| Número de visualizações que um usuário pode criar para um tipo de registro | 100 |
| Tamanho do CSV do arquivo do Excel que você pode importar para criar tipos de registro | 5 MB |
| Número de linhas que você pode importar em um arquivo CSV ou Excel para criar tipos de registro | 25.000 |
| Número de colunas que você pode importar em um arquivo CSV ou Excel para criar tipos de registro | 500 |
| Número de linhas que você pode importar em um arquivo CSV ou Excel usando o CX Enterprise Coworker para criar registros | mais de 10.000 |
| Número de campos de fórmula para um tipo de registro | 20 |
| Número de campos de conexão para um tipo de registro | 30 |
| Número de caracteres em uma expressão de campo de fórmula | 50.000 |
| Número de entidades (usuários, funções, equipes, empresas, grupos) com as quais você pode compartilhar um objeto do Planning | 100 |
| Número de registros que você pode compartilhar em massa de uma vez | 100 |
| Número de tipos de registro em uma hierarquia | 4 |
| Número de hierarquias em um espaço de trabalho | 5 |
| Número de registros de um tipo de registro pai conectados a um registro de um tipo de registro filho, dentro de uma hierarquia | 10 |
| Número de registros conectados a um registro em um tipo de conexão de seleção múltipla, sem uma hierarquia configurada entre os registros | 500 |
| <span class="preview">Número de campos de pesquisa por tipo de registro</span> | 40 |
| <span class="preview">Número de campos de pesquisa de texto longo por tipo de registro</span> | 5 |
| <span class="preview">Número de caracteres no valor de uma única célula de campo de pesquisa de texto longo (na exibição de tabela)</span> | 50.000 caracteres |
| <span class="preview">Número de espaços de trabalho para os quais um tipo de registro global pode ser importado </span> | 100 |
| <span class="preview">Número de campos que um tipo de registro global pode ter </span> | <span class="preview">500 no espaço de trabalho original primário <br> 100 campos locais em todos os outros espaços de trabalho secundários</span> |



*Recomendamos não ter muitos espaços de trabalho, pois eles podem se tornar difíceis de gerenciar e seus fluxos de trabalho podem estar muito fragmentados.

Para obter informações sobre preços e pacotes do Workfront Planning, entre em contato com seu gerente de conta.

<!--
****************KEEP THIS COMMENTED OUT:

**This functionality has been temporarily removed and it will be available at a later date.**********************
-->


<!--
OLD limitations (before GA:)

|       Adobe Workfront Planning  object                                                          |                                                        Limit                                                    |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
|     Number of Workspaces for one Workfront instance                                      |   1,000                                                                                                         |
|     Number of sections for one workspace                                      |   50                                                                                                         |
|     Number of Record Types for one workspace                                            |   1,000 (this includes record types from all sections and those that are created when using a workspace template)  |
|     Number of records for one record type                                               |   50,000                                                                                                        |
|     Number of fields for one record type or taxonomy                            |   500                                                                                                           |
|     Number of characters for a text field                                                               |   1,000 characters                                                                                              |
|     Size of file that you can paste in a record type table                    |   1MB                                                                                                           |
|     Size of file that you can import through the API for a record type table  |   1.5MB                                                                                                         |
|     The rate at which API requests can be made                                    |   200 requests per minute                                                                                       |
| Number of views one user can create for one record type | 100 |

-->
<!--| Size of CSV of Excel file you can import* | 5MB |-->

<!--
[!IMPORTANT]
>
>*This functionality has been temporarily removed and it will be available at a later date.
-->
