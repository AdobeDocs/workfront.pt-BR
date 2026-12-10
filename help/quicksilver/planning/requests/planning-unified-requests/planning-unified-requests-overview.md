---
title: Visão Geral das Solicitações Unificadas do Adobe Workfront Planning
description: As solicitações unificadas são uma experiência de formulário de solicitação única no Workfront. Use-a para coletar solicitações de trabalho, direcioná-las para o local certo e controlar quem pode ver, compartilhar e agir em cada solicitação.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '987'
ht-degree: 2%
---

# Visão geral das solicitações unificadas do Adobe Workfront Planning

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">As informações nesta página se referem a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

A entrada unificada é uma experiência de formulário de solicitação única no Workfront. Use-a para coletar solicitações de trabalho, direcioná-las para o local certo e controlar quem pode ver, compartilhar e agir em cada solicitação.

## O que a ingestão unificada faz

- **Um formulário pode criar diferentes objetos de trabalho.** Um único formulário de solicitação pode criar um projeto, uma tarefa ou um problema, com base no roteamento que você configura. Não é mais necessário um formulário separado para cada tipo de objeto.
- **Trabalho do Forms em vários módulos.** Ao criar um formulário, você escolhe o módulo, Workflow ou Planning. Os formulários de fluxo de trabalho criam objetos de trabalho do Workfront. Os formulários do Planning criam registros em um tipo de registro.
- **O acesso é controlado por formulário e por solicitação.** Você decide quem pode gerenciar um formulário, quem pode enviá-lo e quem pode exibir, contribuir ou gerenciar cada solicitação enviada.

## Principais recursos

### Campos e configurações de campo

Os administradores podem criar novos campos diretamente no construtor de formulários de entrada. Novos campos também aparecem na biblioteca de campos no construtor de formulários personalizado.

Todos os tipos de campos são compatíveis, exceto estes:

- Conexão do planejamento
- Rollup
- Rollup de linha única
- Documentos

Os administradores podem usar as configurações de campo disponíveis no construtor de formulários personalizado para cada tipo de campo compatível. Algumas configurações podem não estar disponíveis para alguns tipos de campo.

### Construtor de lógica

Os administradores podem criar lógica de formulário avançada em um construtor baseado em interface do usuário, sem a necessidade de sintaxe de expressão calculada. O construtor é compatível com estes tipos lógicos:

| Tipo lógico | O que faz |
| --- | --- |
| Validação | Verifica valores e mostra uma mensagem de erro personalizada quando as condições não são atendidas |
| Capacidade de edição | Torna um campo editável ou somente leitura |
| Valor padrão | Sugere valores padrão válidos para o campo e seu tipo |
| Formatação | Aplica um estado de cor (negativo, positivo, informativo, aviso) e estilos de texto (negrito, itálico, sublinhado) |
| Exibir / ignorar | Mostra ou ignora campos com base em condições |

O construtor de lógica é compatível com campos de escolha, data e digitação antecipada. A lógica de formulário existente é migrada para o novo modelo lógico.

### Criação e roteamento de objetos

Em **Configurações → Criação e roteamento de objetos**, o administrador escolhe o que uma solicitação enviada cria: um único projeto, uma única tarefa ou um único problema. As configurações exibidas dependem dessa escolha. Consulte Criar um formulário de solicitação unificado (unified-input-create-request-form.md) para obter as etapas completas.

### Compartilhamento e permissões

**Solicitar níveis de acesso**

| Nível | O que a pessoa pode fazer |
| --- | --- |
| Exibir | Exibir a solicitação e comentar sobre ela |
| Contribuir | Exibir, editar e comentar |
| Gerenciar | Tudo o que o Contribute permite, além de excluir a solicitação |

- Os administradores podem definir a permissão padrão que os remetentes recebem ao criar uma solicitação. Por padrão, os solicitantes recebem acesso de Gerenciar às próprias solicitações ou ao nível configurado pelo administrador.
- Administradores podem visualizar todas as solicitações e ter acesso de gerenciamento a todas elas.
- Os remetentes e usuários com acesso suficiente podem compartilhar uma solicitação com usuários, equipes, funções, grupos e empresas específicos. As pessoas podem compartilhar uma solicitação somente em seu próprio nível de acesso ou abaixo dele:
  - Os usuários da exibição podem compartilhar com o acesso de Exibição.
  - Os usuários do Contribute podem compartilhar com a Visualização ou o Contribute.
  - Gerenciar usuários pode compartilhar com Exibir, Contribute ou Gerenciar.
- Os usuários com acesso de Gerenciamento a um tipo de registro do Planning herdam o acesso de Gerenciamento ao formulário de entrada e às solicitações enviadas por meio dele.

**Quem pode criar e enviar formulários**

- Os usuários padrão que podem gerenciar um tipo de registro podem criar formulários para ele. Os criadores obtêm acesso de Gerenciamento automaticamente aos formulários que criam.
- Usuários Light/Team e usuários Free (colaborador) não podem criar ou gerenciar formulários. Eles podem pesquisar e enviar formulários compartilhados com eles.
- Usuários externos (pessoas sem uma conta do Workfront) podem enviar somente por meio de um link público. Eles não podem procurar formulários.

**Compartilhamento público para formulários de fluxo de trabalho**

Um formulário de fluxo de trabalho pode ser compartilhado com um link público &quot;Qualquer pessoa com o link&quot;, para que pessoas fora do Workfront possam enviá-lo. Como os remetentes públicos são anônimos, cada campo no formulário deve ser um campo que uma pessoa externa possa preencher. O Workfront bloqueia o compartilhamento público, ou o salvamento, se o formulário contiver qualquer um dos seguintes:

- Campos calculados
- Pesquisas internas
- Pesquisas externas
- Referências de campo nativo
- Campos de conexão ou de referência de planejamento (referências de tipo de registro são permitidas)
- Campos privados (somente administrador), incluindo qualquer campo dentro de uma seção somente administrador

Quando um formulário é bloqueado, o Workfront lista os campos que serão removidos. O compartilhamento interno está sempre disponível. Os formulários de entrada de planejamento mantêm suas regras de compartilhamento público existentes.

O compartilhamento público de formulários de fluxo de trabalho só estará disponível se estiver habilitado para o seu ambiente.

### Aprovações e comentários

Um formulário pode incluir aprovadores. Cada solicitação enviada por meio dele é enviada a esses aprovadores para revisão. Somente os aprovadores designados podem aprovar uma solicitação. Permissões mais altas, incluindo o acesso de administrador, não conferem direitos de aprovação. Os comentários seguem o acesso de solicitação, para que qualquer pessoa com acesso de Visualização ou superior possa fazer comentários.

### Lista de solicitações e status

A nova lista de solicitações rastreia solicitações em andamento. Ela é compatível com status de solicitação de problemas herdados, incluindo status personalizados, mapeados de um para um. Filtrar, agrupar, classificar e formatar todo o trabalho no campo de status. Os usuários podem adicionar campos de tarefa na lista de solicitações enviada, e os campos de projeto, problema e tarefa são combinados em um conjunto de campos de Fluxo de trabalho no gerenciador de colunas.

## Limites conhecidos e trabalho em curso

- Os campos de documento ainda não são compatíveis. Uma prova de conceito avalia se os documentos podem ser gerenciados sem um objeto principal.
- O Forms que não está vinculado a um objeto principal (formulários independentes) ainda não foi implementado. Hoje, os formulários são criados a partir de um objeto pai, como um tipo de registro do Planning.


