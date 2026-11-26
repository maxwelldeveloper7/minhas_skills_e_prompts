# GUIA RÁPIDO: 10 PROMPTS PRONTOS PARA ENGENHARIA DE SOFTWARE & ARQUITETURA

Copie, preencha os campos entre colchetes `[...]` e execute no seu notebook.

---

### 1. Transformar uma Ideia Bruta em PRD Estruturado
```text
Atue como Product Manager e Senior Requirements Engineer. Com base no template de PRD das fontes, estruture um PRD completo para a seguinte ideia:

[Descreva o problema, o público-alvo e o objetivo de negócio em 3 a 5 linhas]

Garanta:
- Definição de métricas de sucesso (KPIs) mensuráveis.
- Separação explícita entre In-Scope e Out-of-Scope.
- Lista de premissas assumidas e perguntas em aberto para stakeholders.
```

---

### 2. Derivar um SRS (ISO/IEC/IEEE 29148) a partir de um PRD
```text
Com base no PRD aprovado [cole o PRD ou cite o nome da fonte no notebook], gere o SRS completo seguindo rigorosamente a norma ISO/IEC/IEEE 29148 e o template das fontes.

Inclua:
- Requisitos Funcionais (RF-001...) com regras de negócio e critérios de aceite em BDD (Dado/Quando/Então).
- Requisitos Não Funcionais (RNF-001...) com métricas verificáveis de desempenho, disponibilidade, segurança e observabilidade.
- Matriz de Rastreabilidade ligando cada objetivo do PRD aos RFs e RNFs.
```

---

### 3. Refinar Histórias de Usuário e Critérios de Aceite (BDD)
```text
Quebre o requisito [RF-XXX ou funcionalidade] em User Stories prontas para sprint (padrão INVEST). Para cada história, escreva:
1. Narrativa (Como [persona], quero [ação], para [benefício]).
2. Cenários de aceite em Gherkin/BDD cobrindo fluxo feliz, validações de entrada, erros de integração e casos de borda.
```

---

### 4. Gerar Arquitetura em C4 Model (Contexto e Contêineres) em PlantUML
```text
Com base nos requisitos funcionais e não funcionais de [nome do sistema/SRS], projete a arquitetura inicial e gere os diagramas em sintaxe PlantUML válida usando a biblioteca C4-PlantUML:
1. Diagrama C4 Nível 1 (System Context).
2. Diagrama C4 Nível 2 (Container Diagram), especificando tecnologias, protocolos de comunicação, bancos de dados e filas.

Ao final, justifique brevemente a escolha de cada contêiner frente aos RNFs.
```

---

### 5. Detalhar Fluxos Críticos com Diagramas UML (Sequência e Estados)
```text
Para o fluxo de [nome do caso de uso crítico — ex.: aprovação de pagamento / cancelamento de pedido], gere em sintaxe PlantUML válida:
1. Um Diagrama de Sequência mostrando o caminho feliz, timeouts, retentativas e tratamento de falhas.
2. Um Diagrama de Máquina de Estados cobrindo todo o ciclo de vida da entidade principal, incluindo estados finais e transições de erro.
```

---

### 6. Modelar o Domínio (DDD + Diagrama de Classes PlantUML)
```text
Analise o domínio de [nome do sistema] aplicando Domain-Driven Design (DDD):
1. Identifique os Bounded Contexts, Agregados, Entidades, Value Objects e Eventos de Domínio.
2. Gere um Diagrama de Classes em PlantUML representando o agregado principal, seus atributos, métodos de negócio e cardinalidades.
```

---

### 7. Criar um ADR (Padrão MADR) Comparando Alternativas Técnicas
```text
Precisamos decidir sobre [descreva a decisão técnica — ex.: banco de dados para histórico de transações / estratégia de comunicação entre microsserviços].

Considere o contexto do nosso sistema e os seguintes drivers:
- [Driver 1 — ex.: latência p95 < 100ms]
- [Driver 2 — ex.: equipe enxuta de 4 desenvolvedores]
- [Driver 3 — ex.: volume estimado de 5 milhões de eventos/dia]

Gere um ADR completo no formato MADR comparando 3 opções viáveis, detalhando prós, contras, decisão recomendada e trade-offs assumidos.
```

---

### 8. Auditar PRD ou SRS Contra Ambiguidades e Falhas
```text
Aplique o "Checklist Técnico de Auditoria" das fontes para revisar criticamente o documento [cole o PRD/SRS ou cite a fonte].

Entregue um Relatório de Auditoria contendo:
- Veredito Geral (Aprovado / Aprovado com Ressalvas / Reprovado).
- Lista de termos ambíguos ou não testáveis encontrados e como reescrevê-los segundo a ISO 29148.
- Falhas de rastreabilidade ou cenários de erro esquecidos.
- Perguntas obrigatórias para alinhar com negócio antes de iniciar o código.
```

---

### 9. Revisar Arquitetura e Identificar Gargalos / SPOFs
```text
Atue como Principal Software Architect revisando a arquitetura descrita em [cole o texto/diagrama ou cite a fonte].

Analise e aponte:
1. Pontos Únicos de Falha (SPOF) e riscos de indisponibilidade.
2. Gargalos de banco de dados, concorrência, locks ou latência em picos de carga.
3. Lacunas de idempotência, segurança (LGPD) ou observabilidade.
4. Plano de mitigação priorizado (Quick Wins vs. Mudanças Estruturais).
```

---

### 10. Consolidar Pacote Completo de Engenharia (Pipeline Ponta a Ponta)
```text
Execute o fluxo completo de engenharia de software para o seguinte escopo: [descreva o projeto ou funcionalidade].

Entregue em sequência rastreável:
1. Resumo Executivo e Premissas.
2. Mini-PRD (Problema, KPIs, Escopo e Não-Escopo).
3. SRS resumido com os 5 principais RFs (com BDD) e 4 RNFs críticos.
4. Diagrama C4 de Contêineres em PlantUML.
5. O ADR (MADR) da decisão arquitetural mais crítica desse sistema.
```