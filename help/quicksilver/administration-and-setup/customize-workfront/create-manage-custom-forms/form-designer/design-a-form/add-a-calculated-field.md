---
title: Adicionar campos calculados a um formulário
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: Você pode adicionar um campo personalizado calculado que use dados existentes para gerar novos dados quando o formulário personalizado for anexado a um objeto.
author: Lisa
feature: System Setup and Administration, Custom Forms
role: Admin
exl-id: 407aae49-4bc3-4364-a794-7e170a57a6d3
TQID: 'https://experienceleague.adobe.com/MkpKnVckztNvRWKb2rSDUzt8fnJMWIGKG4sYUmuefig'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '2841'
ht-degree: 9%
---
# Adicionar campos calculados a um formulário

{{preview-fast-release-general}}

<!-- Audited: 5/2025 -->

Você pode adicionar um campo personalizado calculado que use dados existentes para gerar novos dados quando o formulário personalizado for anexado a um objeto.

Um campo personalizado calculado pode conter:

* Uma referência simples a um único campo incorporado.

  >[!INFO]
  >
  >**Exemplo:** para calcular a receita gerada por projetos e tarefas, você pode criar um campo personalizado calculado que contenha o campo interno Receita real. Quando alguém anexa o formulário personalizado a um projeto ou tarefa, a receita do projeto ou tarefa é exibida no campo.

* Uma expressão que faz referência a um ou mais campos. Podem ser campos personalizados, outros campos personalizados calculados e campos incorporados.

  >[!INFO]
  >
  >**Exemplo:** para calcular o lucro gerado por projetos e tarefas, você pode criar um campo personalizado calculado chamado Lucro contendo uma expressão matemática que subtrai o custo da receita.
  >
  >Para fazer isso, você pode usar a expressão matemática SUB (subtrair) com os campos integrados Custo real e Receita real do Workfront.
  >
  >Nas etapas abaixo, é possível ver como criar uma expressão como esse exemplo.

>[!NOTE]
>
>As alterações em um campo direto acionam automaticamente uma atualização do valor do campo calculado. (Campos diretos são campos disponíveis no Workfront API Explorer ou campos personalizados em um formulário personalizado anexado a um objeto.) As alterações em uma referência ou fórmula exigem um recálculo manual dos valores do campo.

