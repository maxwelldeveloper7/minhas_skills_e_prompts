# DOCUMENTAÇÃO DE ARQUITETURA (ARC42): MÓDULO DE COBRANÇA INSTANTÂNEA VIA PIX

- **Sistema / Produto:** Módulo de Cobrança PIX (Ecossistema de Pagamentos do E-commerce)
- **Versão:** 1.0
- **Status:** Aprovado
- **Data:** 2026-11-25
- **Autores / Arquitetos:** Arquitetura de Pagamentos, Tech Lead Frontend, SRE

---

## 1. Introdução e Metas (Introduction and Goals)

### 1.1. Visão Geral dos Requisitos
- **Objetivo Principal:** Reduzir o abandono de pedidos causado pela compensação lenta do boleto bancário, permitindo geração de cobrança PIX dinâmica (QR Code e Copia e Cola com expiração de 15 minutos), liquidação via webhook idempotente, atualização em tempo real no checkout e estorno total operado pelo financeiro.
- **Requisitos Funcionais Críticos:**
  - `RF-001`: Gerar cobrança PIX dinâmica vinculada ao `pedidoId` com validade de 15 minutos e reutilização de cobrança ativa não expirada.
  - `RF-002`: Processar liquidação via webhook com validação HMAC-SHA256, idempotência por `endToEndId` e publicação do evento `PagamentoPixConfirmado`.
  - `RF-003`: Expirar automaticamente cobranças pendentes após 15 minutos e publicar `PagamentoPixExpirado`.
  - `RF-004`: Executar estorno total de cobranças pagas mediante solicitação autenticada do operador financeiro.

### 1.2. Metas de Qualidade (Quality Goals)
| Prioridade | Atributo de Qualidade | Meta / Cenário Mensurável |
| :--- | :--- | :--- |
| **1** | Disponibilidade | Disponibilidade mínima de **99,95%** ao mês (máximo de 21,6 minutos de indisponibilidade mensal). |
| **2** | Latência e Tempo Real | Geração de cobrança com latência **p95 <= 300 ms** e **p99 <= 600 ms** a 300 req/s (excluindo latência do PSP); notificação de pagamento na UI em **<= 3 segundos** após webhook (p95). |
| **3** | Segurança e Resiliência | Validação HMAC-SHA256 em 100% dos webhooks, **TLS 1.3** em trânsito, mascaramento de PII (CPF) em logs, *timeout* de 3s e *Circuit Breaker* nas chamadas síncronas ao PSP. |

### 1.3. Stakeholders
| Papel / Grupo | Expectativas e Necessidades |
| :--- | :--- |
| **Comprador Final** | Gerar QR Code/Copia e Cola rapidamente e ver a confirmação na tela sem recarregar a página. |
| **Operador Financeiro** | Consultar conciliação, identificar falhas e acionar estorno total com segurança. |
| **Engenharia / SRE** | Manter serviços escaláveis em picos, observar latência/erros/filas e evitar duplicidade de cobranças ou eventos. |
| **Segurança e Compliance** | Garantir conformidade com a LGPD, proteção de credenciais em cofre e validação criptográfica de webhooks. |

---

## 2. Restrições Arquiteturais (Architecture Constraints)

- **Restrições Técnicas:** Backend em **Java 21 / Spring Boot**, frontend em **React / TypeScript**, banco relacional **PostgreSQL 16**, cache/pub-sub em **Redis 7**, mensageria em **Apache Kafka** e borda em **Kong API Gateway**.
- **Restrições Organizacionais e de Escopo:** MVP focado em PIX dinâmico, webhook de liquidação, atualização em tempo real e estorno total; PIX parcelado/recorrente, estorno parcial e integração direta com o SPI/BACEN ficam fora desta versão.
- **Restrições Legais, Regulatórias e de Segurança:** Conformidade obrigatória com a **LGPD** (CPF do pagador mascarado em logs); segredos HMAC e chaves de API armazenados exclusivamente em cofre de segredos.
- **Convenções e Padrões:** Comunicação externa via HTTPS/TLS 1.3, eventos publicados no tópico `pagamentos.eventos`, idempotência obrigatória em webhooks e cobranças ativas.

---

## 3. Contexto e Escopo (Context and Scope)

