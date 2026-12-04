---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Criar um relatório de tabela em um painel da tela
description: É possível adicionar um relatório de tabela a um Painel da tela para visualizar seus dados em formato de tabela.
author: Courtney
feature: Reports and Dashboards
exl-id: a7aa8614-6e80-4fc1-88ff-d952d87ddcbc
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/Xcq8aeqqH-JPYtfmbcf1gld93O6N93O9j0wqohss7oQ
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 94d3b68729b0fec6c53a30a478a9177f5f813a3e
workflow-type: tm+mt
source-wordcount: '1290'
ht-degree: 11%
---
# Criar um relatório de tabela em um painel da tela

{{highlighted-preview}}

>[!IMPORTANT]
>
>No momento, o recurso Painéis do Canvas está disponível apenas para usuários que participam da fase beta. Partes do recurso podem não estar completas ou não funcionar conforme o esperado durante essa etapa. Envie seus comentários sobre a experiência seguindo as instruções na seção [Fornecer feedback](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) do artigo de visão geral sobre a versão beta dos Painéis da Tela.<br>
>Se você tiver feedback sobre um possível erro ou problema técnico, envie um tíquete ao Suporte da Workfront. Para obter mais informações, consulte [Contate o Suporte ao Cliente](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


É possível adicionar um relatório de tabela a um Painel da tela para visualizar seus dados em formato de tabela.

![Exemplo de relatório de tabela](assets/table-example-main.png)

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Pacote do Adobe Workfront</p></td> 
   <td> 
<p>Qualquer </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Licença do Adobe Workfront</p></td> 
   <td> 
<p>Padrão </p> 
<p>Plano</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configurações de nível de acesso</p></td> 
   <td><p>Editar acesso a relatórios, painéis e calendários</p>
  </td> 
  </tr>  
</tbody> 
</table>

Para obter mais detalhes sobre as informações contidas nesta tabela, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
+++

## Pré-requisitos

Você deve criar um painel antes de criar um relatório de tabela. Para obter mais informações, consulte [Criar um Painel da Tela](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).


## Criar um relatório de tabela em um painel da tela

Há muitas opções de configuração disponíveis para criar um relatório de tabela. Nesta seção, guiaremos você pelo processo geral de criação de um.

{{step1-to-dashboards}}

1. No painel esquerdo, clique em **Painéis da Tela de Pintura** e, em seguida, clique no nome do painel ao qual deseja adicionar o relatório.

1. Clique em **Adicionar relatório** no canto superior direito da página.

1. Na caixa **Adicionar relatório**, selecione **Criar relatório**.

1. No lado esquerdo, selecione **Tabela**.

1. No canto superior direito, clique em **Criar relatório**.

1. (Opcional) Siga as etapas abaixo para configurar a seção **Detalhes**:

   1. Insira um relatório **Nome**.

   1. Insira uma **Descrição** do relatório.

   1. (Opcional) No campo **Executar este relatório com os direitos de acesso de**, comece digitando o nome do usuário cujas permissões você deseja que o relatório use e, em seguida, selecione o usuário quando ele aparecer na lista. Ao configurar um relatório para ser executado como outro usuário, todos os visualizadores do painel visualizam os mesmos dados, independentemente do seu próprio nível de acesso. Se você não selecionar um usuário, cada visualizador verá os dados com base em suas próprias permissões.

      >[!IMPORTANT]
      >
      >Se o usuário selecionado estiver desativado ou perder acesso aos espaços de trabalho ou tipos de registro relevantes, o relatório poderá exibir dados incompletos ou não ser renderizado.

1. Siga as etapas abaixo para configurar a seção **Tabela de compilação**:

1. No painel esquerdo, clique no ícone **Colunas da tabela** ![Criar tabela](assets/drilldown-column.png).

   1. Adicionar ou remover colunas:

      1. Clique em **Adicionar coluna** e selecione o campo que deseja exibir como uma coluna na tabela. A coluna é exibida na seção de visualização à direita.
      1. Repita a etapa acima para cada coluna que deseja adicionar.

   1. <span class="preview">Configurar opções de classificação padrão:</span>

      1. <span class="preview">Para habilitar a classificação de uma coluna, na guia **Colunas**, clique no ícone **Classificar** ![Classificar](assets/add-sort-icon.png).</span>
      1. <span class="preview">Para definir crescente ou decrescente como padrão, clique na guia **Classificar** próxima à parte superior da página e clique no ícone de classificação **Crescente** ![Crescente](assets/ascending-icon.png) ou **Decrescente** ![Decrescente](assets/descending-icon.png) próximo à coluna desejada. A visualização da tabela é atualizada para refletir a nova ordem de classificação.</span>
      1. <span class="preview">Para remover a capacidade de classificar por coluna, clique na guia **Classificar** próxima à parte superior da página e clique no ícone **Excluir** ![Crescente](assets/delete.png) próximo à coluna desejada. A visualização da tabela é atualizada para refletir a nova ordem de classificação.</span>

1. No painel esquerdo, clique no ícone **Filtro** ![Filtro](assets/filter-icon.png) e configure as condições que determinam quais dados são exibidos.

   Para obter mais informações, consulte [Filtrar um relatório em um Painel da Tela](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

1. No painel esquerdo, clique no ícone **Configurações de grupo** ![Configurações de grupo](assets/drilldown-group-icon.png) e adicione agrupamentos para organizar as linhas do relatório.

   Para obter mais informações, consulte [Agrupar dados de relatório em um Painel da Tela](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Clique em **Salvar** para criar o relatório e adicioná-lo ao painel.

## Criar um exemplo de relatório de tabela

Nesta seção, vamos percorrer as etapas para criar um relatório de tabela que exibe aprovações de documentos pendentes.

Para obter mais informações sobre exemplos de relatório de tabela, consulte [Criar um painel de relatório para revisão e aprovações](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md).

{{step1-to-dashboards}}

1. No painel esquerdo, clique em **Painéis da Tela de Pintura** e, em seguida, clique no nome do painel ao qual deseja adicionar o relatório.

1. Clique em **Adicionar relatório** no canto superior direito da página.

1. Na caixa **Adicionar relatório**, selecione **Criar relatório**.

1. No lado esquerdo, selecione **Tabela**.

1. No canto superior direito, clique em **Criar relatório**.

1. Siga as etapas abaixo para configurar a seção **Detalhes**:

   1. Digite _Aprovações pendentes_ no campo **Nome**.
   1. Digite uma descrição no campo **Descrição**. Esse texto é exibido como uma dica de ferramenta ao lado do nome do gráfico.

1. Siga as etapas abaixo para configurar a seção **Tabela de compilação**:

   1. No painel esquerdo, clique no ícone **Colunas da tabela** ![Colunas da tabela](assets/drilldown-column.png).
   1. Clique em **Adicionar coluna**.
   1. Role para baixo e selecione **Aprovações de documentos** > **Status**.
   1. Adicione as seguintes colunas:

   <table>
    <tr>
    <td><strong>Nome do projeto</strong></td>
    <td>Versão do documento &gt; Documento &gt; Projeto &gt; Nome</td>
    </tr>
    <tr>
    <td><strong>Nome do documento</strong></td>
    <td>Versão do documento &gt; Documento &gt; digite <em>Nome</em> na caixa de pesquisa.</td>
    </tr>
    <tr>
    <td><strong>Versão do documento</strong></td>
    <td>Versão do documento &gt; Documento &gt; Versão</td>
    </tr>
    <tr>
    <td><strong>Prazo</strong></td>
    <td>Aprovação de documento &gt; Estágio de aprovação &gt; Prazo</td>
    </tr>
    <tr>
    <td><strong>Requisitado por</strong></td>
    <td>Aprovação de documento &gt; Estágio de aprovação &gt; Participantes do estágio de aprovação* &gt; Solicitante &gt; digite <em>Name</em> na caixa de pesquisa.</td>
    </tr>
    <tr>
    <td><strong>Data de solicitação</strong></td>
    <td>Aprovação de documento &gt; Estágio de aprovação &gt; Participantes do estágio de aprovação* &gt; Criado em</td>
    </tr>
    <tr>
    <td><strong>Aprovador</strong></td>
    <td>Aprovação de documento &gt; Estágio de aprovação &gt; Participantes do estágio de aprovação* &gt; Usuário participante &gt; tipo <em>Nome</em> na caixa de pesquisa.</td>
    </tr>
    </table>


   *Os Participantes do Estágio de Aprovação estão truncados para _Pasta do Estágio de Aprovação.._


1. Siga as etapas abaixo para configurar a seção **Filtro**:
   1. No painel esquerdo, clique no ícone da **guia Filtro** ![filtro](assets/filter-tab.png).
   1. Clique em **Editar Filtro** e depois em **Adicionar condição**.
   1. Clique no filtro de condição vazio e em **Escolher um Campo**.
   1. **Status** do Select.
   1. Altere o operador para **Igual** e digite _aprovação pendente_ na caixa de texto.
      ![exemplo de filtro de tabela de aprovação pendente](assets/pending-approval-table-filter.png)
   1. (Opcional) Adicione mais filtros conforme descrito na seção **Filtros opcionais** abaixo.
1. Clique em **Salvar** no canto superior direito da tela.

## Considerações ao criar um relatório de tabela

### Relatórios com dados financeiros

Os usuários com acesso de Visualização ou Edição a Dados financeiros em seu nível de acesso ainda verão os dados financeiros nas visualizações do Painel do Canvas, mesmo se a permissão de Visualização de finanças for removida no nível de tarefa ou projeto.

* Os usuários sem direitos referentes a dados financeiros no nível de acesso não verão dados financeiros nos relatórios.
* Os usuários que veem dados financeiros estão limitados a registros para os quais já têm permissão de visualização (projetos, tarefas, problemas, etc.). Eles não verão valores financeiros correspondentes a registros que não podem acessar.
* Os criadores de relatórios devem ter cuidado ao incluir dados financeiros nos painéis e estar cientes de com quem compartilham painéis para evitar acessos não intencionais.

Este é um limite conhecido, e planejamos solucioná-lo no futuro.

### Utilização do seletor de campos

O menu suspenso **Seções** na seção **Tabela de compilação** foi criado para restringir as opções em um seletor de campos para facilitar a localização de um objeto ao criar um relatório de tabela. Para iniciar, você selecionaria um objeto de entidade base.

* **Todas as Seções**: todos os tipos de objetos no Workfront e no Workfront Planning.
* **Objetos Workfront**: objetos Workfront nativos.
* **Tipos de Registro do Planning**: tipos de registro personalizados definidos no Workfront Planning.

![Menu suspenso de seções](assets/sections-dropdown.png)

Depois que o objeto de entidade base for selecionado, o menu suspenso **Seções** será atualizado com as opções de tipo de campo aplicáveis.

* **Todas as Seções**: campos nativos, campos personalizados e objetos relacionados.
* **Todos os campos**: campos nativos e personalizados (exclui relações).
* **Campos Personalizados**: campos definidos pelo cliente em um formulário personalizado ou em um registro do Planning.
* **Campos do Workfront**: somente campos nativos.
* **Relações**: registros conectados.

![Seleção de objetos relatáveis](assets/reportable-objects-selection.png)

### Fazendo referência a objetos filho

Algumas relações pai-filho estão disponíveis para colunas, filtros e agrupamentos. Para obter mais informações, consulte [Referenciando objetos filho](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects) em [Referência do filtro de relatório para Painéis da Tela](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).

