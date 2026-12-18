---
title: Migração do Airtable para o Workfront Planning com o CX Enterprise Coworker
description: Você pode mover uma base do Airtable para o Adobe Workfront Planning usando o Adobe CX Enterprise Coworker. O colaborador lê sua base, propõe como sua estrutura é mapeada para o Planning, cria um espaço de trabalho correspondente e carrega seus dados nele. Você revisa o plano e aprova cada alteração antes que ela seja feita.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-14T20:15:30.359Z'
TQID: 'https://experienceleague.adobe.com/sbbvb1V9vuwmJI88eASryDKMy2m-e48IY34u8K5qFiI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# Migração do Airtable para o Workfront Planning com o CX Enterprise Coworker

<!-- add to TOC and miniTOC-->
<!--below - from Claude, not edited yet, as of D ec 18, 2026-->

## Visão geral

Você pode mover uma base Airtable para o Adobe Workfront Planning usando o plug-in Airtable Migration para Adobe CX Enterprise Coworker. O colaborador lê sua base, propõe como sua estrutura é mapeada para o Planning, cria um espaço de trabalho correspondente e carrega seus dados nele. Você revisa o plano e aprova cada alteração antes que ela seja feita.

O colaborador converte o conteúdo do Airtable para o Planning da seguinte maneira:

* **Base:** torna-se um espaço de trabalho do Planning.
* **Tabelas:** tornam-se tipos de registro.
* **Campos:** tornam-se campos no tipo de registro correspondente. Os campos de seleção única mantêm as opções originais. Datas se tornam campos de data, Orçamento se torna um campo de moeda, Horas estimadas se torna um campo de número e campos de texto longo, como Meta permanecer texto longo.
* **Registros:** são carregados nos tipos de registros correspondentes.
* **Registros vinculados:** tornam-se conexões do Planning. O Airtable armazena cada link em ambas as tabelas, de modo que o Colaborador cria cada relação uma vez e ignora os campos reversos duplicados.

O colaborador carrega dados nesta ordem: espaço de trabalho, tipos de registro e campos, registros e, em seguida, conexões. Ao terminar, ele compara as contagens de registro de cada tabela e os registros de verificações pontuais.

O colaborador tem acesso somente leitura à sua base Airtable. Não altera nem exclui nada no Airtable.

O exemplo deste artigo migra uma base de lançamento de produto da primavera com quatro tabelas (Equipe, Canais, Campanhas e Resultados) e 33 registros.

### Requisitos de acesso

* Um administrador do Workfront deve concluir a configuração única neste artigo.
* Você precisa de uma conta do Airtable que possa acessar a base que deseja migrar e criar um token de acesso pessoal.
* Você precisa de permissão para criar espaços de trabalho no Workfront Planning.

### Limitações

* Airtable é a única fonte compatível. A migração do monday.com está listada como sendo realizada em breve.
* O colaborador não faz uma comparação registro a registro separada em relação ao Airtable. Revise seus dados após a conclusão da migração.
* Os campos de moeda usam USD se o Colaborador não puder determinar o código de moeda da configuração Airtable.

## Concluir a configuração única

Conclua essas duas etapas antes da primeira migração. Não é necessário repeti-los para migrações posteriores.

### Permitir ferramentas de gravação

Um administrador conclui essa etapa uma vez para cada instância do Workfront. Sem ferramentas de gravação, o Colaborador pode ler o Workfront, mas não pode criar nada.

1. No Workfront, vá para **Configuração** > **Sistema** > **Preferências**.
2. Na seção **Preferências de colegas de trabalho e MCP**, ative as **Ferramentas de gravação de MCP**.
3. Selecione **Salvar**.

### Instalar o plug-in de migração do Airtable

Cada usuário instala o plug-in uma vez. Como alternativa, um administrador pode instalá-lo uma vez para toda a organização.

1. No Workfront, abra o alternador de aplicativos e selecione **Colaborador**.
2. Vá para **Personalizações** > **Plug-ins**.
3. Pesquise por **Airtable**.
4. Instale o plug-in **Migração para dispositivo portátil**. Após instalado, o cartão exibe um botão **Remover**.
5. (Opcional) Para instalar o plug-in para toda a organização, um administrador seleciona a guia **Org** na parte superior da página e a instala lá em vez de na guia **Usuário**.

