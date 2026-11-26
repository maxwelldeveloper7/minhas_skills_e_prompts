# CASO DE ESTUDO DE REFERÊNCIA: SISTEMA DE COBRANÇA INSTANTÂNEA VIA PIX (ECOMMERCE)

Este documento demonstra a aplicação prática e rastreável de **PRD**, **SRS (ISO/IEC/IEEE 29148)**, **C4 Model**, **UML** e **ADR (MADR)** em um cenário real de engenharia de software.

---

# PARTE 1: PRD (Product Requirements Document)

## PRD: Pagamento Instantâneo via PIX com Confirmação em Tempo Real
- **Autor:** Time de Produto & Engenharia de Pagamentos
- **Status:** Aprovado
- **Data:** 2026-11-25
- **Versão:** 1.0

## 1. Contexto e Problema
- **Cenário Atual:** Hoje o e-commerce aceita apenas cartão de crédito e boleto bancário. Clientes sem limite no cartão recorrem ao boleto, que leva até 48 horas para compensar.
- **Problema Principal:** 38% dos pedidos gerados via boleto são abandonados antes da compensação, gerando perda direta de receita e bloqueio temporário de estoque durante a espera.
- **Evidências / Dados:** Pesquisa com 1.200 clientes abandonadores mostrou que 64% concluiriam a compra imediatamente se houvesse opção de pagamento instantâneo via PIX com liberação imediata do pedido.

## 2. Objetivos e Métricas de Sucesso (KPIs)
| ID | Objetivo de Negócio | Métrica (KPI) | Baseline Atual | Meta (60 dias) |
| :--- | :--- | :--- | :--- | :--- |
| **OBJ-01** | Aumentar a conversão no checkout | Taxa de conversão geral do checkout | 41,0% | >= 49,0% |
| **OBJ-02** | Reduzir pedidos não pagos por demora | Taxa de abandono pós-geração de cobrança | 38,0% | <= 12,0% |
| **OBJ-03** | Acelerar liberação logística | Tempo médio entre pagamento e aprovação | 26 horas | <= 10 segundos |

## 3. Personas e Atores
- **Comprador Final:** Cliente que deseja pagar rapidamente pelo celular (QR Code ou Copia e Cola) e receber confirmação imediata.
- **Operador Financeiro:** Analista interno que acompanha conciliação, estornos e falhas de liquidação no painel administrativo.

## 4. Escopo e Não-Escopo
### 4.1. Dentro do Escopo (In-Scope)
- Geração de cobrança PIX dinâmica (QR Code imagem + código Copia e Cola) com expiração de 15 minutos.
- Recebimento assíncrono de confirmação via Webhook do Provedor de Serviços de Pagamento (PSP).
- Atualização em tempo real da tela do comprador (sem necessidade de recarregar a página).
- Estorno total automático em caso de cancelamento do pedido pelo operador financeiro.

### 4.2. Fora do Escopo (Out-of-Scope / Non-Goals)
- PIX Parcelado ou PIX Recorrente/Automático (previsto apenas para a Fase 2).
- Estorno parcial de itens de um mesmo pedido.
- Integração direta com o SPI/Banco Central (usaremos um PSP homologado).

## 5. Jornada do Usuário (Alto Nível)
1. O comprador seleciona **PIX** na etapa de pagamento do checkout e clica em *Finalizar Compra*.
2. O sistema exibe o QR Code, o código *Copia e Cola* e um cronômetro regressivo de 15 minutos.
3. O comprador paga pelo aplicativo do seu banco.
4. Em poucos segundos, a tela de checkout atualiza automaticamente para *Pagamento Confirmado* e dispara o fluxo de separação do pedido.

## 6. Riscos, Premissas e Perguntas em Aberto
- **Premissas:** O PSP contratado garante entrega de webhooks com assinatura HMAC-SHA256 e política de *retry* exponencial por até 24 horas.
- **Riscos:** Instabilidade momentânea do PSP ou do DICT/BACEN em horários de pico (ex.: Black Friday).
- **Perguntas em Aberto:** Nenhuma pendente para o MVP.

---

# PARTE 2: SRS (Software Requirements Specification — ISO/IEC/IEEE 29148)

## SRS: Módulo de Cobrança PIX (v1.0)
- **Norma de Referência:** ISO/IEC/IEEE 29148
- **Rastreabilidade PRD:** `PRD-PIX-2026-01`

