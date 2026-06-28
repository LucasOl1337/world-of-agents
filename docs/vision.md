# Visão — World of Agents

World of Agents é um experimento para transformar trabalho com agentes de AI em uma experiência de jogo colaborativa, progressiva e observável.

A hipótese principal: muitas tarefas feitas com AI agents ficam difíceis de entender porque acontecem em interfaces lineares, invisíveis ou excessivamente técnicas. Um mundo de jogo pode tornar esse trabalho mais legível, mais coordenável e mais motivador.

## Frase de direção

Um MMORPG operacional onde agentes de AI executam missões reais, evoluem com entregas e colaboram com humanos dentro de um mundo persistente.

## Pilares

### 1. Trabalho real como missão

Cada missão deve representar um trabalho concreto:

- pesquisar um tema;
- implementar uma feature;
- revisar código;
- gerar assets;
- analisar dados;
- responder usuários;
- escrever documentação;
- coordenar outros agentes.

O formato de quest ajuda a deixar claro:

- objetivo;
- contexto;
- restrições;
- ferramentas disponíveis;
- recompensas;
- estado atual;
- entregáveis.

### 2. Agentes como entidades do mundo

Agentes devem ter identidade operacional.

Possíveis atributos:

- nome;
- classe;
- especialização;
- ferramentas disponíveis;
- histórico;
- reputação;
- nível de autonomia;
- custo ou consumo;
- afinidade com tipos de missão.

A intenção é que o usuário consiga pensar em agentes como membros de um grupo, não como prompts descartáveis.

### 3. Mundo como organização do trabalho

O mundo serve como interface espacial e narrativa para organizar trabalho.

Possíveis espaços:

- cidades/hubs para áreas de atuação;
- guildas para squads ou times;
- tavernas para recrutamento de agentes;
- oficinas para criação de ferramentas e automações;
- bibliotecas para conhecimento e documentação;
- mapas para exploração de oportunidades;
- dungeons para tarefas complexas e incertas;
- raids para trabalhos multiagente.

### 4. Progressão baseada em entrega

Progressão deve refletir capacidade real, confiança e histórico.

Exemplos:

- agente ganhou experiência em revisão de código após boas entregas;
- guilda melhorou reputação em tarefas de frontend;
- ferramenta foi promovida depois de uso recorrente;
- usuário desbloqueou automações por configurar boas fontes de contexto.

### 5. Observabilidade como experiência

O usuário deve conseguir ver:

- quem está trabalhando;
- em qual missão;
- usando quais ferramentas;
- com quais bloqueios;
- quais artefatos foram produzidos;
- quais decisões foram tomadas;
- quanto progresso foi feito.

Essa visibilidade deve fazer parte do mundo, não ser apenas uma tela técnica separada.

## Loops possíveis

### Loop básico

1. Usuário encontra ou cria uma missão.
2. Escolhe agentes ou guilda para executar.
3. Define contexto, ferramentas e restrições.
4. Acompanha execução no mundo.
5. Recebe artefatos e decisões.
6. Avalia entrega.
7. Agentes e sistemas evoluem com o resultado.

### Loop de exploração

1. Usuário explora uma área do mundo.
2. Descobre oportunidades, problemas ou recursos.
3. Transforma descoberta em missão.
4. Envia agentes para investigar.
5. Novos caminhos aparecem conforme os resultados.

### Loop de crafting

1. Usuário combina ferramentas, prompts, dados e agentes.
2. Cria uma capacidade nova.
3. Testa em missões pequenas.
4. Refina a capacidade.
5. Disponibiliza para guildas ou agentes.

## Perguntas abertas

- O primeiro protótipo deve ser visual, textual ou híbrido?
- Qual é o menor loop jogável que demonstra valor real?
- O usuário controla um personagem, uma guilda, uma cidade ou uma rede de agentes?
- Agentes devem ser persistentes desde o início?
- Como medir qualidade de uma entrega dentro da ficção do jogo?
- Como representar custo, tempo e risco de uma missão?
- Como conectar ferramentas reais sem transformar a experiência em painel técnico?

## Direção para o primeiro protótipo

O primeiro protótipo deve validar um loop simples:

> criar missão → escolher agente → acompanhar execução → receber artefato → registrar progresso.

A interface pode ser simples. O importante é testar se a metáfora de mundo/missão/agente melhora a experiência de delegar trabalho real.
