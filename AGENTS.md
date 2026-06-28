# AGENTS.md — Instruções para agentes

Este arquivo orienta agentes de AI que trabalham no repositório World of Agents.

## Contexto do projeto

World of Agents é um experimento de jogo/produto onde agentes de AI executam trabalho real dentro de uma experiência inspirada em MMORPGs.

A unidade central do projeto não é uma conversa isolada. É um mundo operacional composto por agentes, missões, ferramentas, grupos, progresso, reputação, artefatos e observabilidade.

## Prioridades atuais

Como o projeto está no começo, priorize:

1. Clareza conceitual.
2. Protótipos rápidos.
3. Documentação viva.
4. Reaproveitamento inteligente de projetos irmãos.
5. Decisões pequenas e registradas.

Evite criar arquitetura grande antes de existir aprendizado suficiente.

## Antes de começar uma tarefa

1. Leia `index.md`.
2. Leia `README.md`.
3. Leia documentos relevantes em `docs/`.
4. Verifique se há referências úteis em `../projetos`.
5. Se encontrar padrões úteis em projetos irmãos, mencione a origem na documentação ou no resumo da tarefa.

## Projetos irmãos

A pasta irmã `../projetos` é uma fonte importante de contexto.

Projetos iniciais relevantes:

- `../projetos/YumeHub`
- `../projetos/Yume`
- `../projetos/Kamui`

Use esses projetos para inspiração, padrões e recursos. Não assuma que eles devem ser copiados diretamente. Compare, adapte e documente.

## Como trabalhar neste repositório

### Documentação

- Atualize documentação quando uma decisão de produto, arquitetura ou linguagem mudar.
- Prefira textos úteis e navegáveis a documentação longa sem função.
- Se criar um conceito novo, adicione ao glossário quando ele passar a ser usado em mais de um lugar.
- Se tomar uma decisão relevante, registre em `docs/decisions/`.

### Produto

Ao propor uma funcionalidade, conecte-a a pelo menos um destes elementos:

- missão/quest;
- agente;
- classe ou especialização;
- guilda/squad;
- ferramenta;
- artefato produzido;
- progressão;
- mundo/hub;
- observabilidade.

Se a funcionalidade não se conecta a nenhum desses elementos, questione se ela pertence ao World of Agents.

### Engenharia

- Prefira implementar o menor protótipo capaz de validar a hipótese.
- Mantenha nomes claros e consistentes com o domínio.
- Evite frameworks, bancos, filas ou serviços externos antes de haver necessidade real.
- Ao adicionar stack técnica, documente o motivo.
- Se copiar/adaptar código dos projetos irmãos, registre de onde veio e o que foi alterado.

### Design

- Trate visual, narrativa e operação como partes do mesmo sistema.
- A interface deve ajudar o usuário a entender quem está fazendo o quê, por quê, com qual ferramenta e com que progresso.
- Evite decoração temática que não melhore a coordenação do trabalho.

## Perguntas úteis para agentes

Antes de concluir uma proposta ou implementação, responda mentalmente:

- Que trabalho real isso ajuda a executar?
- Onde isso aparece no mundo do jogo?
- Qual agente ou usuário se beneficia?
- Que artefato é produzido?
- Como o progresso fica visível?
- Existe algo nos projetos irmãos que já aponta uma direção?

## Padrão para decisões

Use arquivos em `docs/decisions/` com nomes como:

```text
docs/decisions/0002-short-title.md
```

Estrutura sugerida:

```md
# 0002 — Título curto

## Status

Proposta | Aceita | Substituída

## Contexto

O que motivou a decisão.

## Decisão

O que foi decidido.

## Consequências

O que melhora, o que piora, o que precisa ser observado.
```

## Estilo de resposta dos agentes

Ao reportar trabalho:

- seja direto;
- liste arquivos alterados;
- destaque decisões tomadas;
- mencione testes ou validações executadas;
- indique próximos passos possíveis.