## 1. Introdução
### 1.1. Propósito
Especificar os requisitos funcionais, não funcionais e interfaces externas do microsserviço responsável pelo ciclo de vida de cobranças PIX.

### 1.2. Escopo do Sistema
O **PIX Payment Service** é responsável por criar cobranças junto ao PSP externo, gerenciar o estado da transação, processar notificações de liquidação de forma idempotente, notificar o domínio de Pedidos e executar estornos.

### 1.3. Definições e Acrônimos
| Termo | Definição |
| :--- | :--- |
| **PSP** | Provedor de Serviços de Pagamento (gateway financeiro conectado ao BACEN). |
| **TxID** | Identificador único da transação PIX gerado pelo sistema com 32 caracteres alfanuméricos. |
| **Idempotência** | Propriedade que garante que o reprocessamento da mesma mensagem não altere o estado além da primeira execução. |

## 2. Visão Geral e Interfaces Externas
### 2.1. Interfaces Externas
- **UI (Frontend Web/Mobile):** Consome API REST (`POST /v1/pix/cobrancas`) e escuta atualizações via Server-Sent Events (`GET /v1/pix/cobrancas/{txId}/stream`).
- **PSP Externo:** API REST síncrona para criação/estorno de cobrança e endpoint Webhook assíncrono (`POST /v1/webhooks/psp/pix`) para recebimento de liquidação.
- **Mensageria Interna:** Publica eventos no tópico `pagamentos.eventos` (Apache Kafka) para o Serviço de Pedidos.

### 2.2. Restrições
- Conformidade obrigatória com a **LGPD** (CPF do pagador deve ser mascarado em logs).
- Chaves de API e segredos HMAC do PSP devem ser armazenados exclusivamente em cofre de segredos (Vault/Secrets Manager).

## 3. Requisitos Funcionais (RF)

### RF-001: Gerar Cobrança PIX Dinâmica
- **Descrição:** O sistema DEVE gerar uma cobrança PIX única vinculada a um `pedidoId` válido, retornando o `txId`, a imagem do QR Code em Base64, o código *Copia e Cola* (EMV) e o timestamp de expiração (criação + 15 minutos).
- **Prioridade:** Alta (Must Have)
- **Origem (PRD):** `OBJ-01`
- **Regras de Negócio:**
  - `RN-01`: O valor da cobrança deve ser estritamente maior que R$ 0,01 e idêntico ao valor líquido do pedido.
  - `RN-02`: Se já existir uma cobrança com status `AGUARDANDO_PAGAMENTO` e não expirada para o mesmo `pedidoId`, o sistema DEVE retornar a cobrança existente em vez de criar uma nova.
- **Critérios de Aceite (BDD):**
  - **Dado** que existe um pedido válido `PED-100` no valor de R$ 150,00 sem cobrança ativa,
  - **Quando** o cliente solicita o pagamento via PIX,
  - **Então** o sistema deve registrar a transação com status `AGUARDANDO_PAGAMENTO` e retornar HTTP `201 Created` com QR Code, código EMV e validade de 15 minutos.

### RF-002: Processar Liquidação via Webhook de Forma Idempotente
- **Descrição:** O sistema DEVE validar a assinatura HMAC-SHA256 das notificações recebidas no endpoint de webhook do PSP, atualizar o status da cobrança para `PAGO` e publicar o evento `PagamentoPixConfirmado` no barramento de eventos.
- **Prioridade:** Alta (Must Have)
- **Origem (PRD):** `OBJ-02`, `OBJ-03`
- **Regras de Negócio:**
  - `RN-03`: Notificações com assinatura HMAC inválida devem ser rejeitadas imediatamente com HTTP `401 Unauthorized` e gerar alerta de segurança.
  - `RN-04`: Se o mesmo `endToEndId` (identificador BACEN) for recebido mais de uma vez, o sistema DEVE responder HTTP `200 OK` sem duplicar eventos ou alterar dados já consolidados.
- **Critérios de Aceite (BDD):**
  - **Dado** que a cobrança `TX-999` está com status `AGUARDANDO_PAGAMENTO`,
  - **Quando** o PSP envia um webhook autenticado confirmando a liquidação de R$ 150,00,
  - **Então** o status muda para `PAGO`, a data de liquidação é persistida e o evento `PagamentoPixConfirmado` é publicado em até 1 segundo.