### 3.1. Contexto de Negócio (Business Context)

```plantuml
@startuml Arc42_PIX_Contexto_Negocio
!include [https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml](https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml)

LAYOUT_WITH_LEGEND()

title Contexto de Negócio - Módulo de Cobrança Instantânea via PIX

Person(comprador, "Comprador Final", "Seleciona PIX no checkout, paga no app bancário e acompanha a confirmação.")
Person(operador, "Operador Financeiro", "Consulta status de cobranças e solicita estorno total no painel.")
System(modulo_pix, "Módulo de Cobrança PIX", "Gera cobranças PIX dinâmicas, controla expiração e estornos, valida webhooks e publica eventos.")
System_Ext(psp_bancario, "PSP Bancário", "Provedor homologado que emite cobranças PIX, processa estornos e envia webhooks de liquidação.")
System_Ext(order_service, "Order Service", "Gerencia pedidos, reserva de estoque e liberação logística a partir dos eventos de pagamento.")

Rel(comprador, modulo_pix, "Solicita cobrança e recebe confirmação via", "HTTPS / SSE")
Rel(operador, modulo_pix, "Solicita estorno total via", "HTTPS / JWT")
Rel(modulo_pix, psp_bancario, "Cria cobranças e estornos em", "REST / TLS 1.3")
Rel(psp_bancario, modulo_pix, "Envia notificações de liquidação via", "Webhook HTTPS / HMAC-SHA256")
Rel(modulo_pix, order_service, "Publica eventos de domínio em", "Apache Kafka")

@enduml
```

| Parceiro / Ator Externo | Entrada (O que envia) | Saída (O que recebe) | Protocolo / Canal |
| :--- | :--- | :--- | :--- |
| **Comprador Final** | Solicitação de cobrança (`pedidoId`, `valor`) e abertura de stream de status (`txId`). | QR Code (Base64), código EMV Copia e Cola, expiração (15 min) e evento de confirmação. | HTTPS / REST e Server-Sent Events (SSE) |
| **Operador Financeiro** | Solicitação autenticada de estorno total (`txId`, motivo). | Confirmação de solicitação/efetivação do estorno. | HTTPS / REST (JWT) |
| **PSP Bancário** | Resposta síncrona de cobrança/estorno e webhook assíncrono de liquidação (`txId`, `endToEndId`, assinatura HMAC). | Requisições de criação de cobrança (`expiracao=900s`) e devolução/estorno. | REST / TLS 1.3 e Webhook HTTPS |
| **Order Service** | Consome eventos `PagamentoPixConfirmado` e `PagamentoPixExpirado`. | Recebe eventos publicados no tópico `pagamentos.eventos`. | Apache Kafka |

### 3.2. Contexto Técnico (Technical Context)
- **Borda e Transporte:** Requisições externas passam pelo **Kong API Gateway** sobre **HTTPS / TLS 1.3**, com autenticação JWT para rotas de usuários/operadores e validação de assinatura **HMAC-SHA256** no endpoint `POST /v1/webhooks/psp/pix`.
- **Comunicação em Tempo Real:** O frontend abre stream SSE em `GET /v1/pix/cobrancas/{txId}/stream`, coordenado entre instâncias via **Redis 7 Pub/Sub**.
- **Mensageria:** Eventos de domínio são publicados no tópico Kafka `pagamentos.eventos` com chaves de ordenação por transação/pedido.

---

## 4. Estratégia da Solução (Solution Strategy)

- **Estilo Arquitetural:** Serviço de domínio dedicado (**PIX Payment Service**) com processamento agendado de expiração (**Expiration Worker**), desacoplado do **Order Service** por eventos assíncronos no **Apache Kafka**.
- **Estratégia de Dados e Persistência:** **PostgreSQL 16** como fonte de verdade transacional para cobranças, histórico de estados e chaves de idempotência (`endToEndId` e cobrança ativa por `pedidoId`).
- **Estratégia de Tempo Real:** **Server-Sent Events (SSE)** acoplado a **Redis Pub/Sub** (`ADR-0001`), evitando *polling* contínuo no banco e dispensando *sticky sessions* de WebSocket.
- **Estratégia de Resiliência e Observabilidade:** *Timeout* de 3 segundos e *Circuit Breaker* (50% de falhas em janela de 10s) nas chamadas síncronas ao PSP, respostas HTTP `200 OK` idempotentes em webhooks duplicados, mascaramento de CPF em logs e métricas/alertas via APM/Prometheus.

