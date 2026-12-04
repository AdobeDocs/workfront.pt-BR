---
title: Visão geral do tipo de registro entre espaços de trabalho
description: Você pode ativar os tipos de registro para serem globais ou conectáveis. Os tipos de registro global podem ser adicionados a vários espaços de trabalho a partir de um espaço de trabalho central ou principal no Adobe Workfront Planning, enquanto os tipos de registro conectáveis podem ser conectados a partir de outros espaços de trabalho que não os seus próprios.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: aeedd871-dcd3-4fb3-bfc5-99db3e7c9296
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/G0zsfMcj1dSM-QN3lPprt8rPSoG1Wli4lWqDzMiG3c4'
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: b0fe98167b8547ff05fc964e5d21593560b6e7bd
workflow-type: tm+mt
source-wordcount: '2078'
ht-degree: 0%
---
# Visão geral do tipo de registro entre espaços de trabalho

<span class="preview">As informações destacadas nesta página referem-se a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>


{{planning-important-intro}}

Você pode ativar recursos entre espaços de trabalho para um tipo de registro no Adobe Workfront Planning. Um tipo de registro entre espaços de trabalho pode ser referenciado ou acessado em mais de um espaço de trabalho.

>[!IMPORTANT]
>
>Sua organização deve comprar os seguintes pacotes para habilitar recursos entre espaços de trabalho para tipos de registro:
>
>Para configurar tipos de registro conectáveis:
>
>
>* Qualquer pacote do Workfront e qualquer pacote do Planning
>
>   Ou
>
>* Qualquer fluxo de trabalho e um pacote do Planning Prime ou Ultimate
>
>Para configurar tipos de registro global:
>
>* Qualquer pacote Workfront e um pacote Planning Plus
>     
>   Ou
>
>* Qualquer fluxo de trabalho e um pacote do Planning Prime ou Ultimate
>
>Para obter mais informações sobre o que está incluído em cada pacote do Workfront Planning, entre em contato com o representante de conta da Workfront.
>Para obter informações, consulte [Visão geral sobre acesso ao Adobe Workfront Planning](/help/quicksilver/planning/access/access-overview.md).

A seguir estão os recursos entre espaços de trabalho dos tipos de registro:

* **Tipos de registros globais**: os usuários podem adicionar tipos de registros globais a outros espaços de trabalho gerenciados por eles.

* **Tipos de registro conectáveis**: os usuários podem se conectar a este tipo de registro de outros espaços de trabalho.

Este artigo fornece uma visão geral dos tipos de registro entre espaços de trabalho. Para obter informações sobre como definir os recursos entre espaços de trabalho de um tipo de registro, consulte [Configurar recursos entre espaços de trabalho para tipos de registro](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).

## Visão geral dos tipos de registro global

Os tipos de registro global podem ser adicionados a vários espaços de trabalho a partir de um espaço de trabalho central ou principal no Workfront Planning.

Ao implementar o Workfront Planning para uma organização de várias equipes com workflows comuns, talvez seja necessário definir uma estrutura coesa e metadados para os principais tipos de registro (como Campanhas ou Materiais de entrega) que podem ser adicionados aos espaços de trabalho de cada equipe para capturar e gerenciar o trabalho.

Você também pode precisar do trabalho de cada equipe para acumular-se em um nível central.

Nesse fluxo de trabalho, você pode garantir que as equipes capturem seu trabalho de forma consistente ao desbloquear a visibilidade entre equipes, sem a necessidade de adicionar tudo a um espaço de trabalho, ou todos na organização a cada espaço de trabalho. Você pode usar tipos de registro global para fazer isso.

Para usar tipos de registro global, faça o seguinte:

1. Em um espaço de trabalho gerenciado, configure um tipo de registro para ser global.

   Um gerente de espaço de trabalho pode conceder permissões a usuários com uma licença Standard ou a equipes, grupos, funções e empresas para adicionar um tipo de registro escolhido a um espaço de trabalho gerenciado por eles.

   O tipo de registro original existirá em seu espaço de trabalho original, mas ficará visível em outros espaços de trabalho.

   Para obter informações, consulte [Configurar recursos entre espaços de trabalho para tipos de registro](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).