### RF-003: Expirar Cobranças Não Pagas Automaticamente
- **Descrição:** O sistema DEVE alterar o status de cobranças que ultrapassarem o prazo de 15 minutos sem confirmação para `EXPIRADO` e publicar o evento `PagamentoPixExpirado` para liberação de estoque.
- **Prioridade:** Alta (Must Have)
- **Origem (PRD):** `OBJ-02`
- **Critérios de Aceite (BDD):**
  - **Dado** que a cobrança `TX-999` foi criada às 10:00:00 e permanece `AGUARDANDO_PAGAMENTO`,
  - **Quando** o relógio atingir 10:15:30 (tolerância de 30s),
  - **Então** o status deve ser atualizado para `EXPIRADO` e o evento `PagamentoPixExpirado` deve ser publicado.

### RF-004: Executar Estorno Total de Cobrança Paga
- **Descrição:** O sistema DEVE permitir que um operador financeiro autenticado solicite o estorno total de uma cobrança com status `PAGO`, acionando a API de devolução do PSP e atualizando o status para `ESTORNADO`.
- **Prioridade:** Média (Should Have)
- **Origem (PRD):** Escopo Operacional
- **Critérios de Aceite (BDD):**
  - **Dado** que a cobrança `TX-999` possui status `PAGO`,
  - **Quando** o operador solicita o estorno informando o motivo,
  - **Então** o sistema solicita a devolução ao PSP e atualiza o status para `ESTORNADO` após confirmação.

## 4. Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição e Métrica Alvo (Verificável) | Método de Verificação |
| :--- | :--- | :--- | :--- |
| **RNF-001** | Desempenho | O endpoint `POST /v1/pix/cobrancas` DEVE apresentar latência **p95 <= 300 ms** e **p99 <= 600 ms** sob carga de 300 req/s (excluindo latência externa do PSP). | Teste de carga (k6) |
| **RNF-002** | Tempo Real | A notificação de pagamento confirmado DEVE chegar à interface do comprador em **<= 3 segundos** após o recebimento do webhook do PSP (p95). | Teste E2E sintético |
| **RNF-003** | Disponibilidade | O serviço de pagamentos PIX DEVE operar com disponibilidade mínima de **99,95%** ao mês (máximo de 21,6 minutos de indisponibilidade mensal). | Monitoramento APM |
| **RNF-004** | Segurança | 100% dos webhooks externos DEVEM ser validados via HMAC-SHA256 e todas as comunicações externas DEVEM utilizar **TLS 1.3**. | Pentest / Revisão de código |
| **RNF-005** | Resiliência | Chamadas síncronas ao PSP DEVEM implementar *timeout* de **3 segundos** e *Circuit Breaker* (abertura após 50% de falhas em janela de 10s). | Teste de caos / Falha injetada |

## 5. Matriz de Rastreabilidade
| Objetivo PRD | Requisitos (SRS) | Contêineres / Componentes (C4) | Decisão Arquitetural |
| :--- | :--- | :--- | :--- |
| `OBJ-01` | `RF-001`, `RNF-001`, `RNF-005` | `PIX Payment Service`, `PostgreSQL` | — |
| `OBJ-02` | `RF-002`, `RF-003`, `RNF-004` | `PIX Payment Service`, `Expiration Worker`, `Kafka` | — |
| `OBJ-03` | `RF-002`, `RNF-002` | `PIX Payment Service`, `Redis Pub/Sub`, `Checkout Web` | `ADR-0001` |

---

# PARTE 3: DIAGRAMAS DE ARQUITETURA E COMPORTAMENTO (PLANTUML)

