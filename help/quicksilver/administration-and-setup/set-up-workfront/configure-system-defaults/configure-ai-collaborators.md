---
user-type: administrator
product-area: system-administration;setup
navigation-upperic: configure-locations
title: Configurar colaboradores de IA
description: Como administrador do Adobe Workfront, você pode configurar os Colaboradores de IA e atribuí-los a projetos e tarefas.
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: c38801ee-9750-4ffb-a912-cdcccfc7c60a
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 36439072c82a799e02dc30103292c16a65a52a46
workflow-type: tm+mt
source-wordcount: '2681'
ht-degree: 2%
---
# Configurar colaboradores de IA

<!--
becky check me: Added the Preview notice below because this article now has highlighted content for the new Add Collaborator page. Confirm the Preview and release dates and remove the notice and the preview highlighting when the feature is GA.
-->

<div class="preview">As informações destacadas nesta página se referem a funcionalidades ainda não disponíveis no geral. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes.</div>

Os Colaboradores de IA são uma maneira de integrar agentes de IA em seus projetos, tarefas e problemas. Você pode configurar um Colaborador de IA e atribuí-lo como faria com um usuário.

Por exemplo, você pode configurar um Colaborador de IA do tipo revisor com diretrizes da marca e, em seguida, atribuir esse colaborador para revisar um documento.

Os tipos disponíveis do AI Collaborator incluem:

* Revisor da IA: crie um colaborador usando marcas ou Adobe Brand Intelligence e, em seguida, atribua o colaborador como um revisor nos ativos.

  Para obter mais informações, consulte [Introdução ao Workfront AI Reviewer](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/wf-ai-reviewer.md).

* Agente de trabalho: crie um colaborador fornecido pela Adobe CX Coworker, use um colaborador pré-criado ou conecte um agente a partir de uma plataforma externa compatível e atribua o colaborador a uma tarefa ou problema para concluir os itens de trabalho.

  Para obter mais informações, consulte [Usar Agentes de Trabalho](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

  Para obter mais informações sobre o Adobe CX Enterprise Coworker, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md).

As licenças usadas pelos Colaboradores de IA não são cobradas. Se sua organização tiver 200 licenças do Workfront e criar um Colaborador de IA, 201 licenças estarão em uso, mas somente 200 serão cobradas.

