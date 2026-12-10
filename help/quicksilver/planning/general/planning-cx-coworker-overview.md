---
title: Visão Geral do Adobe Workfront Planning CX Enterprise Coworker
description: Você pode usar o CX Enterprise Coworker no Workfront Planning para executar ações semelhantes a registros e outros objetos no Planning que você normalmente executaria na interface. Os comandos do usuário e a execução desses comandos pela IA trabalham juntos para garantir que as alterações feitas pela IA sejam refletidas com precisão no ambiente.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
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
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 4%
---

# Visão geral do Adobe Workfront Planning CX Enterprise Coworker

<!--replaced information from the AI Assistant for Planning article with CX Enterprise Coworker-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

O CX Enterprise Coworker é uma interface conversacional em que você descreve uma meta em linguagem simples e, em seguida, planeja, executa e valida o trabalho no Workfront Planning e em outros sistemas Adobe conectados antes de trazê-lo de volta para sua aprovação.

O Colaborador preserva tudo o que o AI Assistant fez ao adicionar recursos completos mais avançados em uma nova experiência de tela cheia e no painel direito do Workfront.

Ela opera nos controles de acesso de nível de produto existentes em sua organização, de modo que os usuários só podem realizar ações para as quais já têm permissão no Workfront, com acesso somente leitura por padrão e acesso de gravação controlado por administradores do Workfront.

O Colaborador usa os recursos do servidor MCP do Workfront para executar ações em seu nome. Para obter informações, consulte [habilidades do Workfront no CX Enterprise Coworker](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-skills.md).

>[!IMPORTANT]
>
>Atualmente, o colaborador não está disponível para organizações de assistência médica, finanças ou alguns outros setores com dados confidenciais. O Assistente de IA está disponível para essas organizações, se elas aceitarem o contrato de IA antes do lançamento da CX Enterprise Coworker.
> 
>A partir de setembro de 2026, o Assistente de IA está fazendo a transição para o CX Enterprise Coworker, uma interface conversacional para concluir o trabalho.
>
>O Assistente de IA não estará disponível após 15 de abril de 2027.
>Para obter informações sobre o Colaborador, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
>
>Para obter mais informações sobre o Assistente de IA, consulte [Visão geral do Assistente de IA](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md).


## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Pacotes Adobe Workfront</p></td> 
   <td> 
<p>Qualquer Workfront ou Fluxo de trabalho com um pacote do Planning</p>
Ou
<p>Qualquer pacote do Planning quando adquirido como um produto independente</p>
   </td> </tr>
 <tr> 
   <td role="rowheader"><p>Licença do Adobe Workfront</p></td> 
   <td><p>Padrão</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>licença do Adobe Planning</p></td> 
   <td><p>Padrão</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Configuração do nível de acesso</p></td> 
   <td>  
  <p>O administrador deve fazer o seguinte para permitir o acesso ao Colaborador no Planning:</p>
   <ul>
   <li><p>Adicione um Workflow e um tipo de licença do Planning ao seu nível de acesso quando você tiver um Workflow e um pacote do Planning</p></li>
  <li><p>Desmarque Desativar o painel Colaborador na configuração do Workfront no seu nível de acesso. Ela é selecionada por padrão.</p></li></ul>
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Permissões de objeto</p></td> 
   <td>   <p>Gerenciar permissões para um espaço de trabalho</a> </p>  
   <p>Os administradores do sistema têm permissões para todos os espaços de trabalho, incluindo aqueles que não criaram</p>  </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>Configurações do sistema</p></td> 
   <td>   <p>O administrador do Workfront deve selecionar as ferramentas MCP somente leitura e somente gravação na área Preferências do sistema da Configuração. As ferramentas de MCP somente leitura são selecionadas por padrão.</p> 
    </td> 
  </tr> 
</tbody> 
</table>

Para obter mais informações sobre requisitos de acesso do Workfront, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Considerações para colaborador

* O colega de trabalho deve estar habilitado para sua organização antes de estar disponível para os usuários em sua empresa.

  Para obter informações, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

