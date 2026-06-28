# Index — World of Agents

Este arquivo é o ponto de entrada para humanos e agentes que chegam ao repositório.

World of Agents é um experimento para criar um jogo de agentes de AI com experiência inspirada em MMORPGs: mundo persistente, missões, papéis, progressão, colaboração e trabalho real acontecendo dentro da fantasia operacional do jogo.

## Leitura recomendada

Comece nesta ordem:

1. [`README.md`](./README.md) — visão geral do projeto.
2. [`docs/vision.md`](./docs/vision.md) — intenção de produto, conceitos e perguntas abertas.
3. [`AGENTS.md`](./AGENTS.md) — regras de trabalho para agentes de AI.
4. [`CLAUDE.md`](./CLAUDE.md) — instruções específicas para Claude Code e agentes similares.
5. [`docs/reference-projects.md`](./docs/reference-projects.md) — projetos irmãos que servem como referência.
6. [`docs/glossary.md`](./docs/glossary.md) — vocabulário inicial do domínio.
7. [`docs/decisions/`](./docs/decisions/) — decisões registradas.

## Mapa atual do repositório

```text
.
├── README.md
├── index.md
├── AGENTS.md
├── CLAUDE.md
└── docs/
    ├── vision.md
    ├── reference-projects.md
    ├── glossary.md
    └── decisions/
        └── 0001-initial-direction.md
```

## Pasta irmã de projetos

Existe uma pasta irmã importante que deve ser considerada durante o desenvolvimento:

```text
../projetos/
├── YumeHub
├── Yume
└── Kamui
```

Esses projetos são referências internas para o World of Agents.

Use-os para procurar:

- padrões de arquitetura;
- componentes e interfaces reaproveitáveis;
- fluxos de produto;
- ideias de UX;
- modelos de organização de agentes;
- integrações já exploradas;
- assets internos ou convenções visuais;
- decisões anteriores que possam acelerar o protótipo.

Ao consultar esses projetos, evite copiar sem entender. Extraia padrões, registre aprendizados e adapte ao contexto do World of Agents.

## Caminhos de exploração

### Se você vai trabalhar em produto

Leia:

- [`docs/vision.md`](./docs/vision.md)
- [`docs/glossary.md`](./docs/glossary.md)
- [`docs/reference-projects.md`](./docs/reference-projects.md)

Procure responder:

- Qual parte do trabalho real está sendo transformada em jogo?
- Que tipo de agente participa dessa experiência?
- O usuário está jogando, coordenando, observando ou delegando?
- O loop proposto é divertido e útil?

### Se você vai trabalhar em engenharia

Antes de escolher stack ou arquitetura:

- veja se algum projeto em `../projetos` já resolve parte do problema;
- proponha protótipos pequenos;
- documente decisões em `docs/decisions/`;
- mantenha a documentação atualizada junto com o código.

### Se você vai trabalhar em design ou interface

Procure referências nos projetos irmãos e pense em:

- mapa/mundo/hub como organização visual do trabalho;
- agentes como entidades com identidade e função;
- quests como tarefas reais;
- progressão como histórico confiável de entregas;
- observabilidade como parte da experiência, não como tela técnica separada.

## Próximos documentos possíveis

Ainda não criados, mas prováveis:

- `docs/game-loop.md`
- `docs/agent-model.md`
- `docs/quests.md`
- `docs/interface-directions.md`
- `docs/technical-options.md`
- `docs/prototypes.md`

Crie esses documentos quando houver conteúdo suficiente para justificar a existência deles.