1. Adicione um tipo de registro a um espaço de trabalho secundário a partir de um existente que foi configurado como um tipo de registro global.

   O tipo de registro existirá nos seguintes espaços de trabalho:

   * Seu espaço de trabalho original, onde foi designado como um tipo de registro global.
   * Um espaço de trabalho secundário.

   Para obter informações, consulte [Adicionar tipos de registro existentes de outro espaço de trabalho](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).

   As seções a seguir descrevem considerações sobre os tipos de registros globais e como eles funcionam em seus espaços de trabalho originais ou secundários.

### Considerações sobre os tipos de registro global em seu espaço de trabalho primário original

O tipo de registro configurado para ser global tem as seguintes propriedades:

* Todas as informações (aparência, campos originais) só podem ser editadas no espaço de trabalho original.

* Você pode executar as seguintes ações no tipo de registro global a partir de seu espaço de trabalho original:

  * Editar

    A edição de um tipo de registro global inclui a edição de sua aparência, recursos entre espaços de trabalho e todos os campos criados no espaço de trabalho original.
  * Compartilhá-lo

    O compartilhamento de um tipo de registro adiciona usuários ao espaço de trabalho e também compartilha os registros com esses usuários.
  * Excluí-lo

    Você só poderá deletar um tipo de registro global de seu espaço de trabalho original depois de deletar todas as instâncias de if de todos os espaços de trabalho secundários em que ele foi adicionado.

    Para obter mais informações, consulte [Excluir tipos de registros](/help/quicksilver/planning/architecture/delete-record-types.md).
  * Torná-lo conectável de outros espaços de trabalho
  * Criar e gerenciar formulários de solicitação
  * Criar e gerenciar automações
  * Criar e gerenciar regras de negócios

* Os registros a seguir são exibidos no espaço de trabalho Principal de um tipo de registro global:

  * Registros adicionados pelo tipo de registro global no espaço de trabalho Principal
  * Registros adicionados de tipos de registros globais nos espaços de trabalho secundários onde foram adicionados

    Os registros adicionados de um espaço de trabalho secundário são totalizados e exibidos no espaço de trabalho principal. Todos os membros do espaço de trabalho primário original obtêm permissões de Exibição para eles e os registros ficam visíveis para eles somente no espaço de trabalho Primário, mesmo quando eles não têm permissões para o espaço de trabalho secundário.
* Existem os seguintes cenários para o tipo de permissões que você tem para os registros exibidos no espaço de trabalho principal, dependendo de onde eles foram adicionados:

  * Você tem as mesmas permissões para os registros criados no espaço de trabalho Principal que tem para o espaço de trabalho e para o tipo de registro global original.
  * Você tem as mesmas permissões para os registros criados em um espaço de trabalho secundário que tem para o espaço de trabalho secundário e para o tipo de registro global nesse espaço.

  <!--
    Removed this as this was too confusing: 
    * When the original global record type is added to multiple secondary workspaces, users gain the following visibility to the records added to the global record types: 
        * Members of the original workspace automatically gain View permissions to all records added from any workspace, even if they are  not members of those workspaces. They can view these records in the following workspaces, only if they are a member of these following workspaces: 
            * The primary workspace
            * The secondary workspace where the records were added. Secondary workspace members can view only records from workspaces where they are a member.
    -->

* Os tipos de registro conectados a um tipo de registro global se tornarão disponíveis para conexão a partir dos espaços de trabalho em que esse tipo de registro for adicionado.

  Por exemplo, se você tiver um tipo de registro global do Campaign que tenha uma conexão com um tipo de registro Regiões e adicionar o tipo de registro Campanha a um espaço de trabalho secundário, as Regiões se tornarão conectáveis entre espaços de trabalho do espaço de trabalho secundário. Os membros do espaço de trabalho secundário agora podem criar campanhas e vinculá-las a regiões.