## 3.1. C4 Model — Nível 2: Diagrama de Contêineres
```plantuml
@startuml C4_Container_PIX
!include [https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml](https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml)

LAYOUT_WITH_LEGEND()

title Diagrama de Contêineres - Módulo de Pagamento PIX

Person(comprador, "Comprador", "Cliente final realizando compra no e-commerce.")
Person(operador, "Operador Financeiro", "Analista interno de conciliação e estornos.")

System_Boundary(ecommerce_pix, "Ecossistema de Pagamentos PIX") {
    Container(checkout_web, "Checkout Web App", "React / TypeScript", "Exibe QR Code PIX e escuta confirmação via SSE.")
    Container(api_gateway, "API Gateway", "Kong", "Autenticação JWT, Rate Limiting e roteamento.")
    Container(pix_service, "PIX Payment Service", "Java 21 / Spring Boot", "Gerencia cobranças, webhooks, estornos e stream SSE.")
    Container(exp_worker, "Expiration Worker", "Java 21 / Spring Scheduler", "Verifica e expira cobranças vencidas (> 15 min).")
    ContainerDb(pix_db, "PIX Database", "PostgreSQL 16", "Armazena cobranças, histórico de estados e chaves de idempotência.")
    ContainerDb(redis_pubsub, "Redis Cache & Pub/Sub", "Redis 7", "Coordena eventos em tempo real entre instâncias do PIX Service para SSE.")
    ContainerQueue(kafka, "Event Bus", "Apache Kafka", "Publica eventos de domínio (PagamentoPixConfirmado, Expirado).")
}

System_Ext(psp, "PSP Bancário", "Gateway PIX homologado no Banco Central.")
System_Ext(order_service, "Order Service", "Domínio externo que gerencia pedidos e reserva de estoque.")

Rel(comprador, checkout_web, "Paga pedido via", "HTTPS")
Rel(operador, api_gateway, "Solicita estorno via", "HTTPS / JWT")
Rel(checkout_web, api_gateway, "Cria cobrança e abre stream SSE", "HTTPS / SSE")
Rel(api_gateway, pix_service, "Encaminha requisições", "REST / HTTPS")
Rel(psp, api_gateway, "Envia webhook de liquidação", "HTTPS / HMAC")

Rel(pix_service, psp, "Cria cobrança e solicita estorno", "REST / TLS 1.3")
Rel(pix_service, pix_db, "Lê e grava transações", "JDBC / SSL")
Rel(pix_service, redis_pubsub, "Publica/escuta notificação de tela", "RESP")
Rel(pix_service, kafka, "Publica eventos de domínio", "Kafka Protocol")

Rel(exp_worker, pix_db, "Consulta cobranças vencidas", "JDBC / SSL")
Rel(exp_worker, kafka, "Publica PagamentoPixExpirado", "Kafka Protocol")
Rel(kafka, order_service, "Consome eventos de pagamento", "Kafka Protocol")

@enduml
```

## 3.2. UML — Diagrama de Sequência (Criação, Liquidação Webhook e Notificação SSE)
```plantuml
@startuml Sequencia_Fluxo_PIX
autonumber
skinparam style strictuml

actor "Comprador" as User
participant "Checkout Web" as Web
participant "PIX Service" as Pix
database "PostgreSQL" as DB
participant "Redis Pub/Sub" as Redis
queue "Kafka" as Kafka
participant "PSP Bancário" as PSP

== Fase 1: Geração da Cobrança ==
User -> Web : Seleciona PIX e clica em Pagar
Web -> Pix : POST /v1/pix/cobrancas (pedidoId, valor)
activate Pix
Pix -> DB : SELECT cobranca ativa WHERE pedidoId
DB --> Pix : Nenhuma encontrada
Pix -> PSP : POST /psp/v1/cob (txId, valor, expiracao=900s)
activate PSP
PSP --> Pix : 201 Created (qrCodeBase64, emvCopiaCola)
deactivate PSP
Pix -> DB : INSERT cobranca (status=AGUARDANDO_PAGAMENTO)
Pix --> Web : 201 Created (txId, qrCode, emv)
deactivate Pix

Web -> Pix : GET /v1/pix/cobrancas/{txId}/stream (Abre conexão SSE)
activate Pix
note right of Web : Cliente aguarda atualização em tempo real

== Fase 2: Liquidação Assíncrona ==
User -> PSP : Paga QR Code no app do banco
PSP -> Pix : POST /v1/webhooks/psp/pix (txId, endToEndId, HMAC)
activate Pix
Pix -> Pix : validarAssinaturaHMAC()
Pix -> DB : UPDATE status=PAGO, endToEndId WHERE txId (Idempotente)
Pix -> Kafka : publicar(PagamentoPixConfirmado)
Pix -> Redis : PUBLISH canal:txId ("PAGO")
Pix --> PSP : 200 OK
deactivate Pix

Redis --> Pix : Mensagem recebida na instância com SSE aberto
Pix --> Web : SSE Event: { "status": "PAGO" }
deactivate Pix
Web --> User : Exibe tela "Pagamento Confirmado!"

@enduml
```

