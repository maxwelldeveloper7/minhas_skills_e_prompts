# GUIA DE REFERÊNCIA E TEMPLATES: ENGENHARIA DE REQUISITOS & ARQUITETURA

Este documento define os templates padrão e a sintaxe oficial para geração de artefatos de produto, requisitos e arquitetura de software.

---

# 1. TEMPLATE DE PRD (Product Requirements Document)

```markdown
# PRD: [Nome do Produto ou Funcionalidade]
- **Autor:** [Nome]
- **Status:** Rascunho | Em Revisão | Aprovado
- **Data:** [AAAA-MM-DD]
- **Versão:** 1.0

## 1. Contexto e Problema
<!-- Descreva qual dor do usuário ou gargalo de negócio está sendo resolvido. Evite descrever a solução técnica aqui. -->
- **Cenário Atual:** [Como o processo ocorre hoje]
- **Problema Principal:** [Qual é a fricção, perda financeira ou ineficiência]
- **Evidências / Dados:** [Métricas atuais, feedbacks de clientes ou dados de suporte que justificam o investimento]

## 2. Objetivos e Métricas de Sucesso (KPIs)
<!-- Como saberemos que esta entrega teve sucesso 30/60/90 dias após o lançamento? -->
| Objetivo de Negócio | Métrica (KPI) | Valor Atual (Baseline) | Meta Esperada |
| :--- | :--- | :--- | :--- |
| [Ex.: Reduzir abandono no checkout] | [Taxa de conversão] | [42%] | [55%] |

## 3. Personas e Atores
- **[Nome da Persona 1]:** [Perfil, necessidades e objetivo principal ao usar a funcionalidade]
- **[Nome da Persona 2]:** [Perfil, necessidades e objetivo principal ao usar a funcionalidade]

## 4. Escopo e Não-Escopo
### 4.1. Dentro do Escopo (In-Scope)
- [Funcionalidade ou entrega 1]
- [Funcionalidade ou entrega 2]

### 4.2. Fora do Escopo (Out-of-Scope / Non-Goals)
<!-- Essencial para alinhar expectativas e evitar aumento descontrolado de escopo (scope creep). -->
- [O que NÃO será feito nesta versão e por quê]

## 5. Jornada do Usuário (Alto Nível)
1. [Passo 1: Gatilho inicial do usuário]
2. [Passo 2: Ação principal no sistema]
3. [Passo 3: Resultado visível e confirmação]

## 6. Riscos, Premissas e Perguntas em Aberto
- **Premissas:** [Ex.: O gateway de pagamento já suporta webhooks v2]
- **Riscos:** [Ex.: Pico de tráfego durante campanhas sazonais]
- **Perguntas em Aberto:** [Dúvidas de negócio ou legais que precisam de resposta antes do desenvolvimento]
```

---

# 2. TEMPLATE DE SRS (Software Requirements Specification — ISO/IEC/IEEE 29148)

```markdown
# SRS: [Nome do Sistema / Módulo]
- **Norma de Referência:** ISO/IEC/IEEE 29148
- **Versão:** 1.0
- **Rastreabilidade PRD:** [Link ou ID do PRD correspondente]

## 1. Introdução
### 1.1. Propósito
<!-- Especifique o objetivo deste documento e o público-alvo (desenvolvedores, QA, arquitetos). -->
[Texto]

### 1.2. Escopo do Sistema
<!-- Nome do software, o que ele fará e o que não fará em nível técnico. -->
[Texto]

### 1.3. Definições, Acrônimos e Abreviações
| Termo / Sigla | Definição |
| :--- | :--- |
| [Ex.: SLA] | [Service Level Agreement — Acordo de Nível de Serviço] |

## 2. Visão Geral e Interfaces Externas
### 2.1. Perspectiva do Produto
<!-- O sistema é independente, um microsserviço novo ou módulo de um ecossistema existente? -->
[Texto]

### 2.2. Interfaces Externas
- **Interfaces de Usuário (UI):** [Ex.: Aplicação Web responsiva (React) e App Mobile]
- **Interfaces de Software / APIs:** [Ex.: Integração REST/JSON com ERP legado e mensageria via Kafka]
- **Interfaces de Comunicação:** [Ex.: HTTPS/TLS 1.3, gRPC interno]

### 2.3. Restrições e Dependências
- [Ex.: Conformidade obrigatória com LGPD; hospedagem restrita à região sa-east-1]

## 3. Requisitos Funcionais (RF)
<!-- REGRAS ISO 29148: Cada requisito deve ser singular, verificável, não ambíguo e escrito na voz ativa ("O sistema DEVE..."). -->

### RF-001: [Título Curto do Requisito]
- **Descrição:** O sistema DEVE [ação clara e mensurável] quando [condição/gatilho].
- **Prioridade:** Alta (Must Have) | Média (Should Have) | Baixa (Could Have)
- **Origem (PRD):** [OBJ-01]
- **Regras de Negócio:**
  - `RN-01`: [Ex.: O valor mínimo da transação deve ser R$ 1,00]
- **Critérios de Aceite (BDD):**
  - **Dado** que [pré-condição / estado inicial],
  - **Quando** [ação executada pelo ator ou evento],
  - **Então** o sistema deve [resultado observável e verificável].

## 4. Requisitos Não Funcionais (RNF / Atributos de Qualidade)
<!-- PROIBIDO usar termos subjetivos ("rápido", "escalável", "seguro") sem métricas numéricas. -->

| ID | Categoria | Descrição e Métrica Alvo (Verificável) | Método de Verificação |
| :--- | :--- | :--- | :--- |
| **RNF-001** | Desempenho | O endpoint de checkout DEVE responder com tempo de latência p95 inferior a 250 ms sob carga de 500 requisições/segundo. | Teste de carga (k6 / JMeter) |
| **RNF-002** | Disponibilidade | O serviço DEVE manter disponibilidade mínima de 99,9% ao mês (downtime máximo de ~43 minutos/mês). | Monitoramento APM / Synthetic |
| **RNF-003** | Segurança | Todos os dados sensíveis (PII) DEVEM ser criptografados em trânsito (TLS 1.3) e em repouso (AES-256). | Auditoria de segurança / SAST |
| **RNF-004** | Observabilidade | Todas as requisições DEVEM propagar um `X-Correlation-ID` e emitir logs estruturados em JSON. | Inspeção de logs / Tracing |

## 5. Matriz de Rastreabilidade
| Objetivo PRD | Requisito (SRS) | Componente / Contêiner (C4) | Caso de Teste |
| :--- | :--- | :--- | :--- |
| OBJ-01 | RF-001, RNF-001 | API Gateway, Checkout Service | CT-001, CT-002 |
```