<span class="preview">Para reutilizar uma expressão em vários formulários personalizados, você pode fazer referência a uma constante de fórmula em seu cálculo. Para obter mais informações, consulte [Criar e usar constantes de fórmula](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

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

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Reutilizar um campo personalizado calculado existente em um formulário personalizado

Você pode usar o mesmo campo personalizado calculado em formulários personalizados que pertencem a objetos diferentes. Por exemplo, você pode usar o campo calculado Lucro criado para o formulário personalizado de projeto em um formulário personalizado de tarefa.

Ao usar um campo personalizado calculado existente, o cálculo não é transferido para o novo formulário. Você deve adicionar o cálculo novamente no mesmo campo no novo formulário personalizado.

Você também pode ter um cálculo diferente para o mesmo campo, no novo formulário. Manter o mesmo nome para o campo personalizado calculado garante a coesão e a consistência em sua convenção de nomenclatura.

>[!IMPORTANT]
>
>As alterações em expressões calculadas podem fazer com que o valor do campo em objetos fique desatualizado. Para garantir que o cálculo sempre esteja atualizado nesses campos, siga um destes procedimentos:
>
>* Depois de salvar um objeto com os dados editados em um formulário personalizado anexado, clique no ícone **Mais** ícone ![Mais ícone](assets/more-icon.png) na página principal do objeto e **Recalcular Expressões Personalizadas**.
>* Select a opção **Recalcular Expressões Personalizadas** ao editar objetos em massa.
>* Use a opção Atualizar cálculos anteriores ao editar um campo personalizado calculado em um formulário personalizado.

Para reutilizar um campo personalizado calculado existente:

{{step-1-to-setup}}

1. No painel esquerdo, clique em **Forms Personalizado** e depois em **Forms**.

1. Clique em **Novo formulário personalizado**.

1. Na caixa de diálogo **Novo Formulário Personalizado**, selecione a quais tipos de objeto você deseja anexar o formulário personalizado e clique em **Continuar**.
1. Na parte superior esquerda da tela, clique em **Biblioteca de campos**.

   ![Biblioteca de campos](assets/field-library.png)

1. Use a caixa de pesquisa ou expanda a seção **Calculado** para localizar o campo calculado necessário e, em seguida, arraste o campo onde deseja que ele apareça no formulário personalizado.

1. (Condicional) Clique em **Verificar se há conflitos** para revisar todos os objetos que podem ser afetados pela alteração da fórmula neste campo calculado.

   Se dois ou mais formulários contendo o mesmo campo calculado estiverem anexados a um objeto, as fórmulas devem ser idênticas em todos os formulários. Não é permitido editar a fórmula se a alteração puder causar um conflito.

1. (Opcional) Repita a etapa anterior para adicionar outros campos.

   >[!NOTE]
   >
   >Você pode adicionar até 500 campos e widgets em um único formulário personalizado. No entanto, a degradação do desempenho pode ocorrer quando houver mais de 100 em um formulário, dependendo da complexidade.
   >
   >
   >Exemplos de formulários complexos incluem os que utilizam parâmetros em cascata, campos de dados calculados personalizados e várias opções de valor em um único campo.

1. Para salvar as alterações, clique em **Aplicar** e acesse outra seção para continuar criando o formulário.

   ou

   Clique em **Salvar e Fechar**.

## Adicionar um novo campo calculado

>[!IMPORTANT]
>
>Antes de criar um novo campo personalizado calculado, identifique os campos existentes que deseja incluir para ter certeza de que os dados necessários para o cálculo estão presentes no Workfront.

{{step-1-to-setup}}

1. No painel esquerdo, clique em **Forms Personalizado** e depois em **Forms**.

1. Clique em **Novo formulário personalizado**.

1. Na caixa de diálogo **Novo Formulário Personalizado**, selecione a quais tipos de objeto você deseja anexar o formulário personalizado e clique em **Continuar**.

1. No lado esquerdo da tela, localize **Calculado** e arraste-o para uma seção da tela.

   ![Arraste o campo para a seção](assets/drag-field-to-section.png)

1. No lado direito da tela, configure as opções disponíveis para o tipo de campo personalizado que você está adicionando:

   <table style="table-layout:auto"> 
    <col> 
    </col> 
    <col> 
    </col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Rótulo</td> 
      <td>Digite um rótulo para o campo. É o que os usuários verão ao usar o formulário personalizado. O campo <b>Nome da API</b>, que é preenchido automaticamente, é referenciado pela Workfront nos relatórios.</td> 
     </tr> 
     <tr> 
      <td role="rowheader" id="instructions">Instruções</td> 
      <td> Por padrão, a fórmula criada para o campo é armazenada aqui. É possível adicionar texto para fornecer informações adicionais sobre o campo e a fórmula nele. Isso pode ser útil de duas maneiras: 
       <ul> 
      <li><p>Como um lembrete do que é a fórmula e como ela funciona. Isso é especialmente útil se você planeja usar esse campo personalizado calculado em vários formulários.</p> </li> 
      <li> <p>Como uma dica de ferramenta, os usuários podem ver quando passam o mouse sobre o campo. Você adiciona qualquer texto aqui que deseja que eles vejam na dica de ferramenta.</p> <p>Se não quiser que eles vejam a fórmula na dica de ferramenta, o que pode ser confuso para eles, você pode ocultá-la.</li> 
       </ul> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Formato</td> 
      <td> <p>O formato no qual você deseja que os resultados do campo sejam armazenados e exibidos.</p> <p>Se o campo for usado em cálculos matemáticos, sempre use o formato <strong>Número</strong> ou <strong>Moeda</strong>. Ao selecionar <strong>Número</strong> ou <strong>Moeda</strong>, o sistema trunca automaticamente os números que começam com 0.</p> 
      <p><b>IMPORTANTE</b>: antes de escolher um formato, considere o formato correto para o novo campo. O campo de formato não pode ser editado depois que o formulário personalizado é salvo. E selecionar o formato errado poderia afetar cálculos futuros e agregar valores em agrupamentos de relatórios e listas.</p>
      <p><strong>OBSERVAÇÃO</strong>: campos calculados com um formato <strong>Moeda</strong> não devem incluir aspas. (Por exemplo, use 800.00 e não "800.00".) O uso de aspas pode causar consequências inesperadas devido a nuances na formatação de idioma para tipos de moeda.</p></td>
     </tr>
     <tr>
      <td>Marcar como favorito</td>
      <td><span class="preview">Select essa opção faz com que o campo apareça como um campo Sugerido ao criar filtros, exibições e agrupamentos em listas e relatórios, e na parte superior da biblioteca de campos no designer de formulário.</span></td>
     </tr>
     <tr>
      <td>Ativo</td>
      <td><p>Essa opção está desabilitada por padrão.<p><p>Quando você define um campo como Inativo, ele é excluído de relatórios, filtros e visualizações, e não está mais disponível na biblioteca de campos dos formulários personalizados.</p></td>
     </tr>
     <tr>
      <td>Permissão automática</td>
      <td><p>Ative esta opção para permitir que as permissões financeiras venham automaticamente dos campos usados na fórmula. As definições de permissão são mostradas no campo Tipo de permissão financeira, abaixo.</p><p>O acesso é necessário para todos os campos na fórmula. Por exemplo, se um campo calculado usar dois campos, um com permissões de faturamento e outro com permissões de custo, o usuário deverá ter permissões para exibir ambos para ver o valor calculado.</p></td>
     </tr>
     <tr>
      <td>Tipo de permissão de finanças</td>
      <td><p>Quando o campo de permissão Automático está desativado, é possível selecionar o tipo de permissão financeira que os usuários devem ter antes de exibir ou editar esse campo personalizado. Qualquer formato é permitido para campos calculados. Os campos usados na fórmula determinam se este campo está ativo. Se o campo de permissão estiver em branco, os campos na fórmula não oferecerão suporte às permissões financeiras.</p>
      <ul>
      <li><p><strong>Nenhuma permissão necessária:</strong> todos os usuários podem ver este campo</p></li>
      <li><p><strong>Geral:</strong> os usuários devem ter permissões para editar ou exibir Finanças Gerais</p></li>
      <li><p><strong>Cobrança:</strong> Os usuários devem ter permissões para editar ou exibir taxas de cobrança</p></li>
      <li><p><strong>Custo:</strong> Os usuários devem ter permissões para editar ou exibir taxas de custo</p></li>
      </ul>
      <p>Para obter mais informações, consulte <a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/restrict-access-to-financial-data.md">Restringir o acesso aos dados financeiros em campos personalizados</a>.</p>
      </td>
     </tr>
    </tbody> 
   </table>

1. Na caixa **Cálculo**, comece a criar seu cálculo:
   1. Clique em **Maximizar** para abrir o Editor de Cálculo e criar seu cálculo.
      Um cálculo geralmente começa com uma expressão, seguida por parênteses contendo os campos que você deseja referenciar quando o formulário personalizado é anexado a um objeto.

      Cada campo deve estar entre chaves. Quando você começa a digitar o nome de um campo, o sistema faz sugestões e você pode selecionar uma para inseri-la no cálculo.

      +++ **Expanda para ver a sintaxe necessária em campos personalizados calculados**

      Cada campo deve usar a sintaxe explicada abaixo, com chaves ao redor de cada nome de campo. Quando você começa a digitar o nome de um campo, o sistema faz sugestões e você pode selecionar uma para inseri-la no cálculo. Se você inserir dados em um cálculo incorretamente, uma mensagem de aviso o alertará. Não é possível salvar o formulário, a menos que você edite o cálculo para que ele contenha campos válidos e uma expressão calculada válida.

      >[!NOTE]
      >
      >Atualmente, o sistema faz sugestões somente quando você começa a digitar o nome de um campo que deseja referenciar em um objeto ao qual o formulário personalizado será anexado. Os campos do objeto pai não são sugeridos.

      **Nomes de campo surround com chaves**

      * Se quiser que o cálculo faça referência a um campo incorporado, o nome do campo deverá estar entre chaves.

        Por exemplo: `{actualRevenue}`

        Os nomes de campos fazem distinção entre maiúsculas e minúsculas e devem aparecer no cálculo exatamente como aparecem no sistema Workfront.

        Navegue até o [Workfront API Explorer](https://developer.adobe.com/workfront/api-explorer/) para identificar os nomes de campo que podem ser usados em cálculos.

      * Se você quiser que o cálculo faça referência a um campo personalizado, o nome do campo deverá estar entre chaves e precedido por `DE:` entre colchetes.

        Por exemplo: `{DE:Profit}`

        O sistema lista todos os campos personalizados que você pode escolher ao digitar `DE:`.

        * Para que o cálculo faça referência a um campo que extrairá dados do objeto *pai* quando o formulário personalizado for anexado a um objeto, você deve preceder o nome do campo com o tipo de objeto do objeto pai, também entre chaves.

        Por exemplo, se o formulário personalizado estiver configurado para funcionar com tarefas e você quiser que o campo calcule a receita real do objeto pai quando o formulário for anexado a uma tarefa, será necessário indicar `Project` como o tipo de objeto do campo:

        `{project}.{actualRevenue}`

        Ou, se for um campo personalizado:

        `{project}.{DE:profit}`

        **Separar itens com pontos**

        Ao fazer referência a um objeto relacionado em um campo personalizado calculado, você deve separar nomes de objeto e atributos com pontos.

        Por exemplo, em um formulário personalizado do tipo tarefa, para exibir o nome do Proprietário do Portfolio em um campo personalizado calculado, você digitaria o seguinte:

        `{project}.{porfolio}.{owner}`

        Isso determinaria o seguinte: A partir do objeto do formulário personalizado (uma tarefa), você pode acessar o próximo objeto relacionado à tarefa (um projeto). A partir daí, você pode acessar o próximo objeto relacionado ao projeto (um portfólio) e, em seguida, fazer referência aos campos definidos para o objeto do portfólio (o proprietário)

        **Sintaxe de nome para fazer referência a um campo personalizado**

        Quando você faz referência a outro campo personalizado em um campo personalizado calculado, é necessário inserir o nome do campo como ele é exibido na interface do usuário do Workfront.

        Por exemplo, para fazer referência à opção selecionada em um campo personalizado rotulado como Patrocinador executivo, você digitaria o seguinte:

        `{DE:Executive sponsor}`

        >[!NOTE]
        >
        >A sintaxe de um campo de pesquisa interna é um pouco diferente de outros tipos de campos, pois é necessário adicionar `:name` no final.
        >
        >Por exemplo, para fazer referência à opção selecionada em um campo de pesquisa interno personalizado chamado &quot;Patrocinador executivo&quot;, você digitaria:
        >
        >`{DE:Executive sponsor}.{name}`
        >
        >No mesmo exemplo, usando um campo de digitação antecipada, você digitaria:
        >
        >`{DE:Executive sponsor:name}`


        **Campos personalizados calculados em formulários personalizados de vários objetos**

        Em um formulário personalizado de vários objetos, os tipos de objeto selecionados devem ser compatíveis com pelo menos um campo referenciado nos campos personalizados calculados do formulário. Campos não compatíveis com o objeto exibirão N/D no formulário.

        Para garantir que o campo calculado mostre um resultado correto para todos os tipos de objeto, você deve usar `$$OBJCODE` para definir um cálculo para cada tipo de objeto.

        >[!INFO]
        >
        >**Exemplo:**
        >
        >Em um formulário personalizado configurado para trabalhar com projetos, tarefas e problemas, você pode usar a seguinte fórmula para exibir o tipo de objeto:
        >
        >`IF($$OBJCODE="PROJ","This is a project",IF($$OBJCODE="TASK","This is a task","This is an issue"))`
        >
        >Em um projeto, o campo mostrará &quot;Isto é um projeto&quot;, em uma tarefa mostrará &quot;Isto é uma tarefa&quot; e em um problema dirá &quot;Isto é um problema&quot;.


        >[!INFO]
        >
        >**Exemplo:** Embora não haja nenhum campo Atribuído a: Nome nos projetos, há um campo Proprietário interno (que é preenchido automaticamente com o nome da pessoa que criou o projeto, a menos que alguém altere isso manualmente).
        >
        >Portanto, em seu campo personalizado Encargo, você pode usar `$$OBJCODE` como mostrado abaixo para fazer referência ao campo Proprietário quando o formulário personalizado estiver anexado a um projeto, e o campo Atribuído a: Nome quando o formulário estiver anexado a uma tarefa:
        >
        >`IF($$OBJCODE="PROJ",{owner}.{name},{assignedTo}.{name})`

        Para obter mais informações sobre variáveis como `$$OBJCODE,`, consulte [Visão geral das variáveis de filtro curinga](/help/quicksilver/reports-and-dashboards/reports/reporting-elements/understand-wildcard-filter-variables.md).

        **Atualizações automáticas de campos personalizados calculados**

        Os campos personalizados calculados em um objeto são recalculados automaticamente quando as seguintes situações ocorrem:

        * Algo no objeto muda, como um cálculo diário da linha do tempo.
        * Alguém edita outro campo que é referenciado por um campo personalizado calculado no objeto.
        * A expressão calculada está vazia e o campo contém um valor, isso define o valor como nulo.

          >[!NOTE]
          >
          ><div>Em um formulário personalizado anexado a um objeto, os demonstrativos de data e hora em campos personalizados calculados são calculados e salvos pelo Tempo universal coordenado (UTC), não pelas configurações de fuso horário definidas para a instância da organização e o perfil do usuário. Os cálculos em um formulário personalizado são gerados com base nos fusos horários individuais de cada usuário.</div>

        +++

   1. Clique na caixa de texto grande e, em seguida, clique em **Expressões** e **Campos** disponíveis para adicioná-los ao cálculo.

      Expanda um nome de objeto em **Campos** para ver todos os campos disponíveis para esse objeto. A lista é limitada a 200 itens. Se você souber o nome do campo, poderá pesquisá-lo.

      Você também pode começar a digitar uma expressão ou campo na caixa de texto grande e selecioná-lo quando ele for exibido. Cada item é exibido com um &quot;F&quot; para o campo ou um &quot;E&quot; para a expressão.

      <span class="preview">Para inserir uma expressão reutilizável, selecione uma constante de fórmula na seção **Constantes de fórmula**. Para obter mais informações, consulte [Criar e usar constantes de fórmula](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

      Se você digitar um parêntese de abertura, o parêntese de fechamento será adicionado automaticamente.

      +++ **Expanda para ver dicas úteis**

      >[!TIP]
      >
      >Você pode executar qualquer um dos seguintes procedimentos para obter ajuda com o cálculo:
      > 
      >* Passe o mouse sobre uma expressão no cálculo para ver uma descrição e um exemplo mostrando como ela pode ser usada. <!--and a **Learn More** link to more information in the article [Overview of calculated data expressions](/help/quicksilver/reports-and-dashboards/reports/calc-cstm-data-reports/calculated-data-expressions.md).-->
      >  ![Texto de ajuda da expressão](assets/hover-expression-help-text.png)
      >* Use a codificação de cores para identificar os componentes adicionados. As expressões são exibidas em azul e os campos são exibidos em verde.
      >  ![Cores para expressões de campo](assets/colors-fields-expressions.png)
      >* Encontre erros de cálculo, sublinhados em vermelho, conforme você avança. Você pode passar o mouse sobre um erro destacado para exibir uma breve descrição da causa.
      >  ![Ajuda do erro](assets/error-help.png)
      >* Na área abaixo do cálculo, visualize os resultados em um objeto do Workfront existente.
      >  ![Visualizar cálculo](assets/preview-calc.png)
      >* Referencie expressões em um cálculo longo usando os números de linha exibidos à esquerda.

      +++

   1. Clique em **Minimizar** quando terminar de criar o cálculo para o campo personalizado calculado.

   1. (Opcional) Use qualquer uma das seguintes opções para configurar ainda mais seu campo personalizado calculado:

      <table style="table-layout:auto">
   <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Adicionar Lógica</td> 
      <td>Você pode adicionar a Lógica de exibição para determinar se o campo calculado é exibido com base em pelo menos uma escolha que um usuário faz em um campo de múltipla escolha anterior (Suspenso, Caixas de seleção ou Botões de opção) ao preencher o formulário. Para obter mais informações, consulte <a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md">Adicionar regras de lógica a formulários e campos personalizados</a>. <p>Isso está disponível somente quando pelo menos uma caixa de seleção, botão de opção ou campo suspenso precede o campo personalizado calculado no formulário. </p> <p>A lógica de salto e outros tipos lógicos não estão disponíveis para campos personalizados calculados.</p> <p><b>Observação:</b> campos personalizados ocultos pela lógica de exibição mantêm seus valores e ainda são incluídos em expressões como CONCAT.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Atualizar cálculos anteriores</td> 
      <td>Ao editar um campo personalizado calculado existente, você pode selecionar essa opção para acionar uma atualização no cálculo ao salvar o formulário personalizado. Isso acontece apenas uma vez quando você salva o formulário personalizado. Depois disso, a opção retornará ao estado desativado.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Exibir a fórmula nas instruções</td> 
      <td>Deixe essa opção ativada se quiser que os usuários que preenchem o formulário personalizado vejam a fórmula do campo quando passam o mouse sobre o campo. Para obter mais informações, consulte as informações sobre <a href="#instructions" class="MCXref xref">Instruções</a> anteriormente nesta tabela.</td> 
     </tr> 
    </tbody> 
   </table>

1. Para salvar as alterações, clique em **Aplicar** e acesse outra seção para continuar criando o formulário.

   ou

   Clique em **Salvar e fechar**.
