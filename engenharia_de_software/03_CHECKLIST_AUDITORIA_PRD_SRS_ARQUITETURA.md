# CHECKLIST TÉCNICO DE AUDITORIA: PRD, SRS E ARQUITETURA

Use este checklist para auditar documentos gerados ou enviados ao notebook antes de aprová-los para desenvolvimento. Toda falha identificada DEVE ser classificada por severidade (**Crítica**, **Alta**, **Média**) e acompanhada de uma recomendação objetiva de correção.

---

# 1. AUDITORIA DE PRD (Product Requirements Document)

## 1.1. Clareza do Problema e Valor de Negócio
- [ ] **Problema desconectado de solução:** O documento descreve a dor do usuário/negócio e suas evidências antes de prescrever arquitetura ou implementação?
- [ ] **Métricas mensuráveis:** Cada objetivo de negócio possui KPI definido, *baseline* atual, meta numérica e janela de avaliação (ex.: 30/60/90 dias)?
- [ ] **Critério de sucesso claro:** É possível afirmar objetivamente se a entrega foi bem-sucedida após o lançamento?

## 1.2. Escopo, Personas e Riscos
- [ ] **Não-escopo explícito:** Existe uma seção clara de *Out-of-Scope / Non-Goals* impedindo *scope creep* na versão atual?
- [ ] **Atores completos:** Todas as personas e sistemas externos que interagem com a funcionalidade estão identificados?
- [ ] **Premissas e dependências declaradas:** Dependências de terceiros, integrações legadas, prazos regulatórios e premissas críticas estão explícitos?

---

# 2. AUDITORIA DE SRS (Software Requirements Specification — ISO/IEC/IEEE 29148)

## 2.1. Detecção de Ambiguidades e Linguagem Vaga
- [ ] **Zero adjetivos não quantificados:** Foram eliminados termos vagos sem métrica associada (ex.: *"rápido"*, *"leve"*, *"intuitivo"*, *"seguro"*, *"escalável"*, *"alta disponibilidade"*, *"em tempo real"* sem SLA)?
- [ ] **Zero listas abertas ambíguas:** Foram removidos *"etc."*, *"e outros"*, *"entre outros"* ou *"conforme o caso"* que escondem regras de negócio não especificadas?
- [ ] **Requisito singular:** Cada `RF-XXX` expressa uma única obrigação verificável (evitando requisitos compostos gigantes com múltiplos "E" e exceções misturadas)?
- [ ] **Verbos mandatórios consistentes:** Requisitos obrigatórios usam linguagem inequívoca (*"O sistema DEVE..."*) e distinguem claramente regras de negócio (`RN-XX`) de comportamento do sistema (`RF-XX`).

## 2.2. Testabilidade e Critérios de Aceite
- [ ] **Critérios verificáveis:** Todo requisito funcional possui critérios de aceite objetivos (preferencialmente em formato **Dado / Quando / Então** ou condição binária testável)?
- [ ] **Casos de borda e erro cobertos:** Estão especificados comportamentos para entradas inválidas, dados duplicados, *timeouts*, falhas de integração e estados concorrentes?
- [ ] **RNFs completos:** Os requisitos não funcionais cobrem desempenho (latência/vazão), disponibilidade, segurança/LGPD, observabilidade e manutenção com método de verificação definido?

---

# 3. AUDITORIA DE RASTREABILIDADE DE PONTA A PONTA

- [ ] **PRD -> SRS:** Todo objetivo/funcionalidade do PRD possui ao menos um `RF-XXX` ou `RNF-XXX` correspondente no SRS?
- [ ] **SRS -> PRD:** Existem requisitos "órfãos" no SRS sem vínculo com nenhum objetivo do PRD ou restrição regulatória/técnica?
- [ ] **SRS -> Arquitetura (C4 / UML):** Todo requisito crítico mapeia para contêineres, componentes, fluxos de sequência ou transições de estado definidos?
- [ ] **Decisões -> Requisitos:** Escolhas tecnológicas não triviais possuem **ADR (MADR)** justificando *trade-offs* frente aos RNFs?

---

# 4. AUDITORIA DE ARQUITETURA E GARGALOS

## 4.1. Gargalos de Desempenho, Dados e Concorrência
- [ ] **Caminhos críticos e latência:** Fluxos síncronos críticos evitam cadeias longas de chamadas bloqueantes sem *timeouts* e *circuit breakers*?
- [ ] **Contenção e *hotspots* de dados:** Existe risco de gargalo em escrita/leitura (ex.: *hot partition*, lock excessivo no banco, consulta N+1, polling agressivo)?
- [ ] **Idempotência e duplicidade:** Endpoints de escrita, *webhooks* e consumidores de filas/eventos toleram reenvios e mensagens duplicadas sem corromper estado?
- [ ] **Consistência e transações:** Operações entre múltiplos serviços ou bancos tratam consistência eventual, falhas parciais e compensações/DLQ (*Dead Letter Queue*)?

## 4.2. Resiliência, SPOF e Operação
- [ ] **Pontos Únicos de Falha (SPOF):** Há componentes críticos sem redundância ou sem estratégia clara de degradação graciosa?
- [ ] **Escalabilidade e picos de carga:** O dimensionamento considera picos sazonais, *bursts* de tráfego e limites de *rate limiting* externos?
- [ ] **Segurança e conformidade:** Autenticação, autorização, criptografia em trânsito/repouso, gestão de segredos e proteção de dados pessoais (PII/LGPD) estão contemplados?
- [ ] **Observabilidade:** Há correlação de requisições (*correlation/trace ID*), logs estruturados, métricas de negócio/técnicas e alertas acionáveis?

---

# 5. FORMATO PADRÃO DO RELATÓRIO DE AUDITORIA

Ao auditar um artefato, o notebook DEVE responder usando esta estrutura:

1. **Veredito Geral:** `APROVADO` | `APROVADO COM RESSALVAS` | `REPROVADO (AJUSTES OBRIGATÓRIOS)`
2. **Achados Críticos e Altos (Bloqueantes):**
   - `[ID-AUD-01] [Severidade: Crítica/Alta] [Artefato: PRD/SRS/C4/UML/ADR]` — Descrição do problema, impacto técnico/negócio e **ação corretiva recomendada**.
3. **Achados Médios e Melhorias:**
   - `[ID-AUD-02] [Severidade: Média]` — Ponto de atenção e sugestão de refinamento.
4. **Perguntas para Clarificação com Stakeholders:**
   - Lista objetiva do que falta definir para eliminar ambiguidades.