* Os campos criados para um tipo de registro global do espaço de trabalho original são visíveis em todos os espaços de trabalho em que o tipo de registro é adicionado.

  Você pode adicionar até 500 campos a um tipo de registro no espaço de trabalho principal.

  É possível editar configurações de campo somente no espaço de trabalho original.

  As configurações dos campos criados no espaço de trabalho original são somente leitura nos espaços de trabalho secundários para todos os membros, independentemente de suas permissões no espaço de trabalho secundário.

  Os gerentes de espaço de trabalho secundário não podem modificar as configurações de campo para campos configurados no espaço de trabalho original. Somente os gerentes de espaço de trabalho do espaço de trabalho original podem modificar as configurações de campo no espaço de trabalho original.

  <span class="preview">Os campos criados para os tipos de registro global em seus espaços de trabalho secundários não estão visíveis no espaço de trabalho primário.</span>

### Considerações sobre tipos de registro global em um espaço de trabalho secundário

* Colaboradores secundários de espaço de trabalho obtêm permissão do Contribute para o tipo de registro global no espaço de trabalho de sua equipe. Eles podem adicionar e gerenciar registros nela a partir do espaço de trabalho secundário.

* Os visualizadores secundários do espaço de trabalho obtêm a permissão Exibir para o tipo de registro global no espaço de trabalho de sua equipe. Eles não podem adicionar e gerenciar registros nele.

* Os gerenciadores de espaço de trabalho secundário podem executar as seguintes ações adicionais no tipo de registro adicionado de um tipo de registro global em um espaço de trabalho secundário:

  * Excluí-lo.

    A exclusão do tipo de registro de um espaço de trabalho secundário o remove apenas do espaço de trabalho secundário. Os registros adicionados a ele a partir do espaço de trabalho secundário também são excluídos do espaço secundário. Os registros adicionados ao espaço secundário permanecem no espaço de trabalho primário. Isso não exclui o tipo de registro de seu espaço de trabalho original ou de qualquer outro espaço de trabalho secundário ao qual ele tenha sido adicionado.

    Para obter mais informações, consulte [Excluir tipos de registros](/help/quicksilver/planning/architecture/delete-record-types.md).

  * Compartilhá-lo

    Ao compartilhar um tipo de registro global em um espaço de trabalho secundário, o seguinte também ocorre:

    * Os usuários são adicionados ao espaço de trabalho com permissões de Exibição.
    * Os usuários recebem as mesmas permissões para todos os registros do tipo de registro global no espaço de trabalho secundário.
  * Compartilhar as exibições dos tipos de registro.

    Não é possível compartilhar uma exibição publicamente de um tipo de registro global em um espaço de trabalho secundário. Você só pode compartilhar exibições internamente de um espaço de trabalho secundário. Você pode compartilhar uma exibição interna e publicamente para um tipo de registro global em seu espaço de trabalho original.

    Para obter informações, consulte [Compartilhar modos de exibição](/help/quicksilver/planning/access/share-views.md).

  <div class="preview">

  * Criar e gerenciar regras de negócios

    As regras de negócios adicionadas a um tipo de registro no espaço de trabalho secundário se aplicam somente aos registros deste espaço de trabalho.

  </div>

  <div class="preview">

  * Adicionar novos campos

    Os campos existem somente no espaço de trabalho secundário e não estão visíveis em nenhum outro espaço de trabalho.

    Você pode adicionar até 100 campos locais a um tipo de registro no espaço de trabalho secundário.

    Uma view compartilhada no espaço de trabalho secundário não estará acessível em nenhum outro espaço de trabalho se contiver campos criados nesses espaços de trabalho.

    Somente os campos criados no espaço de trabalho principal ficam visíveis em outros espaços de trabalho.

  </div>



<!--
These two capabilities will come later - and edit some of the bullets below after these capabilities are released:
 
* Add request forms to it
* Add automations to it
-->

* Nenhum usuário pode executar as seguintes ações em um tipo de registro global em um espaço de trabalho secundário:

  * Editar

    Não é possível editar a aparência, os recursos entre espaços de trabalho ou os campos adicionados a partir do espaço de trabalho original.
  * Criar e gerenciar automações
  * Criar e gerenciar formulários de solicitação

    Você pode criar registros para um tipo de registro secundário usando um formulário de solicitação da página de tipo de registro secundário ou indicando especificamente para qual espaço de trabalho o registro deve ser salvo ao preencher um formulário de solicitação criado para o tipo de registro global principal e atualizar o campo do Workspace.
    Para obter informações, consulte [Enviar solicitações do Adobe Workfront Planning para criar registros](/help/quicksilver/planning/requests/submit-requests.md).