---

## 5. Visão de Blocos (Building Block View)

### 5.1. Nível 1 — Visão Geral de Contêineres
```plantuml
@startuml Arc42_PIX_Building_Blocks_Containers
!include [https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml](https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml)

LAYOUT_WITH_LEGEND()

title Visão de Blocos (Nível 1 - Contêineres) - Módulo de Cobrança PIX

Person(comprador, "Comprador", "Cliente final no checkout.")
Person(operador, "Operador Financeiro", "Analista interno de estornos.")

System_Boundary(ecossistema_pix, "Módulo de Cobrança PIX") {
    Container(checkout_web, "Checkout Web App", "React / TypeScript", "Exibe QR Code/Copia e Cola, cronômetro de 15 min e escuta status via SSE.")
    Container(api_gateway, "API Gateway", "Kong", "Aplica TLS 1.3, autenticação JWT, rate limiting e roteamento.")
    Container(pix_service, "PIX Payment Service", "Java 21 / Spring Boot", "Gera cobranças, valida HMAC e idempotência de webhooks, processa estornos e expõe SSE.")
    Container(exp_worker, "Expiration Worker", "Java 21 / Spring Scheduler", "Localiza cobranças expiradas (> 15 min), atualiza status e publica evento de expiração.")
    ContainerDb(pix_db, "PIX Database", "PostgreSQL 16", "Persiste cobranças, transições de estado, endToEndId e dados de estorno.")
    ContainerDb(redis_pubsub, "Redis Cache & Pub/Sub", "Redis 7", "Distribui notificações de liquidação entre réplicas do PIX Service para streams SSE.")
    ContainerQueue(kafka, "Event Bus", "Apache Kafka", "Publica eventos PagamentoPixConfirmado e PagamentoPixExpirado no tópico pagamentos.eventos.")
}

System_Ext(psp, "PSP Bancário", "Gateway PIX externo.")
System_Ext(order_service, "Order Service", "Serviço de pedidos e estoque.")

Rel(comprador, checkout_web, "Paga pedido via", "HTTPS")
Rel(operador, api_gateway, "Solicita estorno via", "HTTPS / JWT")
Rel(checkout_web, api_gateway, "Cria cobrança e abre SSE", "HTTPS / SSE")
Rel(api_gateway, pix_service, "Encaminha requisições e webhooks", "REST / HTTPS")
Rel(psp, api_gateway, "Envia webhook de liquidação", "HTTPS / HMAC")

Rel(pix_service, psp, "Cria cobrança e solicita estorno", "REST / TLS 1.3 (timeout 3s)")
Rel(pix_service, pix_db, "Lê/grava cobranças e idempotência", "JDBC / SSL")
Rel(pix_service, redis_pubsub, "Publica/assina eventos SSE", "RESP")
Rel(pix_service, kafka, "Publica PagamentoPixConfirmado", "Kafka Protocol")

Rel(exp_worker, pix_db, "Consulta e expira cobranças vencidas", "JDBC / SSL")
Rel(exp_worker, kafka, "Publica PagamentoPixExpirado", "Kafka Protocol")
Rel(kafka, order_service, "Consome eventos de pagamento", "Kafka Protocol")

@enduml
```

