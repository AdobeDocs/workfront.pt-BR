---
title: Criar Forms de Solicitação Unificada do Adobe Workfront Planning
description: As solicitações unificadas são uma experiência de formulário de solicitação única no Workfront Planning. Use-a para coletar solicitações de trabalho, direcioná-las para o local certo e controlar quem pode ver, compartilhar e agir em cada solicitação.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T16:16:12.330Z'
TQID: 'https://experienceleague.adobe.com/NIO9f8e9U7PgCBZ-jItYK-mo4LtyJLM-voXD8tKyTDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '974'
ht-degree: 5%
---

# Criar formulários de solicitação unificada do Adobe Workfront Planning

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">As informações nesta página se referem a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Crie um formulário de solicitação que colete solicitações e crie um projeto, tarefa ou problema com base nas configurações de roteamento. Para obter informações em segundo plano, consulte [visão geral das solicitações unificadas do Adobe Workfront Planning](/help/quicksilver/planning/requests/planning-unified-requests/planning-unified-requests-overview.md).

## Requisitos de acesso

Você precisa de um dos seguintes:

- Acesso de administrador do sistema
- Uma licença padrão com permissão para criar formulários (para Planning, acesso de Gerenciar ao tipo de registro)

Usuários Light/Team e Free não podem criar formulários.

## Antes de começar