* Depois que a Workfront ativar o agente para sua instância do Workfront, ele estará disponível para o administrador principal do Workfront e poderá ser ativado para sua organização. Para obter informações, consulte [Configurar preferências do sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

* O administrador do Workfront também deve ativar o Coworker para você, no seu nível de acesso. Para obter informações, consulte [Criar e modificar níveis de acesso](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

* O Colaborador trabalha com informações e objetos que estão no Workfront ou no Workfront Planning e que você tem permissão para acessar. No painel direito do Planning, o painel Colaborador opera no contexto do espaço de trabalho, tipo de registro ou página de registro que você abriu.

* As ações executadas pelo Colaborador na área de Planejamento se encontram no contexto das suas permissões do Workfront Planning e do seu nível de acesso ao Workfront. Para obter informações, consulte os seguintes artigos:

  * [Visão geral das permissões de compartilhamento no Planejamento do Adobe Workfront](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [Visão geral dos tipos de licença ao usar o Planejamento do Adobe Workfront](/help/quicksilver/planning/access/license-type-overview.md)

* As alterações feitas pelo Colaborador em nome do usuário são rastreadas no painel de histórico do registro.

* As ações realizadas pelo Colaborador são permanentes e podem ser irreversíveis. Por exemplo, a exclusão de um campo não pode ser revertida. Revise todas as ações propostas pelo Colaborador antes de aceitá-las.

* Ao criar, atualizar ou excluir um objeto por meio do Colaborador, o Colaborador exibe as ações desejadas e solicita a confirmação. Você pode confirmar ou cancelar as ações.

## Funcionalidade atualmente disponível para Colaborador no Workfront Planning

Atualmente, o Colaborador está disponível na área Planejamento do Workfront e usa um conjunto de habilidades para acessar e manipular informações para objetos do Planejamento. Para obter mais informações, consulte [Habilidades do Workfront no CX Enterprise Coworker](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-skills.md).

Você pode usar o Colaborador para executar as seguintes ações:

* Pesquisar registros. Você pode pesquisar pelas informações contidas em qualquer campo de registro.
* Criar registros. Uma ID com um link para o novo registro é exibida após a criação do registro. Você pode especificar os campos que deseja atualizar durante o processo de criação, como datas ou descrição.
* Crie registros com base em um documento do qual você fez upload. O Workfront oferece suporte aos seguintes formatos de documento para anexar ao Co-worker:

  PPTX, PDF, DOCX, XLSX, PPT, DOC, TXT e a maioria dos formatos de imagem
* Atualize os campos dos registros exibidos na tela
* Excluir, duplicar ou restaurar registros
* Vincular registros a outros registros
* Exibir histórico de alterações de um registro
* Importar 10.000 ou mais registros anexando um arquivo do Excel ao Co-worker
* Criar e gerenciar regras de negócios


## Localizar Colaborador no Workfront Planning

É possível localizar o Colaborador nas seguintes áreas do Workfront Planning:

* A barra de navegação principal, no canto superior direito da tela.
* Dentro da área de detalhes de um registro ao abri-lo em uma nova guia.

## Acessar Colaborador na área Planejamento

1. Faça logon no Workfront, clique no ícone **Menu Principal** ![Menu principal Linhas](assets/lines-main-menu.png) no canto superior esquerdo e clique em **Planning**.

   A área Planejamento é aberta.

   Localize o ícone **Colaborador** ![Colaborador](assets/coworker-icon.png) no canto superior direito da página ou continue com as etapas abaixo.

1. Siga um destes procedimentos:

* Clique em um **cartão de espaço de trabalho**.
* Clique em um **cartão de tipo de registro**.
* Clique em um **registro** para abrir a página **Detalhes** do registro e clique no ícone **Abrir em nova guia** ![Abrir em nova guia](assets/open-workspace-on-new-tab-icon.png).

1. Clique no **ícone de Colaborador** ![ícone de Colaborador](assets/coworker-icon.png) no canto superior direito da tela.

1. No espaço fornecido, comece a digitar comandos para o Colaborador e, em seguida, clique em Inserir quando terminar.

   ![Painel de colegas com caixa de comando vazia](assets/cx-coworker-right-rail.png)

   Por exemplo, você pode digitar um dos seguintes:

   * Crie um espaço de trabalho e nomeie-o como &quot;Equipe de marketing&quot;.
   * Crie um tipo de registro de Campanha e Personas neste espaço de trabalho.
   * Crie um registro de campanha chamado Vendas de verão 2026
   * Atualize o campo de orçamento no registro da Campanha de Verão para US$ 75.000
   * Exclua o registro de campanha chamado Promoção antiga
   * Restaurar a campanha que eu excluí acidentalmente

   >[!TIP]
   >
   >Certifique-se de que o administrador do Workfront ativou as Ferramentas MCP somente gravação nas Preferências do sistema antes de solicitar que o Colaborador execute ações de edição em objetos.

   Um indicador visual é exibido enquanto o Co-worker processa comandos, definindo expectativas para o tempo de resposta.

   Depois de receber uma resposta bem-sucedida, siga os links fornecidos ou observe as alterações à esquerda.


1. (Opcional) Clique no ícone **Expandir tela inteira** ![Expandir ícone tela inteira](assets/expand-full-screen-icon.png) para abrir a caixa de chat do Coworker em uma guia de navegador completo.