### 5.2. Catálogo de Blocos / Contêineres
| Bloco / Contêiner | Responsabilidade | Interfaces / Dependências |
| :--- | :--- | :--- |
| **Checkout Web App** | Solicita cobrança PIX, exibe QR Code/EMV com validade de 15 min e atualiza a tela ao receber evento SSE. | Consome API via Kong e abre stream SSE `GET /v1/pix/cobrancas/{txId}/stream`. |
| **API Gateway (Kong)** | Termina TLS, valida JWT, aplica *rate limiting* e encaminha tráfego ao `PIX Payment Service`. | Expõe rotas externas; roteia para `PIX Payment Service`. |
| **PIX Payment Service** | Valida regras (`RN-01` a `RN-04`), cria cobrança no PSP, processa webhook com HMAC e idempotência, executa estorno total e publica eventos/SSE. | Depende de `PIX Database`, `PSP Bancário`, `Redis Pub/Sub` e `Apache Kafka`. |
| **Expiration Worker** | Varre cobranças em `AGUARDANDO_PAGAMENTO` com prazo expirado (> 15 min), marca como `EXPIRADO` e emite `PagamentoPixExpirado`. | Depende de `PIX Database` e `Apache Kafka`. |
| **PIX Database (PostgreSQL 16)** | Armazena cobranças, `txId`, `pedidoId`, `endToEndId`, timestamps e status do ciclo de vida. | Acessado por `PIX Payment Service` e `Expiration Worker`. |
| **Redis Cache & Pub/Sub** | Encaminha notificações de liquidação para a instância do `PIX Payment Service` que mantém a conexão SSE do cliente. | Acessado pelo `PIX Payment Service`. |
| **Event Bus (Apache Kafka)** | Transporta eventos assíncronos de confirmação e expiração para consumidores internos. | Tópico `pagamentos.eventos` consumido pelo `Order Service`. |

### 5.3. Nível 2 — Detalhamento do PIX Payment Service
- **Controlador REST & SSE:** Expõe `POST /v1/pix/cobrancas`, `POST /v1/webhooks/psp/pix`, `POST /v1/pix/cobrancas/{txId}/estornos` e `GET /v1/pix/cobrancas/{txId}/stream`.
- **Serviço de Cobrança e Regras (`RN-01`, `RN-02`):** Valida valor (`> R$ 0,01` igual ao pedido) e reaproveita cobrança `AGUARDANDO_PAGAMENTO` não expirada para o mesmo `pedidoId`.
- **Processador de Webhook (`RN-03`, `RN-04`):** Valida assinatura HMAC-SHA256 (rejeitando inválidas com `401 Unauthorized` e alerta de segurança) e aplica idempotência por `endToEndId` (retornando `200 OK` sem duplicar efeitos).
- **Cliente PSP Resiliente:** Invoca o PSP com *timeout* de 3 segundos e *Circuit Breaker* (50% de falhas em janela de 10s).

---

## 6. Visão em Tempo de Execução (Runtime View)

### 6.1. Cenário 1: Geração de Cobrança, Liquidação via Webhook e Notificação SSE
```plantuml
@startuml Arc42_PIX_Runtime_Fluxo_Principal
autonumber
skinparam style strictuml

actor "Comprador" as User
participant "Checkout Web" as Web
participant "PIX Payment Service" as Pix
database "PostgreSQL 16" as DB
participant "Redis Pub/Sub" as Redis
queue "Apache Kafka" as Kafka
participant "PSP Bancário" as PSP

== 1. Geração da Cobrança (RF-001) ==
User -> Web : Seleciona PIX e confirma
Web -> Pix : POST /v1/pix/cobrancas (pedidoId, valor)
activate Pix
Pix -> DB : Consulta cobrança ativa não expirada por pedidoId
DB --> Pix : Nenhuma ativa encontrada
Pix -> PSP : POST /psp/v1/cob (txId, valor, expiracao=900s) [timeout 3s]
activate PSP
PSP --> Pix : 201 Created (qrCodeBase64, emvCopiaCola)
deactivate PSP
Pix -> DB : Insere cobrança (status=AGUARDANDO_PAGAMENTO, expiraEm=+15m)
Pix --> Web : 201 Created (txId, qrCode, emv, expiraEm)
deactivate Pix

Web -> Pix : GET /v1/pix/cobrancas/{txId}/stream (Abre SSE)
activate Pix

== 2. Liquidação e Atualização em Tempo Real (RF-002 / RNF-002) ==
User -> PSP : Paga PIX no aplicativo bancário
PSP -> Pix : POST /v1/webhooks/psp/pix (txId, endToEndId, assinaturaHMAC)
activate Pix
Pix -> Pix : Valida HMAC-SHA256
Pix -> DB : Atualiza status=PAGO e registra endToEndId (idempotente)
Pix -> Kafka : Publica PagamentoPixConfirmado em pagamentos.eventos
Pix -> Redis : PUBLISH pix:status:{txId} ("PAGO")
Pix --> PSP : 200 OK
deactivate Pix

Redis --> Pix : Notifica instância com conexão SSE ativa
Pix --> Web : Evento SSE: status=PAGO
deactivate Pix
Web --> User : Exibe "Pagamento Confirmado" em <= 3s

@enduml
```