- Decida para qual módulo o formulário se destina: Workflow ou Planning.
- Decida o que uma solicitação enviada deve criar: um projeto, uma tarefa ou um problema.
- Se o formulário criar uma tarefa ou problema, identifique o projeto de destino.
- Se você planeja compartilhar o formulário publicamente, não use campos calculados, pesquisas, referências de campo nativo, campos de conexão ou campos privados. Consulte Compartilhar o formulário (#4-share-the-form).

## &#x200B;1. Criar o formulário

1. Inicie um novo formulário de solicitação.
2. Select o módulo: **Fluxo de trabalho** ou **Planejamento**.

   Você escolhe o módulo aqui, não o tipo de objeto. Você escolhe o tipo de objeto nas configurações de roteamento.
3. Nomeie o formulário.

## &#x200B;2. Adicionar e configurar campos

1. No construtor de formulários de entrada, adicione campos ao formulário. Para criar um novo campo, use a opção de criação de campo no construtor. Novos campos também são adicionados à biblioteca de campos no construtor de formulários personalizado.
2. Abra as configurações de cada campo para configurá-lo, como rótulos e status obrigatório.
3. Evite esses tipos de campos, que não são aceitos: Conexão do Planning, Totalização, Totalização de linha única e Documentos.

### Adicionar lógica (opcional)

Use o construtor de lógica para adicionar condições sem gravar expressões.

| Tipo lógico | Como configurar |
| --- | --- |
| Validação | Defina as condições e insira a mensagem de erro exibida quando elas não forem atendidas |
| Capacidade de edição | Escolha **Editável** ou **Somente leitura** quando as condições forem atendidas |
| Valor padrão | Select nas opções de valor padrão oferecidas para o tipo de campo |
| Formatação | Escolha um estado de cor (Negativo, Positivo, Informativo, Aviso) e estilos de texto (Negrito, Itálico, Sublinhado) |
| Exibir / ignorar | Definir as condições que mostram ou ignoram o campo |

A lógica é compatível com campos de escolha, data e digitação antecipada.

## &#x200B;3. Definir criação e roteamento de objetos

1. Ir para **Configurações → Criação e roteamento de objetos**.
2. Na lista suspensa **Ação**, selecione uma das seguintes opções. As configurações abaixo dele dependem da sua escolha.

### Criar um projeto único

| Configuração | Notas |
| --- | --- |
| Modelo de projeto | Modelo usado para criar o projeto |
| Formulários personalizados | Formulários personalizados para anexar |
| Proprietário do projeto | Proprietário do novo projeto |
| Seletor de módulo | Fluxo de trabalho ou planejamento do Select |

- Se você selecionar **Fluxo de trabalho** no seletor de módulo, poderá definir opcionalmente um **Portfolio** e um **Programa**.
- Se você selecionar **Planning**, deverá definir o **Workspace**, **Tipo de registro**, **Registro** e **Campo de conexão do projeto**.

### Criar uma tarefa única

| Configuração | Notas |
| --- | --- |
| Projeto de destino | Obrigatório |
| Atribuidor | |
| Formulários personalizados | |
| Prioridade | |
| Tarefa principal | |

### Criar um único problema

| Configuração | Notas |
| --- | --- |
| Projeto de destino | Obrigatório |
| Tipo de problema | |
| Atribuidor | |
| Formulários personalizados | |
| Prioridade | |

> **Observação:** alterar a **Ação** limpa todos os campos já configurados e mostra apenas os campos da nova seleção. Escolha a ação antes de preencher as outras configurações.

## &#x200B;4. Compartilhar o formulário

Decida quem pode enviar o formulário.

- **Compartilhamento interno:** Compartilhe com usuários, equipes, funções, grupos ou empresas específicos. Isso está sempre disponível.
- **Link público (formulários de fluxo de trabalho):** Ative a opção público (&quot;Qualquer pessoa com o link&quot;) na caixa de diálogo Compartilhar e salve. Se a opção pública não for exibida, ela não estará ativada para o seu ambiente.

### Corrigir uma mensagem &quot;não é possível compartilhar&quot; ou &quot;não é possível salvar&quot;

O Workfront bloqueia um compartilhamento público ou o salvamento se o formulário tiver campos que os usuários externos não podem usar. A mensagem lista os nomes dos campos.

- **Compartilhamento:** &quot;Você não pode compartilhar o formulário publicamente porque ele contém os seguintes campos que não estão disponíveis para usuários externos: {fields}. Remova esses campos e tente novamente.&quot;
- **Salvando um formulário que já é público:** &quot;Não é possível salvar ou publicar o formulário porque ele é compartilhado publicamente e contém os seguintes campos que não estão disponíveis para usuários externos: {fields}. Remova esses campos e tente novamente.&quot;

Para corrigi-lo, remova os campos listados e, em seguida, compartilhe ou salve novamente. Os campos dentro de uma seção somente de administrador são contados como restritos, mesmo que os campos em si não estejam marcados como privados.

## &#x200B;5. Definir permissões de solicitação

1. Escolha a permissão padrão que os remetentes recebem em suas solicitações:
   - **Exibir:** pode exibir e comentar
   - **O Contribute** pode exibir, editar e comentar
   - **Gerenciar:** tudo o que o Contribute permite, além de excluir
2. Opcionalmente, adicionar aprovadores. Cada solicitação enviada por meio do formulário é enviada a eles para aprovação.

## &#x200B;6. Publicar o formulário

1. Revise as configurações de campos, lógica, roteamento e compartilhamento.
2. Publique o formulário.

A publicação é necessária antes de compartilhar o formulário para envio.

## &#x200B;7. Verificar o formulário

1. Abra o formulário como um remetente e envie uma solicitação de teste.
2. Confirme se o projeto, tarefa ou problema correto foi criado.
3. Na lista de solicitações submetidas, confirme se a solicitação aparece com o status esperado.

## Solução de problemas

| Problema | Causa provável e correção |
| --- | --- |
| Opção de compartilhamento público ausente | O compartilhamento público não está habilitado para o seu ambiente |
| Não é possível salvar um formulário | O formulário é compartilhado publicamente e contém um campo que não pode ser usado por usuários externos. Remover os campos listados |
| Campos de roteamento desapareceram | Você alterou a **Ação**. Reconfigurar os campos para a nova seleção |
| Um tipo de campo não está disponível | Não há suporte para conexão do Planning, Totalização, Totalização de linha única e Documentos |
| Os remetentes não podem encontrar o formulário | Usuários Light/Team e Free podem encontrar somente formulários compartilhados com eles. Usuários externos podem enviar somente por meio de um link público |


