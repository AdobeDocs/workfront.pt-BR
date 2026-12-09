---
title: Submeter solicitações para Objetos do Workfront Planning Usando um Formulário de Solicitação Unificado
description: Envie uma solicitação por meio de um formulário de solicitação unificado, em seguida rastreie-a, compartilhe-a e colabore com ela.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:00:48.388Z'
TQID: 'https://experienceleague.adobe.com/RZCtTXokbyKv5otyrUjQq9HyTq3tRpaxOlp8ntbRwCU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '763'
ht-degree: 2%
---

# Enviar solicitações para objetos do Workfront Planning usando um formulário de solicitação unificado

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">As informações nesta página se referem a funcionalidades que ainda não estão disponíveis. Ela está disponível somente no ambiente de Pré-visualização para todos os clientes. Após o lançamento para Pré-visualização, os mesmos recursos também estarão disponíveis mensalmente no ambiente de Produção para clientes que ativaram versões rápidas. </span>

<span class="preview">Para obter informações sobre versões rápidas, consulte [Habilitar ou desabilitar versões rápidas para sua organização](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Envie uma solicitação por meio de um formulário de solicitação unificado, em seguida rastreie-a, compartilhe-a e colabore com ela. Para obter informações de referência, consulte Visão geral da entrada unificada (unified-ingentry-overview.md).

## Quem pode enviar uma solicitação

| Tipo de usuário | Como eles enviam |
| --- | --- |
| Administradores do sistema | Qualquer formulário |
| Usuários padrão | Forms compartilhado com eles, formulários que gerenciam ou (para formulários do Planning) formulários para tipos de registro aos quais têm acesso |
| Usuários Light/Team e Free (colaborador) | Forms compartilhou com eles |
| Usuários externos (sem conta do Workfront) | Somente por um link público. Eles não podem procurar formulários |

Se não conseguir encontrar um formulário, peça ao proprietário do formulário para compartilhá-lo com você.

## Antes de começar

- Verifique se o formulário foi publicado e compartilhado com você ou se você tem seu link público.
- Se você for um usuário do Workfront, faça logon antes de abrir um formulário interno.
- Se você tiver um link público, abra-o enquanto estiver desconectado. Links públicos abrem somente para pessoas que não estão conectadas.

## Envie uma solicitação

1. Abra o formulário de uma destas maneiras:
   - Procure o formulário pelo nome (não disponível para usuários externos).
   - Abra o formulário a partir de um link compartilhado com você.
   - Abra o link público (usuários externos).
2. Preencha os campos.
   - Preencha todos os campos obrigatórios.
   - Se um campo mostrar uma mensagem de erro, corrija o valor. Alguns campos têm regras de validação com uma mensagem personalizada.
   - Alguns campos podem ser somente leitura, ter um valor padrão ou aparecer somente após você responder a outros campos. Isso é controlado pela lógica do formulário.
3. Envie o formulário.

Depois de enviar, o Workfront cria o projeto, tarefa ou problema configurado para o formulário.

## O que acontece após o envio

- **Seu acesso:** você obtém automaticamente acesso de Gerenciamento à sua solicitação ou ao nível de acesso definido pelo administrador do formulário. Você não pode remover seu próprio acesso de Gerenciar.
- **Aprovações:** se o formulário tiver aprovadores, a solicitação será enviada a eles para revisão. Somente os aprovadores designados podem aprová-la.
- **Remetentes externos:** você só pode enviar. Você não obtém uma conta do Workfront ou acesso à solicitação.

## Acompanhe sua solicitação

1. Abra a lista de solicitações.
2. Encontre sua solicitação. Você vê as solicitações que enviou e as solicitações às quais recebeu acesso.
3. Verifique a coluna **Status**. Ela mostra o status exato da solicitação, incluindo status personalizados para solicitações de problemas.

Você pode filtrar, agrupar, classificar e formatar a lista por status. Você também pode adicionar campos de tarefa como colunas.

## Compartilhar uma solicitação

Você pode compartilhar uma solicitação com usuários, equipes, funções, grupos ou empresas específicos. Você pode compartilhar somente em ou abaixo de seu próprio nível de acesso.

| Seu acesso | Você pode compartilhar com a |
| --- | --- |
| Exibir | Exibir |
| Contribuir | Exibir ou contribuir |
| Gerenciar | Exibir, Contribute ou Gerenciar |

1. Abra a solicitação.
2. Selecione **Compartilhar**.
3. Adicione pessoas, equipes, funções, grupos ou empresas.
4. Escolha um nível de acesso para cada um.
5. Salvar.

## Níveis de acesso para uma solicitação

| Nível | Você pode |
| --- | --- |
| Exibir | Exibir e comentar |
| Contribuir | Exibir, editar e comentar |
| Gerenciar | Tudo o que o Contribute permite, além de excluir a solicitação |

Os administradores podem visualizar e gerenciar todas as solicitações. A exclusão pode estar restrita em algumas configurações, de modo que um usuário com acesso de Gerenciar pode editar uma solicitação, mas não excluí-la.

## Comentar em uma solicitação

Qualquer pessoa com acesso de Visualização ou superior pode fazer comentários, incluindo usuários que obtiveram acesso por compartilhamento ou herança. Aprovadores e revisores também podem comentar.

1. Abra a solicitação.
2. Insira seu comentário.
3. Publique-o.

## Solução de problemas

| Problema | Causa provável e correção |
| --- | --- |
| Não consigo encontrar o formulário | Usuários Light/Team e Free só encontram formulários compartilhados com eles. Solicitar que o proprietário do formulário o compartilhe |
| O link público não abre | Os links públicos abrem somente para usuários desconectados. Saia e tente novamente |
| Não consigo editar minha solicitação | A edição requer acesso ao Contribute ou superior. Peça a alguém com acesso de Gerenciar para compartilhá-lo com você nesse nível |
| Não consigo excluir minha solicitação | A exclusão requer acesso de Gerenciar e pode ser restrita pela configuração do formulário |
| Não posso aprovar uma solicitação | Somente aprovadores designados podem aprová-la, independentemente de outras permissões |
| Minha solicitação não aparece na lista | A lista mostra as solicitações que você enviou ou às quais tem acesso. Verifique seus filtros |