* Os registros adicionados em um espaço de trabalho secundário ficam visíveis nos seguintes espaços de trabalho, quando você tem permissões de Exibição ou superiores para esses espaços de trabalho:

  * O local secundário onde foram adicionados
  * O espaço de trabalho primário original do tipo de registro global

* Existem os seguintes cenários para acessar registros criados em espaços de trabalho secundários:

  * Se você tiver permissões Gerenciar no espaço de trabalho original e não tiver permissões em um espaço de trabalho secundário, poderá exibir registros adicionados dos espaços de trabalho secundários no espaço de trabalho original, mas não poderá gerenciá-los no espaço de trabalho original.
  * Se você tiver permissões Gerenciar nos espaços de trabalho original e secundário, poderá gerenciar os registros do espaço de trabalho original do tipo de registro global e do espaço de trabalho secundário em que eles foram adicionados.
  <!--
    not anymore: * You can view the records in additional secondary workspaces where the global record type is added only if you have View permissions to those workspaces
    -->
* Não é possível compartilhar exibições publicamente de um tipo de registro global em um espaço de trabalho secundário.

### Acesso às conexões de um tipo de registro global

* Os tipos de registro conectados ao tipo de registro global no espaço de trabalho original tornam-se visíveis a partir de outros espaços de trabalho em que o tipo de registro global é adicionado e ficam disponíveis para conexões a partir dos espaços de trabalho secundários em que o tipo de registro global é adicionado.

<div class="preview">

* Quando dois tipos de registros globais conectados são adicionados a um espaço de trabalho secundário, você pode desativar a conectividade entre espaços de trabalho e ainda vincular registros localmente.

  Cada tipo de registro secundário exibe somente seus próprios registros para ambos os tipos de registro e pode conectá-los uns aos outros. Os registros do espaço de trabalho global e de outros espaços de trabalho secundários não são mais exibidos.

</div>

### Acesso à API de um tipo de registro global

Ao adicionar registros a um tipo de registro global de um espaço de trabalho secundário usando a API do Workfront Planning, o sistema verifica se o usuário tem acesso para criar registros no espaço de trabalho original do tipo de registro global.

Os seguintes casos existem:

* Se o usuário tiver acesso, o registro será criado no espaço de trabalho original dos tipos de registro global.

* Se o usuário não tiver acesso, ele receberá um erro de que não tem acesso ao espaço de trabalho original do tipo de registro global e precisa fornecer a ID do espaço de trabalho onde tem acesso para criar registros.

## Visão geral dos tipos de registro conectáveis

É possível conectar-se a um tipo de registro definido como conectável a partir de qualquer espaço de trabalho gerenciado.

Suas equipes podem precisar de seus registros vinculados a tipos de registros de outros espaços de trabalho ou visualizar informações capturadas em registros que pertencem a registros em outros espaços de trabalho. Você pode obter essa configuração designando um tipo de registro como conectável.

Para usar tipos de registro conectáveis, faça o seguinte:

1. Configure um tipo de registro para ser conectável em um espaço de trabalho específico.

   Um gerenciador de espaço de trabalho pode selecionar a quais espaços de trabalho um tipo de registro designado está disponível para conexão.

   O tipo de registro original existirá em seu espaço de trabalho original e poderá ser acessado para conexão de outro espaço de trabalho.

   >[!TIP]
   >
   >Somente os administradores do sistema podem designar um tipo de registro para ser conectável de todos os espaços de trabalho no sistema. Todos os outros gerentes de espaço de trabalho podem designar espaços de trabalho específicos a partir dos quais se conectar ao tipo de registro.
   >
   >Para obter informações, consulte [Configurar recursos entre espaços de trabalho para tipos de registro](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md).
1. Conecte-se a um tipo de registro designado como conectável de outro espaço de trabalho que você gerencia.

   Para obter informações, consulte [Tipos de registro de conexão](/help/quicksilver/planning/architecture/connect-record-types.md).