---

# 3. TEMPLATE DE ADR (Architecture Decision Record — Padrão MADR)

```markdown
# ADR-[0001]: [Título curto da decisão em forma imperativa — Ex.: Adotar Apache Kafka para mensageria assíncrona]

- **Status:** Proposto | Aceito | Rejeitado | Depreciado | Substituído por [ADR-XXXX]
- **Data:** [AAAA-MM-DD]
- **Decisores:** [Nomes ou papéis envolvidos]
- **Requisitos Relacionados:** [RF-001, RNF-001]

## Contexto e Declaração do Problema
<!-- Descreva o contexto técnico e de negócio e formule o problema em 2 ou 3 frases claras. -->
[Texto]

## Drivers de Decisão
<!-- Fatores que mais influenciam esta escolha arquitetural. -->
- [Driver 1: Ex.: Necessidade de desacoplamento entre produtor e múltiplos consumidores]
- [Driver 2: Ex.: Garantia de ordenação de eventos por chave de partição]
- [Driver 3: Ex.: Restrição de orçamento e tamanho reduzido da equipe de operações]

## Opções Consideradas
1. **[Opção 1 — Ex.: Apache Kafka (Gerenciado)]**
2. **[Opção 2 — Ex.: RabbitMQ]**
3. **[Opção 3 — Ex.: AWS SQS + SNS]**

## Análise das Opções

### Opção 1: [Nome da Opção 1]
- **Prós:**
  - [Ponto positivo técnico ou operacional]
- **Contras:**
  - [Ponto negativo, custo ou complexidade]

### Opção 2: [Nome da Opção 2]
- **Prós:**
  - [Ponto positivo]
- **Contras:**
  - [Ponto negativo]

## Decisão Escolhida
**Opção escolhida:** "[Nome da Opção Escolhida]", porque [justificativa direta conectada aos Drivers de Decisão].

## Consequências
- **Positivas:**
  - [Ex.: Suporte nativo a replay de eventos e alta vazão]
- **Negativas / Trade-offs Assumidos:**
  - [Ex.: Maior curva de aprendizado para configuração de consumidores e gerenciamento de schemas]
- **Ações de Mitigação:**
  - [Ex.: Adotar Schema Registry e criar templates padronizados de consumo]
```

---

# 4. EXEMPLOS DE DIAGRAMAS EM PLANTUML (C4 MODEL & UML)

## 4.1. C4 Model — Nível 1: Diagrama de Contexto (System Context)
```plantuml
@startuml C4_Context
!include [https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml](https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml)

LAYOUT_WITH_LEGEND()

title Diagrama de Contexto do Sistema - Plataforma de Pagamentos

Person(cliente, "Cliente", "Usuário final que realiza compras e pagamentos.")
System(sistema_pagamentos, "Plataforma de Pagamentos", "Processa cobranças, valida antifraude e concilia transações.")
System_Ext(gateway_bancario, "Gateway Bancário / PIX", "Instituição financeira externa que liquida as transações.")
System_Ext(servico_email, "Provedor de E-mail", "Envia comprovantes e notificações transacionais.")

Rel(cliente, sistema_pagamentos, "Realiza pagamentos via", "HTTPS")
Rel(sistema_pagamentos, gateway_bancario, "Envia ordens de liquidação para", "HTTPS / API REST")
Rel(sistema_pagamentos, servico_email, "Dispara notificações usando", "SMTP / API")

@enduml
```

