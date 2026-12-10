---
title: Introdução ao Adobe Workfront Planning Designer
description: Você pode usar o Adobe Planning Designer alimentado por IA para configurar facilmente seus espaços de trabalho e estruturas de dados. O Planning Designer permite criar e configurar espaços de trabalho, definir campos e fórmulas, gerenciar registros, revisar o histórico de alterações e criar exibições personalizadas. Seja usado diretamente ou por meio do Assistente de IA ou do CX Enterprise Coworker, o Planning Designer fornece um ambiente flexível e eficiente para criar e manter informações estruturadas e conectadas.
recommendations: noDisplay, noCatalog
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
exl-id: ba7a4b04-5faa-41b6-86d0-4d0ce946ad1e
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/YZRzcl8ymUo85jplCgKOx-qI83Gqa4CUI6saxfijtec'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1690'
ht-degree: 5%
---
# Introdução ao Adobe Workfront Planning Designer

<!--remove the Beta tags in the screen shots on this page when this is released to GA - maybe March 2, 2026-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

>[!IMPORTANT]
>
>O Planning Designer está disponível no momento para todos os clientes no Beta.
>
>As informações contidas neste artigo referem-se ao Planejamento do Adobe Workfront, um recurso adicional do Adobe Workfront.
>
>Para obter uma lista dos requisitos para acessar o Planejamento do Workfront, consulte [Visão geral do acesso ao Planejamento do Adobe Workfront](/help/quicksilver/planning/access/access-overview.md).
> 
>Para obter informações gerais sobre o Workfront Planning, consulte [Introdução ao Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

Você pode usar o Adobe Planning Designer alimentado por IA para configurar facilmente seus espaços de trabalho e estruturas de dados.

Com o Planning Designer, você pode criar e configurar espaços de trabalho, definir campos e fórmulas, gerenciar registros, revisar o histórico de alterações e criar exibições personalizadas.

Seja usado diretamente ou se você quiser acessar seus recursos por meio do Assistente de IA ou do CX Enterprise Coworker, o Planning Designer no Workfront Planning oferece um ambiente flexível e eficiente para criar e manter informações estruturadas e conectadas.

Para obter informações sobre o Workfront Planning, consulte os seguintes artigos:

* [Informações gerais e índice de artigo para o Adobe Workfront Planning](/help/quicksilver/planning/planning-information.md)
* [Introdução ao Planejamento do Adobe Workfront](/help/quicksilver/planning/general/planning-overview.md)
* [Visão geral de acesso do Planejamento do Adobe Workfront](/help/quicksilver/planning/access/access-overview.md)

Para obter informações sobre o Assistente de IA e Colaborador no Planning, consulte os seguintes artigos:

* [Visão geral do Assistente de IA do Planejamento do Adobe Workfront](/help/quicksilver/planning/general/planning-ai-assistant-overview.md)
* [Visão geral do Adobe Workfront Planning CX Enterprise Coworker](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)

>[!IMPORTANT]
>
>A partir de setembro de 2026, o Assistente de IA está fazendo a transição para o CX Enterprise Coworker, uma interface conversacional para concluir o trabalho.
>
>O Assistente de IA não estará disponível após 15 de abril de 2027.
>Para obter informações sobre o Colaborador, consulte [Visão geral do CX Enterprise Coworker no Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).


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
<p>Qualquer pacote do Workfront ou Workflow com um pacote do Planning</p>
<p>Qualquer planejamento quando adquirido como um produto independente</p>
   </td> </tr>
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licença do Adobe Workfront</p></td> 
   <td><p>Workflow Standard</p> 
   <p>Os administradores do Workfront devem habilitar o Planning Designer para sua organização</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Licença do Planning</p></td> 
   <td><p>Planejamento padrão</p> 
   <p>Os administradores do Workfront devem habilitar o Planning Designer para sua organização</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Configuração do nível de acesso</p></td> 
   <td> <p>Você deve adicionar um Workflow e um tipo de licença do Planning ao nível de acesso quando tiver um Workflow e um pacote do Planning</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Permissões de objeto</p></td> 
   <td>   <p>Gerenciar permissões para um espaço de trabalho</a> </p>  
   <p>Os administradores do sistema têm permissões para todos os espaços de trabalho, incluindo aqueles que não criaram</p>  
   </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>Requisitos adicionais</p></td> 
   <td>   <p>Um contrato Beta assinado para o Planning Designer </p>

<!--
take this line out when this is removed from beta
-->
</td> 
  </tr> 
</tbody> 
</table>

Para obter mais informações sobre requisitos de acesso do Workfront, consulte [Requisitos de acesso na documentação do Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Habilitar o Planning Designer para sua organização

Como Administrador do Sistema, você pode ativar o Planning Designer Beta para sua organização. Depois que essa configuração for ativada, todos na instância do Workfront poderão exibir os recursos do Planning Designer em sua área do Planning.

1. Faça logon como administrador do Workfront.
1. Clique no **Menu Principal** ![Ícone do Menu Principal](assets/main-menu-shell.png) e em **Instalação**.
1. (Opcional) Vá para **Sistema** > **Preferências** > **Preferências de IA**.
1. (Opcional) Ative **Habilitar IA**.
1. (Obrigatório) Ative a configuração **Aceitar Betas de IA**, se não estiver habilitada.
1. (Obrigatório) Ative a configuração **Planning Designer**, se ela não estiver habilitada.

   >[!NOTE]
   >
   >A aceitação do Contrato de IA não é necessária para usar o Planning Designer na versão beta.
   >
   >As opções **Aceitar AI Betas** e **Planning Designer** estão ativadas por padrão, mas você deve aceitar o contrato do Beta para usar o Planning Designer.

   ![Configuração do Planning Designer nas Preferências do Sistema](assets/ai-preferences-with-planning-designer-accepted-agreement.png).

1. (Condicional e obrigatório) Se você não aceitou o Contrato do Beta, clique em **Revisar Contrato do Beta**, leia o contrato e clique em **Aceitar**.

1. Clique em **Salvar**.

   Os recursos do Planning Designer para criar ou editar espaços de trabalho agora estão disponíveis para todos os usuários em sua organização que podem acessar o Planning.

<!--

## Turn off the Planing Designer for your organization

After your Workfront administrator accepts the AI Assistant agreement, the Planning Designer is turned on for everyone in your organization, by default. 

To turn it off: 

1. Log in to Workfront as a System Administrator. 
1. Click **Main Menu** ![Main menu icon](assets/main-menu-shell.png) in the upper-left corner of the screen, then click **Setup**.
1. Click **System** >  in the left panel, then go to the **AI preferences** area.
1. Turn off the **Planning Onboarding** setting.
1. Click **Save**.

    This removes the Planning Designer for all users in the system.

-->

<!--

## Enroll in the Closed Beta program for the Planning Designer

Currently, you can request to participate in the Closed Beta program for the Planning Designer by sending us an email to sargism@adobe.com.

After we receive the email, our Engineering team will turn on the Planning Designer in your Workfront instance. 

>[!IMPORTANT]
>
>Your company must first accept the AI Assistant agreement before the Planning Designer is available in your system. 

-->

## Enviar feedback sobre o Planning Designer

Você pode enviar feedback sobre o Planning Designer durante o programa beta.

1. Faça logon no Workfront, clique no ícone **Menu Principal** ![Menu principal Linhas](assets/lines-main-menu.png) no canto superior esquerdo e clique em **Planning**.

   A área **Planning** é aberta.

1. Clique em **Criar com IA**. <!--update this tag name when they change it-->

   A janela **Planning Designer** é aberta.

1. Clique em **Enviar feedback aqui**, na parte inferior da página.
1. Adicione seu feedback no espaço fornecido e clique em **Enviar**.
Seu feedback é enviado às equipes de engenharia e de produtos.

## Considerações sobre o Planning Designer

* Não é necessário habilitar o contrato de IA antes de acessar o Planning Designer.

* Você deve assinar o contrato do Beta para acessar o Planning Designer.

<!--
Sargis and Ashot  said these are not required: 

* To use the Planning Designer, you first need to enable AI for your organization. The following must be in place for the AI features to be available to everyone in your organization:

    * Workfront must make the AI features available for your organization.

        For details, see [Prerequisites to AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
    * After Workfront makes the AI features available for your organization, the main Workfront administrator can access it. 

        For information, see [Configure basic information for your system](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md). 
    * The Workfront administrator must accept the Gen AI agreement, and then turn on AI and the Planning Designer for your organization. 

        For more information, see [Enable or disable AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md). 

-->

* O administrador do Workfront deve ativar o Planning Designer para sua organização. Depois disso, o Planning Designer estará disponível para todos os usuários, por padrão.
* Se sua organização tiver assinado um contrato de IA, as ações executadas pelo Planning Designer também poderão ser executadas pelo Assistente de IA, quando você o usar na área do Planning.
* Você também pode usar o CX Enterprise Coworker para acessar recursos semelhantes.
* As ações executadas pelo Assistente de IA ou Colaborador na área de Planejamento ou aquelas executadas pelo Planning Designer estão no contexto das suas permissões do Workfront Planning e do seu nível de acesso ao Workfront.

  Para obter informações, consulte os seguintes artigos:

  * [Visão geral das permissões de compartilhamento no Planejamento do Adobe Workfront](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [Visão geral dos tipos de licença ao usar o Planejamento do Adobe Workfront](/help/quicksilver/planning/access/license-type-overview.md)

* As alterações feitas pelo Assistente de IA, Colaborador ou pelo Planning Designer em nome do usuário são rastreadas no painel de histórico do registro.

* As ações realizadas pelo Planning Designer são permanentes e podem ser irreversíveis. Por exemplo, a exclusão de um campo não pode ser revertida. Revise todas as ações propostas pela Designer antes de aceitá-las.

  >[!IMPORTANT]
  >
  >Ao criar, atualizar ou excluir um objeto por meio do Planning Designer, o prompt solicitará uma confirmação apenas para as ações que forem irreversíveis. Por exemplo, a exclusão de um tipo de registro ou de um espaço de trabalho é irreversível. A exclusão de um registro não é permitida. O Planning Designer solicitará confirmação apenas quando tentar excluir um tipo de registro ou espaço de trabalho.

* Quando você cria espaços de trabalho e tipos de registro usando o Planning Designer, as exibições e os campos também são criados automaticamente.

## Funcionalidade atualmente disponível para o Planning Designer

Você pode usar o Planning Designer, o AI Assistant ou o Colaborador para executar qualquer uma das seguintes ações:

* Criar e configurar espaços de trabalho

* Editar espaços de trabalho

* Criar tipos de registro, incluindo definição e adição de tipos de registro global a espaços de trabalho

* Criar campos ou campos de fórmula

* Criar, excluir, duplicar e restaurar registros

* Editar, atualizar, anexar um campo em um registro

* Vincular registros a outros registros

* Acessar histórico de alterações de registro

* Criar exibições personalizadas

* Criar registros importando um documento

  Por exemplo, você pode fazer upload de uma imagem de um organograma em sua empresa e o Planning Designer pode criar um espaço de trabalho com base nele.

  A criação de objetos a partir de um documento importado está disponível somente no Planning Designer, e não no AI Assistant.

  >[!IMPORTANT]
  >
  >Embora sejam compatíveis com tipos de arquivo .XLSX, eles não podem ser usados para importação de registros em larga escala por meio do Planning Designer.
  >Se você precisar importar um número substancial de registros no momento, recomendamos que faça isso usando os recursos manuais disponíveis no Planning.
  >
  >Para obter mais informações, consulte [Criar registros importando informações de um arquivo CSV ou do Excel](/help/quicksilver/planning/records/import-file-to-create-records.md).
  >Para obter limitações de tipo de arquivo, consulte a seção &quot;Obter sugestões com base em um documento que você carregou&quot; no [Use o Preenchimento de Formulário fornecido pela IA para preencher uma solicitação usando prompts ou documentos](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).


  <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

## Criar ou atualizar objetos usando o Planning Designer

Você pode criar ou atualizar objetos no Workfront Planning usando o Planning Designer, o AI Assistant ou o Co-worker, a menos que especificado de outra forma.

>[!TIP]
>
>Recomendamos pesquisar um espaço de trabalho existente antes de começar a criar o mesmo. O Planning Designer pode exibir uma mensagem de erro se um espaço de trabalho já existir.


1. Faça logon no Workfront, clique no ícone **Menu Principal** ![Menu principal Linhas](assets/lines-main-menu.png) no canto superior esquerdo e clique em **Planning**.

   A área **Planning** é aberta. <!--update screen shot when they change the name of the button-->

   ![Botão Criar com IA na página Espaços de trabalho](assets/design-with-ai-button-on-workspaces-page.png)

1. Clique em **Criar com IA** ou clique em **Criar espaço de trabalho**. Em seguida, use a janela de prompt na parte superior para indicar que tipo de espaço de trabalho você deseja criar. <!--update this when they change it to Generate with AI-->

   A janela **Planning Designer** é aberta. <!--remove the Beta tag here when this removes from Beta-->

   ![Janela do Planning Designer](assets/planning-designer-window.png)

1. No espaço fornecido, comece a digitar os prompts do Assistente do Planning Designer AI e, em seguida, clique em Inserir quando terminar.

   <!--add screen shot-->

   Por exemplo, você pode digitar prompts semelhantes aos abaixo:

   * Crie e configure um espaço de trabalho com cinco tipos de registro para gerenciar campanhas

   * Criar campanhas de marketing para cada mês do ano atual

   * Adicionar um campo de campanha para o Status do espaço de trabalho de Design de marketing

   * Excluir todos os registros em um Status de Obsoleto

   * Atualizar todas as campanhas do Planning para um status Ativo

   * Conectar campanhas a personalidades no espaço de trabalho de Design de marketing

   * Exibir o histórico de alterações para a campanha &quot;Dia dos namorados&quot;

   * Crie uma exibição de linha do tempo para campanhas no espaço de trabalho de Design de marketing

   * Criar registros importando um documento. A criação de registros a partir de um documento importado está disponível somente no Planning Designer, e não no AI Assistant.

   <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

1. Depois de receber uma resposta bem-sucedida, siga os links fornecidos na área de prompt para criar, atualizar ou revisar o objeto de sua solicitação.

   Quando você concorda em criar os objetos, as alterações são exibidas à direita da área de prompt.

   Você pode exibir espaços de trabalho, tipos de registro, campos, exibições e registros na área de visualização à direita do prompt.

   >[!TIP]
   >
   >Alguns objetos são criados imediatamente, sem necessidade de confirmação.

1. (Opcional) Digite prompts adicionais para editar ainda mais seus objetos.
1. (Opcional) Clique no **ícone Mostrar ou ocultar tela de visualização** ![ícone Ocultar ou mostrar tela de visualização](assets/hide-show-preview-screen-in-planning-designer.png) para abrir ou fechar a tela de visualização à direita.
1. Clique no **ícone Abrir espaço de trabalho em nova guia** ![ícone Abrir espaço de trabalho em nova guia](assets/open-workspace-on-new-tab-icon.png) para abrir o espaço de trabalho que você está atualizando em uma nova guia.
1. Clique no ícone **Fechar** **X** para fechar o Planning Designer e abrir a área Espaços de Trabalho.
1. (Opcional) Para editar um espaço de trabalho, siga um destes procedimentos:

   * Abra o espaço de trabalho e faça alterações manualmente. Para obter informações, consulte [Editar espaços de trabalho](/help/quicksilver/planning/architecture/edit-workspaces.md).
   * Abra o espaço de trabalho e clique em **Editar com IA**. Isso abre a Designer do Planning. Repita as etapas acima para usar a IA e fazer mais alterações no espaço de trabalho.


