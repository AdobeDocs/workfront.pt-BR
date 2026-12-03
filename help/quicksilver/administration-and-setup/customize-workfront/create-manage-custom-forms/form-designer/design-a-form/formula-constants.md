---
title: Criar e usar constantes de fórmula
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: Constantes de fórmula são expressões reutilizáveis definidas globalmente que podem ser referenciadas em campos calculados.
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 6%
---
# Criar e usar constantes de fórmula

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

Constantes de fórmula são expressões reutilizáveis definidas globalmente que podem ser referenciadas em campos calculados no Adobe Workfront.

Como um campo calculado, uma constante de fórmula tem três componentes:

* **Nome:** um identificador exclusivo que não pode ser alterado após a criação da constante.
* **Expression:** Uma expressão de fórmula válida.
* **Descrição:** (Opcional) A finalidade da constante de fórmula.

Ao contrário dos campos calculados, cujas expressões são definidas em um formulário personalizado específico, as constantes da fórmula são definidas globalmente. É possível reutilizar a mesma expressão em vários formulários personalizados sem duplicar a lógica de cálculo.

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Pacote do Adobe Workfront</td> 
   <td><p>Qualquer</p></td> 
  </tr> 
  <tr> 
   <td>Licença do Adobe Workfront</td> 
   <td><p>Padrão</p>
       <p>Plano</p></td>
  </tr> 
  <tr> 
   <td>Configurações de nível de acesso</td> 
   <td> <p>Acesso administrativo a formulários personalizados</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Criar uma constante de fórmula

{{step-1-to-setup}}

1. No painel esquerdo, clique em **Forms Personalizado** e depois em **Constantes de fórmula**.

   A página Constantes de fórmula exibe uma lista de constantes de fórmula existentes.

1. Clique em **Nova constante de fórmula**.
1. Informe um nome exclusivo para a constante de fórmula.

   Você não pode alterar o nome depois de salvar a constante de fórmula.
1. Insira uma expressão válida.
1. (Opcional) Insira uma descrição.
1. Clique em **Salvar**.

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**Exemplo:** a constante de fórmula a seguir calcula o número de dias entre a data de início planejada de um projeto e uma data de lançamento personalizada.
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">Nome</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">Expressão</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">Descrição</td><td>Calcula o número de dias entre a data de início planejada e a data de lançamento.</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>Esta expressão combina um campo nativo (`plannedStartDate`) com um campo personalizado (`releaseDate`).

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## Usar uma constante de fórmula em um campo calculado

1. Abra um formulário personalizado.
1. Select um campo calculado.
1. Clique em **Maximizar** para abrir o editor de cálculo.
1. Localize a seção **Constantes de fórmula** no lado direito do editor.
1. Clique na constante de fórmula para inseri-la na expressão ou insira sua referência diretamente no editor de expressão.

As referências de constante de fórmula usam a sintaxe `{CONST:constantName}`, semelhante às referências de campo personalizado, que usam a sintaxe `{DE:fieldName}`.

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**Exemplo:** Para fazer referência à constante de fórmula DaysUntilRelease, digite `{CONST:DaysUntilRelease}`.
>
>Você também pode combinar constantes de fórmula com outras funções, campos e operadores. Por exemplo, a seguinte expressão verifica se o número de dias até a liberação excede 30:
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

Para obter mais informações sobre campos calculados, consulte [Adicionar campos calculados a um formulário](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md).

## Usar campos nativos e personalizados em constantes de fórmula

Os campos calculados são associados aos tipos de objeto de seus formulários personalizados, portanto, suas expressões podem fazer referência somente a campos compatíveis com esses tipos de objeto. Por exemplo, você pode usar o campo nativo `{firstName}` em um campo calculado em um formulário personalizado do Usuário, mas não em um formulário personalizado do Projeto.

As constantes da fórmula não estão associadas a um tipo de objeto específico. Ao definir um, você pode fazer referência a qualquer campo nativo ou personalizado no sistema.

Restrições de tipo de objeto ainda se aplicam quando você usa uma constante de fórmula em uma expressão. Por exemplo, uma constante de fórmula chamada FullName tem esta expressão:

`CONCAT({firstName}, " ", {lastName})`

Você pode usar essa constante em um campo calculado em um formulário personalizado do usuário. Não é possível usá-lo em um formulário personalizado do Project, pois o tipo de objeto Project não oferece suporte aos campos referenciados.

Definir uma constante de fórmula globalmente não substitui restrições de tipo de objeto.

## Aninhar constantes da fórmula

Uma constante de fórmula pode fazer referência a outras constantes de fórmula. Isso permite dividir cálculos complexos em expressões menores e reutilizáveis.

>[!INFO]
>
>**Exemplo:** a constante de fórmula ReleaseDurationInWeeks faz referência à constante de fórmula DaysUntilRelease para calcular a duração em semanas.
>
>Nome: `ReleaseDurationInWeeks`
>
>Expressão: `{CONST:DaysUntilRelease} / 7`

## Editar uma constante de fórmula

Depois de criar uma constante de fórmula, você não pode alterar seu nome. Você pode atualizar sua expressão.

Quando você edita uma constante de fórmula, a caixa de diálogo de edição lista os formulários personalizados que fazem referência a ela em suas expressões de campo calculado.

Quando você salva as alterações, a caixa de seleção **Aplicar aos cálculos existentes** controla se os valores de campos calculados existentes serão recalculados com a expressão atualizada:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Selecionado</td> 
   <td>Depois de salvar, os cálculos são recalculados para todos os objetos existentes que têm os formulários personalizados afetados anexados.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Não selecionado</td> 
   <td>Os valores de campo calculados existentes não são alterados ao salvar. Os cálculos subsequentes usam a expressão atualizada.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## Limitações constantes da fórmula

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Exclusividade do nome</td> 
   <td>Cada constante de fórmula deve ter um nome exclusivo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Modificação de nome</td> 
   <td>Você não pode alterar nomes depois de criar a constante.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Constantes por expressão calculada</td> 
   <td>Máximo de 100.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Profundidade constante aninhada</td> 
   <td>Máximo de 10 níveis.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Compatibilidade de tipo de objeto</td> 
   <td>Todos os campos referenciados devem ser suportados pelo tipo de objeto no qual você usa a constante.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