## 4.2. C4 Model — Nível 2: Diagrama de Contêineres (Container Diagram)
```plantuml
@startuml C4_Container
!include [https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml](https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml)

LAYOUT_WITH_LEGEND()

title Diagrama de Contêineres - Plataforma de Pagamentos

Person(cliente, "Cliente", "Usuário final")

System_Boundary(c1, "Plataforma de Pagamentos") {
    Container(spa, "Aplicação Web", "React / TypeScript", "Interface onde o cliente inicia o pagamento.")
    Container(api_gateway, "API Gateway", "Kong / NGINX", "Roteamento, rate limiting e autenticação JWT.")
    Container(payment_service, "Serviço de Pagamentos", "Java / Spring Boot", "Orquestra o ciclo de vida da transação e regras de negócio.")
    Container(worker_conciliacao, "Worker de Conciliação", "Go", "Processa eventos assíncronos de confirmação bancária.")
    ContainerDb(db_pagamentos, "Banco de Pagamentos", "PostgreSQL", "Armazena transações, estados e histórico contábil.")
    ContainerQueue(broker, "Message Broker", "Apache Kafka", "Barramento de eventos de domínio (PagamentoCriado, PagamentoConfirmado).")
}

System_Ext(gateway_bancario, "Gateway Bancário", "API Externa")

Rel(cliente, spa, "Acessa", "HTTPS")
Rel(spa, api_gateway, "Faz chamadas de API", "JSON/HTTPS")
Rel(api_gateway, payment_service, "Encaminha requisições", "REST/HTTPS")
Rel(payment_service, db_pagamentos, "Lê e grava transações", "JDBC/SSL")
Rel(payment_service, broker, "Publica eventos", "Kafka Protocol")
Rel(broker, worker_conciliacao, "Consome eventos", "Kafka Protocol")
Rel(worker_conciliacao, gateway_bancario, "Consulta/liquida", "HTTPS")

@enduml
```

## 4.3. UML — Diagrama de Sequência (Fluxo Síncrono + Assíncrono)
```plantuml
@startuml Sequencia_Pagamento
autonumber
skinparam style strictuml

actor "Cliente" as C
participant "API Gateway" as GW
participant "Payment Service" as PS
database "PostgreSQL" as DB
queue "Kafka Broker" as K
participant "Gateway Bancário" as EXT

C -> GW : POST /v1/pagamentos (Token JWT, Payload)
activate GW
GW -> PS : encaminharPagamento(Payload)
activate PS

PS -> DB : INSERT transacao (status = PENDENTE)
activate DB
DB --> PS : transacaoId
deactivate DB

PS -> EXT : solicitarCobranca(transacaoId, valor)
activate EXT
alt Cobrança Aceita
    EXT --> PS : 200 OK (protocoloExterno)
    PS -> DB : UPDATE status = PROCESSANDO
    PS -> K : publicar(EventoPagamentoIniciado)
    PS --> GW : 202 Accepted (transacaoId)
    GW --> C : 202 Accepted
else Falha ou Timeout no Gateway
    EXT --> PS : 504 Gateway Timeout
    deactivate EXT
    PS -> DB : UPDATE status = FALHA_COMUNICACAO
    PS --> GW : 502 Bad Gateway
    GW --> C : 502 Bad Gateway
end

deactivate PS
deactivate GW
@enduml
```

## 4.4. UML — Diagrama de Máquina de Estados (Ciclo de Vida de Entidade)
```plantuml
@startuml Estados_Transacao
skinparam state {
  BackgroundColor #F8F9FA
  BorderColor #343A40
}

[*] --> CRIADA : iniciarPagamento()

CRIADA --> PENDENTE_AUTORIZACAO : validarDados()
CRIADA --> CANCELADA : dadosInvalidos()

PENDENTE_AUTORIZACAO --> APROVADA : webhookConfirmacao()
PENDENTE_AUTORIZACAO --> RECUSADA : webhookRecusa()
PENDENTE_AUTORIZACAO --> EXPIRADA : timeoutSLA()

APROVADA --> ESTORNADA : solicitarEstorno()

RECUSADA --> [*]
CANCELADA --> [*]
EXPIRADA --> [*]
ESTORNADA --> [*]
@enduml
```

## 4.5. UML — Diagrama de Classes (Modelo de Domínio)
```plantuml
@startuml Dominio_Pagamentos
skinparam classAttributeIconSize 0

class Pedido {
  +id: UUID
  +clienteId: UUID
  +valorTotal: BigDecimal
  +status: StatusPedido
  +criar(): void
  +calcularTotal(): BigDecimal
}

class Transacao {
  +id: UUID
  +protocoloExterno: String
  +valor: BigDecimal
  +metodo: MetodoPagamento
  +status: StatusTransacao
  +dataCriacao: Instant
  +aprovar(protocolo: String): void
  +recusar(motivo: String): void
}

enum StatusTransacao {
  CRIADA
  PENDENTE_AUTORIZACAO
  APROVADA
  RECUSADA
  ESTORNADA
}

enum MetodoPagamento {
  PIX
  CARTAO_CREDITO
  BOLETO
}

Pedido "1" *-- "1..*" Transacao : possui >
Transacao --> StatusTransacao
Transacao --> MetodoPagamento
@enduml
```