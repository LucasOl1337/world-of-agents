# World of Agents

World of Agents é um experimento de produto para misturar a experiência social, progressiva e exploratória de um MMORPG com trabalho real executado por agentes de AI.

A ideia central é criar um mundo onde agentes não são apenas personagens ou NPCs: eles são unidades de trabalho, colaboração, especialização e progresso. Jogar significa explorar sistemas, aceitar missões, montar grupos, desenvolver agentes, acompanhar entregas e transformar tarefas reais em uma experiência mais legível, divertida e coordenada.

O projeto ainda está em fase inicial. Este repositório começa como um espaço de pesquisa, documentação, prototipagem e definição de linguagem comum.

## Visão

Criar uma camada de jogo sobre trabalho com AI agents.

Em vez de tratar agentes como caixas de texto isoladas, o World of Agents imagina agentes como habitantes de um mundo operacional:

- agentes com papéis, classes, especializações e reputação;
- missões que representam trabalhos reais;
- guildas, grupos ou squads que coordenam agentes e humanos;
- territórios, hubs e cidades que organizam áreas de conhecimento;
- inventário de ferramentas, fontes, credenciais, artefatos e capacidades;
- progressão baseada em entregas, aprendizado e confiança;
- observabilidade do trabalho como parte da experiência do jogo.

## O que este projeto quer investigar

- Como transformar workflows de AI agents em uma experiência interativa e visual.
- Como coordenar múltiplos agentes com papéis claros.
- Como representar tarefas reais como quests, raids, dungeons, crafting ou rotas de exploração.
- Como combinar diversão, clareza operacional e produtividade.
- Como criar uma interface que ajude pessoas a entenderem o que os agentes estão fazendo.
- Como reaproveitar recursos, padrões e ideias de projetos irmãos já existentes.

## O que este projeto não deve virar

- Apenas mais uma interface de chat.
- Apenas um dashboard técnico de automações.
- Um sistema onde o tema de jogo é só decoração visual sem alterar a experiência de trabalho.
- Um projeto preso cedo demais a uma stack específica antes de validar o conceito.

## Estado atual

Fase: **setup inicial / documentação fundacional**.

Objetivos imediatos:

1. Definir a linguagem do projeto.
2. Organizar as primeiras referências.
3. Criar documentação suficiente para agentes de AI trabalharem com contexto.
4. Preparar o repositório para protótipos rápidos.

## Arquivos importantes

- [`index.md`](./index.md): mapa inicial do repositório e caminhos de leitura.
- [`AGENTS.md`](./AGENTS.md): instruções gerais para agentes trabalhando neste projeto.
- [`CLAUDE.md`](./CLAUDE.md): instruções específicas para Claude Code / Claude-like agents.
- [`docs/vision.md`](./docs/vision.md): visão de produto e conceitos centrais.
- [`docs/reference-projects.md`](./docs/reference-projects.md): projetos irmãos que devem ser consultados como inspiração e fonte de recursos.
- [`docs/glossary.md`](./docs/glossary.md): linguagem inicial do domínio.
- [`docs/decisions/0001-initial-direction.md`](./docs/decisions/0001-initial-direction.md): primeira decisão registrada.

## Referências locais importantes

Este repositório deve considerar a pasta irmã `../projetos` como uma fonte importante de contexto.

Dentro dela existem projetos como:

- `../projetos/YumeHub`
- `../projetos/Yume`
- `../projetos/Kamui`

Esses projetos podem conter padrões, componentes, ideias, fluxos, integrações, assets internos ou aprendizados úteis para o World of Agents. Agentes trabalhando aqui devem consultar essas referências quando fizer sentido, especialmente antes de recriar soluções que talvez já existam.

## Como começar

Para humanos e agentes:

1. Leia [`index.md`](./index.md).
2. Leia [`docs/vision.md`](./docs/vision.md).
3. Consulte [`docs/reference-projects.md`](./docs/reference-projects.md).
4. Antes de implementar algo, registre ou atualize contexto relevante em documentação.
5. Prefira protótipos pequenos e testáveis a grandes arquiteturas prematuras.

## Princípio de trabalho

O World of Agents deve ser tratado como um laboratório vivo: documentar, experimentar, observar e ajustar rápido.