### 6.2. Cenário 2: Expiração, Estorno e Tratamento de Falhas
- **Expiração Automática (`RF-003`):** O `Expiration Worker` identifica cobranças em `AGUARDANDO_PAGAMENTO` vencidas após 15 minutos, atualiza para `EXPIRADO` e publica `PagamentoPixExpirado` no Kafka para liberação de estoque pelo `Order Service`.
- **Estorno Total (`RF-004`):** Operador financeiro autenticado solicita estorno de cobrança `PAGO`; o `PIX Payment Service` aciona a API de devolução do PSP e atualiza o status para `ESTORNADO` após confirmação.
- **Falha no PSP (`RNF-005`):** *Timeout* de 3s e abertura do *Circuit Breaker* após 50% de falhas em 10s evitam saturação de *threads* durante instabilidade do PSP.
- **HMAC Inválido (`RN-03`):** Webhooks com assinatura inválida retornam `401 Unauthorized` e disparam alerta de segurança sem alterar estado.

---

## 7. Visão de Implantação (Deployment View)

```plantuml
@startuml Arc42_PIX_Deployment
title Visão de Implantação - Módulo de Cobrança PIX

node "Nuvem (Multi-AZ / Região Principal)" {
    node "VPC Privada" {
        node "Camada de Borda" {
            artifact "Kong API Gateway\n(TLS 1.3 / JWT / Rate Limit)" as GW
        }
        node "Cluster de Aplicação (Autoscaling)" {
            artifact "Réplicas PIX Payment Service\n(Java 21 / REST + SSE)" as SVC
            artifact "Réplicas Expiration Worker\n(Java 21 / Scheduler)" as WRK
        }
        node "Camada de Dados e Mensageria" {
            database "PostgreSQL 16\n(Primária + Réplica)" as DB
            database "Redis 7\n(Cache / Pub-Sub SSE)" as RDS
            queue "Apache Kafka\n(Tópico pagamentos.eventos)" as KFK
        }
    }
}

node "Cofre de Segredos" {
    artifact "Chaves API PSP e Segredo HMAC" as SEC
}

GW --> SVC : Roteamento interno
SVC --> DB : JDBC / SSL
SVC --> RDS : RESP
SVC --> KFK : Publicação de eventos
WRK --> DB : JDBC / SSL
WRK --> KFK : Publicação de expiração
SVC ..> SEC : Leitura segura de segredos

@enduml
```

- **Ambientes:** Desenvolvimento, Homologação/Staging e Produção.
- **Escalabilidade e Redundância:** Réplicas múltiplas em alta disponibilidade para atender `99,95%` de disponibilidade mensal e `300 req/s` no `POST /v1/pix/cobrancas`, com *idle timeout* ajustado para rotas SSE e *heartbeat* periódico para evitar desconexão por proxies.

---

## 8. Conceitos Transversais (Crosscutting Concepts)

- **Segurança e LGPD:** Comunicação em **TLS 1.3**, validação obrigatória de assinatura **HMAC-SHA256** em webhooks, armazenamento de credenciais/segredos em cofre e mascaramento de CPF do pagador em logs.
- **Idempotência:** Reutilização de cobrança ativa não expirada por `pedidoId` (`RN-02`), deduplicação de webhooks pelo `endToEndId` (`RN-04`) e respostas `200 OK` seguras em reenvios.
- **Observabilidade:** Monitoramento de latência (`p95`/`p99`), disponibilidade (`99,95%`), estado do *Circuit Breaker*, falhas de assinatura HMAC (`401`) e atraso de entrega SSE (`<= 3s`).
- **Controle de Ciclo de Vida:** Estados explícitos (`AGUARDANDO_PAGAMENTO`, `PAGO`, `EXPIRADO`, `FALHA_PSP`, `ESTORNADO`) com transições controladas.

---

## 9. Decisões Arquiteturais (Architecture Decisions)

