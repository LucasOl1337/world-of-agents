# CLAUDE.md — Instruções para Claude Code

Este arquivo contém instruções para Claude Code e agentes compatíveis trabalhando no World of Agents.

## Leia primeiro

Antes de modificar o repositório, leia:

1. `index.md`
2. `README.md`
3. `AGENTS.md`
4. documentos relevantes em `docs/`

Se a tarefa envolver inspiração, reaproveitamento, UX, arquitetura ou padrões já existentes, consulte também a pasta irmã `../projetos`.

## Natureza do projeto

World of Agents é um jogo/produto sobre agentes de AI que executam trabalho real.

A experiência desejada combina:

- mundo persistente;
- agentes com identidade e especialização;
- missões que representam tarefas reais;
- coordenação entre humanos e agentes;
- progressão e reputação baseadas em entrega;
- ferramentas e artefatos como parte do inventário operacional;
- observabilidade integrada à experiência.

## Direção de trabalho

O projeto está em fase inicial. Portanto:

- prefira descoberta a consolidação prematura;
- prefira protótipos pequenos a sistemas completos;
- prefira documentação clara a abstrações implícitas;
- registre decisões relevantes;
- conecte implementação com visão de produto.

## Referências internas

A pasta irmã `../projetos` deve ser usada como fonte de contexto.

Projetos relevantes no início:

- `../projetos/YumeHub`
- `../projetos/Yume`
- `../projetos/Kamui`

Ao explorar esses projetos, procure:

- componentes e padrões de interface;
- modelos de organização de agentes;
- integrações já existentes;
- fluxos de criação, execução ou acompanhamento de tarefas;
- assets, temas ou convenções internas;
- decisões técnicas reaproveitáveis.

Não copie cegamente. Extraia o padrão, adapte ao World of Agents e documente a origem quando relevante.

## Como tomar decisões

Quando houver múltiplos caminhos possíveis:

1. Escolha o menor caminho que gere aprendizado.
2. Verifique se projetos irmãos já têm precedente.
3. Documente a decisão se ela afetar arquitetura, produto ou linguagem.
4. Evite bloquear o fluxo pedindo aprovação para escolhas reversíveis e de baixo impacto.
5. Peça confirmação apenas para ações destrutivas, externas, sensíveis ou decisões de produto materialmente ambíguas.

## Convenções de documentação

- `README.md`: apresentação pública e visão geral.
- `index.md`: mapa do repositório e ordem de leitura.
- `AGENTS.md`: instruções gerais para agentes.
- `CLAUDE.md`: instruções específicas para Claude Code.
- `docs/vision.md`: visão de produto.
- `docs/reference-projects.md`: projetos irmãos e como usá-los.
- `docs/glossary.md`: vocabulário do domínio.
- `docs/decisions/`: decisões registradas.

## Ao criar código futuramente

Ainda não há stack definida. Quando código for adicionado:

- mantenha estrutura simples;
- evite dependências desnecessárias;
- crie scripts claros;
- inclua instruções de execução;
- adicione testes quando houver lógica relevante;
- documente trade-offs técnicos.

## Critérios de uma boa contribuição

Uma contribuição boa para este projeto:

- melhora a compreensão do mundo, dos agentes ou das missões;
- aproxima o projeto de um protótipo testável;
- torna o trabalho de agentes mais observável;
- reaproveita aprendizados existentes quando possível;
- reduz ambiguidade para próximos agentes;
- mantém o projeto fácil de mudar.

## Como finalizar tarefas

Ao concluir, responda com:

- resumo do que foi feito;
- arquivos criados ou alterados;
- validações executadas;
- próximos passos recomendados.