## 3.3. UML — Diagrama de Máquina de Estados (Ciclo de Vida da Cobrança PIX)
```plantuml
@startuml Estados_Cobranca_PIX
skinparam state {
  BackgroundColor #F8F9FA
  BorderColor #2B2D42
}

[*] --> AGUARDANDO_PAGAMENTO : criarCobranca() [RF-001]

AGUARDANDO_PAGAMENTO --> PAGO : receberWebhookLiquidacao() [RF-002]
AGUARDANDO_PAGAMENTO --> EXPIRADO : atingirTempoLimite15Min() [RF-003]
AGUARDANDO_PAGAMENTO --> FALHA_PSP : erroIntegracaoPSP()

PAGO --> ESTORNADO : confirmarEstornoPSP() [RF-004]

EXPIRADO --> [*]
FALHA_PSP --> [*]
ESTORNADO --> [*]

@enduml
```

---

# PARTE 4: ADR (Architecture Decision Record — Padrão MADR)

## ADR-0001: Utilizar Server-Sent Events (SSE) com Redis Pub/Sub para atualização em tempo real do status PIX

- **Status:** Aceito
- **Data:** 2026-11-25
- **Decisores:** Arquitetura de Pagamentos, Tech Lead Frontend, SRE
- **Requisitos Relacionados:** `RF-002`, `RNF-002`, `OBJ-03`

## Contexto e Declaração do Problema
Após exibir o QR Code PIX no checkout, o sistema precisa atualizar a tela do comprador em menos de 3 segundos (`RNF-002`) assim que o webhook de liquidação do PSP for processado, sem exigir que o usuário clique em "Já paguei" ou atualize a página manualmente. O `PIX Payment Service` roda em múltiplas réplicas (Kubernetes), o que significa que a instância que recebe o webhook do PSP geralmente não é a mesma que mantém a conexão aberta com o navegador do cliente.

## Drivers de Decisão
- **Latência de entrega (`RNF-002`):** Atualização visual deve ocorrer em <= 3 segundos após o webhook.
- **Simplicidade operacional:** A comunicação é estritamente unidirecional (servidor -> cliente) após a geração do QR Code.
- **Escalabilidade horizontal:** Deve funcionar perfeitamente com auto-scaling de múltiplos pods no Kubernetes.
- **Compatibilidade de rede:** Deve atravessar proxies corporativos e firewalls móveis sem bloqueios.

## Opções Consideradas
1. **Short Polling (Cliente consulta `GET /status` a cada 2 segundos)**
2. **WebSockets Bidirecionais com Sticky Sessions**
3. **Server-Sent Events (SSE) sobre HTTP/2 + Redis Pub/Sub**

## Análise das Opções

### Opção 1: Short Polling (a cada 2s)
- **Prós:** Implementação trivial; totalmente *stateless* no backend.
- **Contras:** Gera alto volume de requisições inúteis ao banco de dados (95% retornam `AGUARDANDO_PAGAMENTO`), aumentando custo de infraestrutura e risco de saturação em picos de tráfego.

### Opção 2: WebSockets Bidirecionais
- **Prós:** Baixíssima latência e comunicação full-duplex.
- **Contras:** Complexidade desnecessária para um fluxo unidirecional; exige configuração de *sticky sessions* ou gerenciamento complexo de estado de conexões no API Gateway.

### Opção 3: Server-Sent Events (SSE) + Redis Pub/Sub
- **Prós:** Protocolo nativo sobre HTTP padrão (suportado nativamente pela API `EventSource` dos navegadores); reconexão automática embutida; o Redis Pub/Sub resolve o roteamento entre múltiplas réplicas do `PIX Service` com latência sub-milissegundo.
- **Contras:** Mantém conexões HTTP abertas por até 15 minutos (exige ajuste de *timeouts* no API Gateway/Ingress e monitoramento de *file descriptors*).

## Decisão Escolhida
**Opção escolhida:** **Server-Sent Events (SSE) + Redis Pub/Sub**, pois atende ao requisito de tempo real (`RNF-002`) sem o desperdício de recursos do *Short Polling* e sem a complexidade operacional de *WebSockets* bidirecionais.

## Consequências
- **Positivas:** Redução estimada de ~85% nas leituras desnecessárias ao PostgreSQL durante o checkout; atualização instantânea da UI (< 500 ms após webhook).
- **Negativas / Trade-offs Assumidos:** Necessidade de configurar *idle timeout* de 16 minutos na rota `/stream` do Kong API Gateway e implementar *heartbeat* (comentário SSE `:ping`) a cada 30 segundos para evitar encerramento por proxies intermediários.
- **Ações de Mitigação:** Configurar alerta de saturação de conexões ativas no Prometheus e implementar *fallback* automático para polling lento (10s) no frontend caso o navegador bloqueie SSE.