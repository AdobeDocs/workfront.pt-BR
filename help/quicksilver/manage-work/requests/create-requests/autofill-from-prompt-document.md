---
title: Usar o Preenchimento de formulários com tecnologia de IA para preencher uma solicitação usando prompts ou documentos
content-type: reference
description: Você pode usar a IA para preencher automaticamente os campos de solicitação inserindo um prompt ou fornecendo um documento.
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1875'
ht-degree: 5%
---
# Usar o Preenchimento de formulários com tecnologia de IA para preencher uma solicitação usando prompts ou documentos

>[!IMPORTANT]
>
>Para usar essa funcionalidade, sua organização deve atender aos requisitos para usar o Assistente de IA da Workfront. Para obter detalhes, consulte [Pré-requisitos do Assistente de IA](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
>
>A partir de setembro de 2026, o Assistente de IA está fazendo a transição para o CX Enterprise Coworker, uma interface conversacional para concluir o trabalho.
>
>Atualmente, o colaborador não está disponível para organizações de assistência médica, finanças ou alguns outros setores com dados confidenciais.
>
>O Assistente de IA está disponível para essas organizações, se elas aceitarem o contrato de IA antes do lançamento da CX Enterprise Coworker.
>
>O Assistente de IA não estará disponível após 15 de abril de 2027.
>
>Para obter informações sobre o Colaborador, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

O Preenchimento de formulário de IA pode ajudar a preencher automaticamente os campos de solicitação com base em um prompt inserido. Ele também pode preencher campos com base nas seguintes informações adicionadas ao prompt:

* Um email
* Documentos carregados
* Um link para um projeto, tarefa ou problema.

Você pode aprovar ou rejeitar essas sugestões antes de enviar a solicitação.

Essa funcionalidade está disponível ao criar uma solicitação na área Solicitações do Workfront, para solicitações do Workfront e do Workfront Planning.

## Requisitos de acesso

+++ Expanda para visualizar os requisitos de acesso da funcionalidade neste artigo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacote do Adobe Workfront ou Workflow</td> 
   <td> <p>Qualquer </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licença do Adobe Workfront</td> 
   <td> <p>Colaborador ou posterior</p>
   <p>Solicitação ou posterior</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Configurações de nível de acesso</td> 
   <td> <p>Editar acesso a ocorrências</p>  </td> 
  </tr> 
   <td role="rowheader">Permissões de objeto</td> 
   <td><p>Acesso para adicionar solicitações a uma fila de solicitações</p> <p>Exibir permissões ou mais altas na solicitação existente</p> <p>Para obter informações sobre como configurar uma fila de solicitações, consulte <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Criar uma fila de solicitações</a>. </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

Para obter informações, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Pré-requisitos

Para usar o Preenchimento de formulário fornecido pela IA para preencher uma solicitação usando um prompt ou documento, **todos** os seguintes itens devem ser aplicados:

* Sua organização deve ter um pacote do Select, Prime ou Ultimate Workfront ou Workflow
* As configurações a seguir devem ter sido ativadas antes do lançamento do CX Coworker em setembro de 2026. As configurações abaixo não estão mais disponíveis. Se quiser ativá-los em sua organização, entre em contato com o representante de conta da Workfront:
  * O administrador do Workfront deve ter assinado o contrato de IA de geração da Adobe para sua organização

    Para obter mais informações sobre como assinar o contrato, consulte [Assinar o contrato da Adobe Gen AI](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md).
  * O administrador do Workfront deve ter ativado o Assistente de IA nas configurações do sistema da organização

    Para obter mais informações sobre como habilitar o Assistente de IA nas configurações do sistema, consulte [Habilitar ou desabilitar o Assistente de IA](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md).

## Considerações ao usar o Preenchimento de formulário fornecido pela IA

Considere o seguinte ao usar o Preenchimento de formulário fornecido pela IA

* O Preenchimento de formulário de IA não substitui nenhum campo já preenchido.
* Os usuários não recebem sugestões de dados aos quais, de outra forma, não teriam acesso.
* Não há suporte para campos que dependem de dados calculados. Por exemplo, se o Campo A for um campo calculado e as opções do Campo B forem derivadas do Campo A, o Preenchimento de formulário não poderá preencher automaticamente o Campo B.

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## Habilitar Preenchimento de formulário fornecido pela IA para sua organização

>[!NOTE]
>
>O Preenchimento de formulário fornecido pela IA é ativado no nível da organização e não pode ser ativado ou desativado para usuários ou níveis de acesso específicos.

Para obter informações, consulte [Configurar preferências do sistema](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## Obter sugestões de um prompt de texto

O Preenchimento de formulário de IA pode sugerir valores de campo com base em texto, como emails. Você cola um bloco de texto e o Workfront processa o texto para sugerir valores de campo com base no texto.

Por exemplo, se o email incluir &quot;A data de vencimento é 1º de junho&quot; e o formulário de solicitação tiver um campo para data de vencimento, o Preenchimento do formulário de IA sugerirá 1º de junho para esse valor de campo.

Ao preencher um formulário, o Workfront também verifica solicitações anteriores para contextos semelhantes. Por exemplo, se o prompt mencionar que a solicitação é para um determinado cliente, o Workfront poderá localizar e inserir o endereço de faturamento desse cliente automaticamente, com base em solicitações anteriores.

Você pode colar no texto a ser aplicado a todo o formulário ou a uma única seção do formulário.

Para usar sugestões com base em um prompt de texto colado:

1. Comece a criar uma solicitação.

   Para obter instruções, consulte [Criar e enviar solicitações](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Para aplicar o prompt de texto a todo o formulário, clique no ícone de IA ![Ícone de IA](assets/request-prompt-icon.png) sob o nome do formulário.

   Ou

   Para aplicar o prompt de texto para uma única seção, clique no ícone de IA ![Ícone de IA](assets/request-prompt-icon.png) ao lado do nome da seção.

1. Cole o texto na caixa de prompt.
1. Clique em **Preencher o formulário**.

   O Workfront gera sugestões para o formulário.
1. Para cada sugestão de campo, selecione **Aceitar** ou **Rejeitar** para esse campo.

   ![Aceitar ou rejeitar sugestão](assets/accept-reject-suggestion.png)

   Ou

   Select **Aceitar tudo** ou **Rejeitar tudo** na parte superior da página para aceitar ou rejeitar todas as sugestões.

   >[!NOTE]
   >
   >Quaisquer sugestões não revisadas serão automaticamente aceitas quando você enviar a solicitação.
1. Clique em **Enviar** para enviar a solicitação.

### Exemplos de prompt de texto

Esses exemplos mostram solicitações para várias maneiras de a IA fazer referência a outros projetos.

#### Fazendo referência a uma campanha de cliente anterior

>[!BEGINSHADEBOX]

Crie uma solicitação de campanha semelhante à que fizemos para o lançamento do segundo trimestre da (empresa cliente), mas desta vez para a divisão Automotive. Manter o mesmo conjunto de entrega e perfil de público-alvo.

>[!ENDSHADEBOX]

#### Com base em um projeto existente

>[!BEGINSHADEBOX]

Use a mesma configuração que fizemos no início do projeto (nome do projeto) na primavera passada. Eu desejo executar uma campanha publicitária digital direcionada ao mesmo público executivo, mas com datas atualizadas para este trimestre.

>[!ENDSHADEBOX]

#### Reutilizar um estilo de um produto anterior

>[!BEGINSHADEBOX]

Prepare uma solicitação semelhante à campanha de promoção de verão (empresa cliente) que executamos no ano passado. Concentre-se nos ativos de redes sociais, mantenha o espanhol como idioma principal e ajuste o orçamento para US$ 75.000.

>[!ENDSHADEBOX]

#### Expandir um tipo de campanha mais antigo

>[!BEGINSHADEBOX]

Use a campanha de série de webinários (nome da campanha) do primeiro trimestre como referência. Quero o mesmo fluxo de trabalho de registro e ativos, mas desta vez o tópico é &quot;IA no Planejamento Financeiro&quot; e o público é de jovens profissionais.

>[!ENDSHADEBOX]

#### Repetição de uma solicitação para um produto diferente

>[!BEGINSHADEBOX]

Configure uma solicitação de campanha da mesma forma que o projeto de reformulação da marca (empresa cliente) que lidamos, mas substitua por (nova empresa cliente) como cliente. Mantenha todos os materiais de entrega alinhados à marca corporativa.

>[!ENDSHADEBOX]

#### Estilo narrativo com referências implícitas

>[!BEGINSHADEBOX]

Estamos planejando uma campanha semelhante aos anúncios de feriados sociais que fizemos no ano passado. O orçamento deve ser de cerca de 50 mil, a meta é a geração de leads e os resultados devem incluir os ativos do Instagram e do TikTok.

>[!ENDSHADEBOX]


## Obter sugestões com base em um documento do qual você fez upload

O Preenchimento de formulário fornecido pela IA pode preencher uma solicitação usando prompts ou sugerir valores de campo com base em um documento que você faz upload.

Esse tipo de sugestão também verifica solicitações anteriores para contextos semelhantes. Por exemplo, se o prompt mencionar que a solicitação é para um determinado cliente, o Workfront poderá localizar e inserir o endereço de faturamento desse cliente automaticamente, com base em solicitações anteriores.

### Proteções de upload de documento

#### Tipos de arquivo compatíveis

Os seguintes tipos de arquivos são compatíveis:

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>Imagem PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### Tamanho de arquivo suportado

Cada arquivo pode ter até 100 MB

#### Número de arquivos

É possível carregar até 50 arquivos (páginas, slides ou folhas).

>[!IMPORTANT]
>
>Os documentos são convertidos em uma série de imagens, cada uma considerada um arquivo separado.
>
>Por exemplo, você pode carregar um PowerPoint com 50 slides ou 5 documentos do Word com 10 páginas cada.

#### Tipos de campo compatíveis

Os tipos de campo do Workfront afetam se um determinado campo pode ser preenchido automaticamente.

<table>
<tr>
<td>O <b>Preenchimento de Formulário </b><br> com suporte fornecido pela IA pode preencher</td>
<td><b>Sem suporte</b> <br>O Preenchimento de Formulário fornecido pela IA não preenche</td>
</tr>
<tr>
<td>
<ul>
<li>Texto de linha única</li>
<li>Área de texto ou parágrafo</li>
<li>Campo de data</li>
<li>Caixa de seleção</li>
<li>Botões de opção</li>
<li>menus suspensos Single e Multi Select</li>
<li>Pesquisa externa</li>
<li>Pesquisa interna</li>
<li>Referência</li>
<li>Campos incorporados do Workfront Planning</li>
</ul>
</td>
<td><li>Typeahead</li>
</ul>
</td>
</tr>
</table>

#### Outras práticas recomendadas

Considere o seguinte ao fazer upload de um documento para o Preenchimento de formulário de IA:

* No momento, o Preenchimento de formulário de IA está otimizado para o alfabeto latino.
* Recomendamos usar um tamanho de texto de 8 pontos ou maior.
* O Preenchimento de formulário de IA pode ter dificuldades com imagens no documento, como imagens, gráficos, girados ou distorcidos e a contagem ou uso de motivos espaciais em objetos em imagens.
* Como sempre, recomendamos verificar a precisão dos resultados antes de enviar a solicitação.

### Carregar um documento para preencher uma solicitação automaticamente

Você pode carregar um documento para ser aplicado a todo o formulário ou a uma única seção do formulário.

1. Comece a criar uma solicitação.

   Para obter instruções, consulte [Criar e enviar solicitações](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Para aplicar o documento ao formulário inteiro, clique no ícone de IA ![Ícone de IA](assets/request-prompt-icon.png) sob o nome do formulário.

   Ou

   Para aplicar o documento a uma única seção, clique no ícone de IA ![Ícone de IA](assets/request-prompt-icon.png) ao lado do nome da seção.

1. Clique em **Carregar arquivos** e selecione o arquivo no gerenciador de arquivos.

   Ou

   Arraste o documento do gerenciador de arquivos para a caixa **Carregar arquivos para preencher automaticamente o formulário de solicitação**.
1. Clique em **Preencher o formulário** ou **Preencher a seção**.

   O Workfront gera sugestões para o formulário.
1. Para cada sugestão de campo, selecione **Aceitar** ou **Rejeitar** para esse campo.

   ![Aceitar ou rejeitar sugestão](assets/accept-reject-suggestion.png)

   Ou

   Select **Aceitar tudo** ou **Rejeitar tudo** na parte superior da página para aceitar ou rejeitar todas as sugestões.

   >[!NOTE]
   >
   >Quaisquer sugestões não revisadas serão automaticamente aceitas quando você enviar a solicitação.
1. Clique em **Enviar** para enviar a solicitação.

### Adicionar um link para outro objeto para preencher uma solicitação automaticamente

Você pode adicionar um link para um projeto, tarefa ou problema existente ao seu prompt para ser aplicado a todo o formulário ou a uma única seção do formulário.

1. Vá para um projeto, tarefa ou problema cujas informações você deseja incluir em uma nova solicitação e copie o link do objeto da linha de endereço do navegador para a área de transferência.

   O projeto, tarefa ou problema deve estar na mesma instância do Workfront que a solicitação.

1. Comece a criar uma solicitação.

   Para obter instruções, consulte [Criar e enviar solicitações](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Para aplicar informações de um objeto vinculado a todo o formulário, clique no **ícone de IA** ![ícone de IA](assets/request-prompt-icon.png) sob o nome do formulário.

   Ou

   Para aplicar as informações do objeto vinculado para uma única seção, clique no **ícone de IA** ![ícone de IA](assets/request-prompt-icon.png) ao lado do nome da seção.

1. Comece a adicionar o prompt e cole o link copiado do projeto, tarefa ou problema na janela de prompt.
1. (Condicional) Clique em **Aplicar ao formulário** ou **Aplicar à seção**.
1. Clique em **Preencher o formulário** ou **Preencher a seção**.

   O Workfront gera sugestões para o formulário.
1. Para cada sugestão de campo, clique nos ícones **Aceitar sugestão** ou **Rejeitar sugestão** para esse campo.

   ![Aceitar ou rejeitar sugestão](assets/accept-reject-suggestion.png)

   Ou

   Select **Aceitar tudo** ou **Rejeitar tudo** na parte superior da página para aceitar ou rejeitar todas as sugestões.

   >[!NOTE]
   >
   >Quaisquer sugestões não revisadas serão automaticamente aceitas quando você enviar a solicitação.
1. Clique em **Enviar** para enviar a solicitação.

## Solução de problemas

Se você não estiver recebendo as sugestões esperadas, talvez seja devido a um dos seguintes motivos:

* Você deve ter pelo menos um mês de dados de solicitação no sistema para que ele possa sugerir valores de campo de solicitações anteriores.
* Talvez você não tenha seguido as medidas de proteção de carregamento de documento ao carregar um documento do qual extrair sugestões. Para obter mais informações, consulte [Medidas de proteção para o carregamento de documentos](#document-upload-guardrails) neste artigo.
* O Preenchimento de formulário de IA pode preencher um valor de campo de pesquisa externo. No entanto, se o campo de pesquisa externo tiver uma dependência em um campo de fórmula, o AI não poderá recuperar as opções de campo com precisão e não preencherá esse valor de campo.