| ID ADR | Decisão | Status | Resumo do Trade-off |
| :--- | :--- | :--- | :--- |
| **ADR-0001** | Utilizar **Server-Sent Events (SSE)** sobre HTTP com **Redis Pub/Sub** para atualizar a tela do comprador em tempo real. | Aceito | Entrega em `<= 3s` (`RNF-002`) sem *polling* excessivo no banco ou *sticky sessions* de WebSocket; exige ajuste de *idle timeout* e *heartbeat* em conexões abertas por até 15 min. |

---

## 10. Requisitos de Qualidade (Quality Requirements)

### 10.1. Árvore de Qualidade (Quality Tree)
- **Desempenho e Tempo Real:** `p95 <= 300 ms` e `p99 <= 600 ms` na criação de cobrança a `300 req/s` (`RNF-001`); atualização visual na UI em `<= 3s` após webhook (`RNF-002`).
- **Disponibilidade e Resiliência:** Uptime mensal `>= 99,95%` (`RNF-003`), *timeout* de `3s` e *Circuit Breaker* (`50%` de falhas em janela de `10s`) nas chamadas ao PSP (`RNF-005`).
- **Segurança:** Validação HMAC-SHA256 em 100% dos webhooks, TLS 1.3 e mascaramento de CPF em logs (`RNF-004`).

### 10.2. Cenários de Qualidade Verificáveis
| ID Cenário | Atributo | Estímulo / Condição | Resposta Esperada e Métrica |
| :--- | :--- | :--- | :--- |
| **CQ-01** | Desempenho | Carga de `300 req/s` no `POST /v1/pix/cobrancas` (excluindo latência externa do PSP). | Latência **p95 <= 300 ms** e **p99 <= 600 ms** (verificado via `k6`). |
| **CQ-02** | Tempo Real | Recebimento de webhook válido de liquidação do PSP. | Interface do comprador atualizada em **<= 3 segundos** no p95 (verificado via teste E2E sintético). |
| **CQ-03** | Resiliência | Latência elevada ou falhas contínuas (`>= 50%` em `10s`) na API do PSP. | *Timeout* em `3s`, abertura do *Circuit Breaker* e proteção do pool de conexões do serviço. |
| **CQ-04** | Segurança | Envio de webhook ao `POST /v1/webhooks/psp/pix` com assinatura HMAC inválida. | Resposta imediata `401 Unauthorized`, geração de alerta de segurança e nenhuma alteração de estado. |

---

## 11. Riscos e Dívida Técnica (Risks and Technical Debt)

| ID | Tipo | Descrição do Risco ou Dívida | Severidade | Mitigação / Plano de Ação |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | Risco | Instabilidade ou degradação do PSP externo ou da infraestrutura PIX em picos de tráfego. | Alta | Aplicar *timeout* de `3s`, *Circuit Breaker* (50% em 10s), *retry* exponencial do PSP em webhooks e alertas operacionais. |
| **RSK-02** | Risco | Queda de conexões SSE longas (até 15 min) por *timeouts* intermediários ou reinício de réplicas. | Média | Configurar *idle timeout* adequado no gateway, enviar *heartbeat* periódico no stream e manter reconexão automática no frontend. |
| **TD-01** | Dívida Técnica | Escopo inicial restrito a estorno total, PIX imediato e delegação ao PSP em vez de integração direta SPI. | Média | Manter fronteira limpa no `PIX Payment Service` para evoluir estorno parcial, novas modalidades PIX e revisão de provedores em fases futuras. |

---

## 12. Glossário (Glossary)

| Termo | Definição no Contexto do Sistema |
| :--- | :--- |
| **PSP** | Provedor de Serviços de Pagamento externo homologado que emite cobranças PIX, processa estornos e envia webhooks de liquidação. |
| **TxID** | Identificador único da cobrança PIX gerado com 32 caracteres alfanuméricos. |
| **EndToEndId** | Identificador único da transação PIX no arranjo/BACEN usado para garantir idempotência no processamento de webhooks (`RN-04`). |
| **Idempotência** | Propriedade que assegura que repetir a mesma requisição ou webhook (mesmo `endToEndId` ou cobrança ativa para `pedidoId`) não gere efeitos duplicados. |
| **SSE (Server-Sent Events)** | Canal unidirecional sobre HTTP usado para enviar atualizações de status da cobrança ao frontend em tempo real. |