* Coordenador de projetos: um colaborador pronto para uso que monitora o status do projeto e envia atualizações de projeto, sem precisar configurar um agente externo.

  Para obter mais informações, consulte [Usar o colaborador do Coordenador de Projetos](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

<!--
becky check me: Added the next section to describe the new Add Collaborator page, based on screenshots. Please check:
1. The page title (Add Collaborator) and the three group names: Custom Collaborators, Adobe Native Collaborators, Ready to use.
2. The card names: Review agent, Project coordinator, Intake coordinator, CX Coworker. The Production environment sections still use the names AI Reviewer, Work Agent, and Project Coordinator. Confirm the terms to use for each environment. Work Agent is not a term in Preview, so the Preview sections do not use it.
5. Added Production environment and Preview environment sections to each procedure, because the new UI is in Preview only. Confirm the heading names and that the Production steps still match the product.
3. The Ready to use collaborators: Metadata Manager, Production Specialist, Version Comparer, Context Summarizer. Confirm whether these are live and whether more display below the screenshot (for example, Resource PTO Detector).
4. What the Ready to use toggle does (creates the collaborator? requires a name, access level, and groups?). The screenshot shows only On/Off toggles.
-->

<div class="preview">

No ambiente de Visualização, a página **Adicionar Colaborador** substitui a seleção de um tipo de colaborador (Revisor, Agentes de trabalho ou Coordenador de projeto) seguido de **Continuar**, usado no ambiente de Produção. A página organiza as opções nas seguintes áreas:

* **Colaboradores personalizados**: conecte um agente de outra plataforma (**Conecte um agente de terceiros**) ou conecte um agente que você criou no Adobe Agent Builder (**Conecte um agente personalizado**).
* **Colaboradores Nativos da Adobe**: a Select fornece um dos colaboradores: **Agente de revisão**, **Coordenador do projeto**, **Coordenador de entrada** ou **CX Coworker**. Cada cartão mostra o tipo de trabalho que o colaborador faz, como Revisões, Projetos ou Tarefas/problemas.
* **Pronto para usar**: Ative um colaborador pré-criado, como Gerenciador de Metadados, Especialista em Produção, Comparer Versão ou Summarizer Contexto, com um botão de alternância.

Para obter descrições dos colaboradores pré-criados, consulte [Configurar colaboradores de IA pré-criados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

</div>


## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] pacote</td> 
   <td><p>Select, Prime ou Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] licença</td> 
   <td><p>[!UICONTROL Padrão]</p>
  </tr> 
  <tr> 
   <td>Configurações de nível de acesso</td> 
   <td>[!UICONTROL Administrador do Sistema] ou Administrador de Grupo</span></td> 
  </tr> 
  </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Pré-requisitos

* [Para Revisores de IA](#for-ai-reviewers)
* [Para agentes de trabalho](#for-work-agents)

### Para Revisores de IA:

* Sua organização deve ter um Contrato de IA de geração da Adobe assinado em arquivo.

  Para obter mais informações, consulte [Assinar o contrato da Adobe Gen AI](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#sign-the-adobe-gen-ai-agreement) no artigo Assistente de IA na Workfront.
* Você deve ter configurado uma marca no Workfront antes de usá-la para um Revisor de IA.

  Para obter instruções, consulte [Criar e gerenciar marcas para o Revisor da IA](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-a-brand.md).
* Para usar o Adobe Brand Intelligence para um Revisor de IA, sua organização deve usar a experiência unificada de revisão e aprovação no Workfront.

  Para obter mais informações, consulte [Introdução à revisão e aprovação unificadas](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md).

### Para agentes de trabalho

Os pré-requisitos dependem da origem do agente:

* Adobe nativo: para usar o colaborador da CX Enterprise Coworker, sua organização deve ter o Adobe CX Enterprise Coworker ativado. Não é necessário configurar um agente em uma plataforma externa nem fornecer credenciais de plataforma externa.
* Plataforma externa ou agente personalizado: configure o agente na plataforma que você planeja conectar antes de criar o Agente de trabalho no Workfront.

>[!NOTE]
>
>Nosso objetivo é conectar-se com qualquer provedor de agente; portanto, se o provedor que você está usando não for compatível com Agentes de trabalho, entre em contato com a equipe de conta para obter assistência.

## Criar um novo Revisor de IA

Os Revisores de IA podem ser configurados para usar marcas da Workfront ou Adobe Brand Intelligence.

* **Marcas**: as marcas são criadas no Workfront. Você pode criar marcas no Workfront fazendo upload de arquivos PDF que contêm as diretrizes da marca ou inserindo manualmente os elementos da marca.
* **Adobe Brand Intelligence**: quando um Colaborador de IA revisa um ativo usando o Adobe Brand Intelligence, você pode exibir comentários feitos pelo Revisor de IA no Frame.io.


{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. No ambiente de Produção, clique em **Revisor** e em **Continuar**.

   Ou

   <span class="preview">No ambiente de Visualização, na página **Adicionar Colaborador**, em **Colaboradores Nativos da Adobe**, clique em **Agente de revisão**.</span>

1. No campo Nome do Colaborador, informe um nome para o colaborador. Esse é o nome que aparece na lista de responsáveis disponíveis em uma tarefa.
1. A Select especifica se o colaborador usará uma marca ou Adobe Brand Intelligence para suas análises.
1. (Condicional) Se o Colaborador de IA usar uma Marca, selecione a marca e a diretriz da marca que ele usará.
1. Clique em **Salvar**.

## Configurar um agente de trabalho

Agentes de trabalho são agentes que podem ser atribuídos a tarefas ou problemas no Workfront. Você configura o Agente de trabalho com um nome, nível de acesso e outros detalhes e o atribui a uma tarefa da mesma forma que atribuiria a um usuário.

Como os Agentes de trabalho são agentes, suas ações e habilidades são configuradas onde você configura os agentes. Os agentes de trabalho podem ser agentes de trabalho pré-criados, agentes que usam o Coworker ou podem ser de uma plataforma externa compatível, como o Copilot Studio, Claude, OpenAI e IBM.

>Os agentes de trabalho podem ser atribuídos a tarefas ou problemas.

As licenças usadas pelos agentes de trabalho não são cobradas. Se sua organização tiver 200 licenças da Workfront e criar um Agente de trabalho, 201 licenças estarão em uso, mas somente 200 serão cobradas.

Para obter uma lista de práticas recomendadas ao criar um agente para trabalhar como Agente de Trabalho, consulte [Práticas recomendadas para criar um agente para um Agente de Trabalho](#best-practices-for-creating-an-agent-for-a-work-agent).

* [Configurar um agente de trabalho no ambiente de produção](#configure-a-work-agent-in-workfront)
* [Configurar um colaborador no ambiente de Pré-visualização](#configure-a-collaborator-in-the-preview-environment)
* [Práticas recomendadas para criar um agente para um Agente de trabalho](#best-practices-for-creating-an-agent-for-a-work-agent)

### Configurar um agente de trabalho no ambiente de produção {#configure-a-work-agent-in-workfront}

{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. **Agentes de trabalho** do Select, depois clique em **Continuar**.
1. No campo Nome do Colaborador de IA, digite um nome para o colaborador. Esse é o nome que aparece na lista de responsáveis disponíveis em uma tarefa.
1. No campo Descrição do Colaborador de IA, informe uma descrição da finalidade do colaborador ou das ações que ele executa.
1. No campo Nível de Acesso, selecione um nível de acesso para este colaborador. Esse nível de acesso controla o que o colaborador pode fazer, da mesma forma que um nível de acesso controla o que um usuário pode fazer.
1. (Opcional) No campo Grupos, selecione os grupos aos quais o Agente de trabalho será associado.

   >[!NOTE]
   >
   >Se você for um administrador de grupo, este campo exibirá somente os grupos para os quais você é um administrador. Os administradores de grupo devem selecionar pelo menos um grupo.

1. Na área **Escolher origem do agente**, selecione se deseja usar o Adobe Native, conectar um agente criado em uma plataforma comum, como o Copilot, ou usar um agente personalizado.
1. (Condicional) Se você selecionar Adobe Nativo, selecione o Colaborador que deseja usar: o Colaborador do CX Enterprise Coworker ou um Colaborador de IA pré-criado, como o Coordenador de entrada. Para obter mais informações sobre colaboradores pré-criados, incluindo descrições, consulte [Configurar colaboradores de IA pré-criados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >Após ativar um Colaborador de IA pré-criado, o provisionamento leva cerca de 30 segundos. Um ponteiro é exibido até que o Collaborator esteja pronto.

1. (Condicional) Se você estiver usando um agente de uma plataforma comum, insira os detalhes de autenticação da plataforma do agente:

   | Plataforma | Autenticação necessária |
   |---|---|
   | Agentes gerenciados do Claude | Chave da API antropica<br>ID do agente<br>ID do ambiente |
   | Copilot Studio | Segredo do canal da web |
   | IBM watsonx Orchestrate | ID do Agente da <br>Chave de API<br> da URL de serviço |
   | Agentes da OpenAI | Chave de API <br>ID do Agente |
   | Playbooks do escritor | Chave da API </br>ID do Manual |

1. Clique em **Testar conexão**. Isso permite saber se a conexão foi configurada corretamente.
1. No **Depois que o Colaborador terminar o trabalho, ele poderá** alternar a área e as ações que você deseja que o colaborador execute.

   * Enviar notificação: o agente faz um comentário no fluxo de atualização, marcando o usuário que solicitou o trabalho, atribuiu o agente ou que é proprietário do projeto.
   * Fazer upload de documentos baseados em texto
   * Marcar a tarefa como concluída
   * Gravar campos de tarefa: Select os formulários e campos nos quais o Agente pode gravar.
   * Gravar campos do projeto: Select os formulários e campos nos quais o agente pode gravar.

1. Clique em **Salvar**.

### Configurar um colaborador no ambiente de Pré-visualização {#configure-a-collaborator-in-the-preview-environment}

<div class="preview">

{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. Na página **Adicionar Colaborador**, clique no tipo de colaborador que você deseja configurar:

   * Para conectar um agente de uma plataforma como o Copilot Studio, Claude, OpenAI, IBM ou Writer, em **Colaboradores personalizados**, clique em **Conectar um agente de terceiros**.
   * Para conectar um agente que você criou no Adobe Agent Builder, em **Colaboradores personalizados**, clique em **Conectar um agente personalizado**.
   * Para usar um colaborador fornecido pela Adobe, em **Adobe Native Collaborators**, clique em **CX Coworker** ou **Coordenador de entrada**.

1. No campo Nome do Colaborador de IA, digite um nome para o colaborador. Esse é o nome que aparece na lista de responsáveis disponíveis em uma tarefa.
1. No campo Descrição do Colaborador de IA, informe uma descrição da finalidade do colaborador ou das ações que ele executa.
1. No campo Nível de Acesso, selecione um nível de acesso para este colaborador. Esse nível de acesso controla o que o colaborador pode fazer, da mesma forma que um nível de acesso controla o que um usuário pode fazer.
1. (Opcional) No campo Grupos, selecione os grupos aos quais o colaborador será associado.

   >[!NOTE]
   >
   >Se você for um administrador de grupo, este campo exibirá somente os grupos para os quais você é um administrador. Os administradores de grupo devem selecionar pelo menos um grupo.

1. (Condicional) Se você selecionou um colaborador nativo da Adobe, não é necessário fornecer credenciais da plataforma externa. Para obter mais informações sobre os colaboradores nativos do Adobe, incluindo descrições, consulte [Configurar colaboradores de IA pré-criados](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md).

   >[!NOTE]
   >
   >Após ativar um Colaborador de IA pré-criado, o provisionamento leva cerca de 30 segundos. Um ponteiro é exibido até que o Collaborator esteja pronto.

1. (Condicional) Se você selecionou **Conectar um agente de terceiros**, insira os detalhes de autenticação da plataforma do agente:

   | Plataforma | Autenticação necessária |
   |---|---|
   | Agentes gerenciados do Claude | Chave da API antropica<br>ID do agente<br>ID do ambiente |
   | Copilot Studio | Segredo do canal da web |
   | IBM watsonx Orchestrate | ID do Agente da <br>Chave de API<br> da URL de serviço |
   | Agentes da OpenAI | Chave de API <br>ID do Agente |
   | Playbooks do escritor | Chave da API </br>ID do Manual |

1. (Condicional) Se você selecionou **Conectar um agente de terceiros** ou **Conectar um agente personalizado**, clique em **Testar conexão**. Isso permite saber se a conexão foi configurada corretamente.
1. Na área **Triggers**, analise quando o colaborador inicia nas tarefas ou problemas aos quais está atribuído. Por padrão, o colaborador é iniciado quando é atribuído e o trabalho está pronto para ser iniciado. Para alterar isso, clique no ícone **Editar** e selecione um acionador. Para obter mais informações, clique em **Como esses acionadores funcionam**.
1. (Condicional) Se você selecionou um terceiro ou agente personalizado, na área **Depois que o Colaborador terminar seu trabalho, ele poderá** ativar ou desativar as ações que você deseja que o colaborador execute.

   * Enviar notificação: o agente faz um comentário no fluxo de atualização, marcando o usuário que solicitou o trabalho, atribuiu o agente ou que é proprietário do projeto.
   * Fazer upload de documentos baseados em texto
   * Marcar a tarefa como concluída
   * Gravar campos de tarefa: Select os formulários e campos nos quais o Agente pode gravar.
   * Gravar campos do projeto: Select os formulários e campos nos quais o agente pode gravar.

1. Clique em **Salvar**.

</div>

Para obter mais informações sobre Agentes de Trabalho, incluindo como atribuí-los a tarefas, consulte [Usar Agentes de Trabalho](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

### Práticas recomendadas para criar um agente para um Agente de trabalho

As práticas recomendadas a seguir podem ser úteis ao criar um agente para usar como um Agente de trabalho no Workfront. Para ver as práticas recomendadas, clique na seção do aplicativo em que você está criando o agente.

+++ Claude

1. Navegue até o Claude Console em [platform.claude.com](https://platform.claude.com/).
1. Crie uma chave de API.
   1. Em Chaves de API, clique em **Criar chave** no canto superior direito.
   1. Forneça um nome e uma data de expiração.
   1. Copie a chave e salve-a em um local seguro. Você precisará dessa chave para configurar o Agente de trabalho no Workfront.

1. Criar um ambiente.
   1. Em **Agentes gerenciados** > **Ambientes**, clique em **Criar ambiente** no canto superior direito.
   1. Forneça um nome e tipo de hospedagem conforme aplicável.
   1. Configure pacotes compartilhados e metadados conforme necessário. Os ambientes podem ser reutilizados em vários agentes e permitem pacotes e metadados compartilhados.
      A ID de ambiente aparece abaixo do nome do ambiente no canto superior esquerdo.

1. Crie um agente.
   1. Em Agentes gerenciados > Agentes, clique em **Criar agente** no canto superior direito.
   1. Forneça nome, modelo, prompt do sistema, habilidades e ferramentas, conforme aplicável. Seja descritivo, pois os Agentes de trabalho passam o contexto da tarefa para esse agente, que então executa o trabalho.
      A ID do agente aparece abaixo do nome do agente no canto superior esquerdo.

1. Configure o Agente de trabalho no Workfront.
   1. Insira sua chave de API, ID do ambiente e ID do agente
   1. Clique em **Testar Conexão** para verificar.

1. Atribua o Agente de trabalho a uma tarefa do Workfront.
   1. O agente de trabalho é acionado depois que todas as tarefas predecessoras são concluídas.

+++
<!--
+++ Copilot Studio


+++
-->

## Configurar um coordenador de projetos

O coordenador de projetos é um colaborador pronto para uso que monitora o status do projeto e ajuda a manter o trabalho no controle. Ao contrário dos Agentes de trabalho, o Coordenador de projetos não exige que você configure um agente externo.


{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. Clique em **Novo Colaborador** no canto superior direito da tela.
1. No ambiente de Produção, selecione **Coordenador de projetos** e clique em **Continuar**.

   Ou

   <span class="preview">No ambiente de Visualização, na página **Adicionar Colaborador**, em **Colaboradores Nativos da Adobe**, clique em **Coordenador do projeto**.</span>

1. No campo **Nome do Colaborador da IA**, digite um nome para o Coordenador do Projeto. Esse é o nome que aparece como o colaborador em seu projeto.
1. (Opcional) No campo **Descrição do AI Collaborator**, insira uma descrição do que o Coordenador de Projetos faz ou sua finalidade.
1. No campo **Nível de Acesso**, selecione um nível de acesso para o Coordenador de Projetos. Esse nível de acesso controla o que o colaborador pode fazer nos projetos, da mesma forma que um nível de acesso controla o que um usuário pode fazer.
1. (Opcional) No campo **Grupos**, selecione os grupos aos quais o Coordenador de projetos será associado.

   >[!NOTE]
   >
   >Se você for um administrador de grupo, este campo exibirá somente os grupos para os quais você é um administrador. Os administradores de grupo devem selecionar pelo menos um grupo.

1. Na área **Ações do coordenador**, especifique como o coordenador do projeto envia atualizações do projeto. O coordenador de projetos deve ter permissão para executar essas ações. Um coordenador de projeto também pode comentar sobre o projeto e suas tarefas.

   As atualizações de projeto podem incluir um resumo do progresso, integridade do projeto, tarefas ou aprovações vencidas ou em risco e campos ou atribuições ausentes.

   * No campo **Cadência**, selecione se o Coordenador de projetos envia atualizações diariamente ou semanalmente.
   * (Condicional) Se você selecionou semanalmente, no campo **Dia**, selecione o dia da semana em que as atualizações são enviadas.
   * No campo **Hora**, selecione a hora em que as atualizações serão enviadas.
   * No campo **Fuso horário**, selecione o fuso horário para o horário de atualização.
   * No campo **Quem recebe a atualização**, selecione se a atualização vai para o proprietário do projeto ou para os participantes do projeto. O padrão é o proprietário do projeto.

1. Clique em **Salvar**.

Depois de salvar o Coordenador de projetos, adicione o campo **Coordenador de projetos** ao cabeçalho do projeto nos modelos de layout que seus usuários usam. Os usuários não podem atribuir um coordenador de projeto a um projeto até que o campo esteja disponível no cabeçalho.

Para obter instruções, consulte [Personalizar cabeçalhos de objetos usando um modelo de layout](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-object-headers.md).

Para obter mais informações sobre o Coordenador de Projetos, incluindo como atribuí-lo a projetos, consulte [Usar o colaborador do Coordenador de Projetos](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md).

## Gerenciar colaboradores de IA

Você pode editar, copiar e excluir os colaboradores de IA existentes.

>[!NOTE]
>
>Os administradores de grupo podem visualizar e interagir somente com os colaboradores de IA associados aos grupos para os quais são administradores. Se outros grupos também estiverem associados a um determinado colaborador de IA, um administrador de grupo poderá exibi-lo, mas não editá-lo.

{{step-1-to-setup}}

1. Na navegação à esquerda, clique em **Colaboradores de IA**.
1. (Condicional) Para editar um Collaborator, clique no nome do Collaborator que deseja editar, faça qualquer edição na janela Editar Collaborator e clique em **Salvar**.
1. (Condicional) Para excluir um Colaborador, clique no ícone Excluir ![ícone Excluir](assets/delete-collaborator-icon.png) na linha do Colaborador de IA que você deseja excluir e clique em **Excluir**.