## Migrar sua base do Airtable

### Etapa 1: iniciar a migração

1. No Workfront Planning, vá para a página **Workspaces** e selecione **Criar espaço de trabalho**.
2. Select **Migrar dados**.
3. Na caixa de diálogo **Migrar dados de outra ferramenta**, selecione **Airtable** e **Start**.

O colaborador abre em um painel ao lado da página.

### Etapa 2: Conectar Airtable

O colega de trabalho precisa de um token de acesso pessoal que dê a ele acesso somente leitura à sua base.

1. Na caixa de diálogo **Conectar Airtable**, selecione **Criar um token no Airtable**. O Airtable Builder Hub é aberto em uma nova guia.
2. No Hub do Builder, selecione **Criar token**.
3. No campo **Nome**, digite um nome para o token, por exemplo `Workfront Planning read access`.
4. Em **Acesso**, selecione **Adicionar uma base** e adicione somente a base que deseja migrar.
5. Em **Escopos**, selecione **Adicionar um escopo** e adicione ambos os escopos:
   * `data.records:read` para ler seus registros
   * `schema.bases:read` para ler a estrutura de sua base
6. Select **Criar token** e copiar o token.
7. Retorne ao Workfront, cole o token no campo **Token de acesso pessoal** e selecione **Conectar e iniciar**.

O Colaborador salva o token em seus segredos do Colaborador e começa a ler sua base.

### Etapa 3: revisar o plano

O colaborador lista as bases do Airtable, faz o inventário das tabelas e das contagens de registro e propõe um plano. No exemplo, ele encontrou todas as quatro tabelas e 33 registros.

Antes de alterar qualquer coisa, o Coworker resume como mapeará sua base para o Planning e pergunta onde carregar os dados.

1. Revise o mapeamento proposto de tabelas, campos e links.
2. Na pergunta **Workspace**, selecione uma destas opções:
   * **Novo espaço de trabalho:** cria um espaço de trabalho com o nome da base e usa o mapeamento conforme mostrado.
   * **Espaço de trabalho existente:** carrega os dados em um espaço de trabalho que você nomeia.
   * **Alterar mapeamento:** permite descrever as alterações no mapeamento primeiro.
3. Select **Enviar**.

Você também pode digitar uma pergunta esclarecedora ou pedir ao Coworker para fazer algo diferente na caixa de mensagem.

### Etapa 4: Aprovar alterações

O colaborador cria o espaço de trabalho depois que você envia sua resposta. Ele solicita permissão uma vez para cada novo tipo de alteração, por exemplo, criar tipos de registro e criar registros.

1. Quando um Colaborador **precisa de sua permissão para executar a seguinte operação** cartão é exibido, revise a operação.
2. Select a marca de seleção para aprová-la ou selecione o X para recusá-la.
3. Repita o procedimento para cada cartão exibido até que o Co-worker seja concluído.

Se uma etapa falhar, o Colaborador a tentará novamente. No exemplo, os campos de data falharam no formato e o Colaborador os tentou novamente junto com os campos de conexão.

## Verifique os resultados

Quando a migração é concluída, o Co-worker relata o que foi movido. O resumo inclui uma tabela que compara a contagem de registros de cada tabela Airtable com o número de registros criados no Planning e observações sobre como os campos e links foram mapeados.

1. No resumo, selecione **Abrir espaço de trabalho**.
2. Abra cada tipo de registro e confirme se os registros, os valores de campo e as conexões estão corretos. Por exemplo, no tipo de registro Campanhas, verifique se Status, Orçamento, Meta, Data de inicialização, Proprietário, Canais e Resultados chegaram.
3. Compare as contagens com sua base Airtable. No exemplo, a Equipe tinha 6 registros, Canais 7, Campanhas 5 e Entregáveis 15, e todos eles foram criados.

Sua base Airtable agora está pronta para ser planejada no Workfront.
