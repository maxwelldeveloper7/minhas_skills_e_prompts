# TEMPLATE DE DOCUMENTAÇÃO DE ARQUITETURA (PADRÃO ARC42 — 12 SEÇÕES)

- **Sistema / Produto:** [Nome do Sistema]
- **Versão:** 1.0
- **Status:** Rascunho | Em Revisão | Aprovado
- **Data:** [AAAA-MM-DD]
- **Autores / Arquitetos:** [Nomes ou papéis]

---

## 1. Introdução e Metas (Introduction and Goals)
<!-- Descreva os requisitos essenciais (não funcionais e funcionais-chave) e os motivadores que moldaram a arquitetura. -->

### 1.1. Visão Geral dos Requisitos
- **Objetivo Principal:** [Resumo em 2-3 frases do que o sistema faz e qual valor entrega]
- **Requisitos Funcionais Críticos:** [Referência aos RFs centrais do SRS, ex.: RF-001 a RF-004]

### 1.2. Metas de Qualidade (Quality Goals)
<!-- Liste os 3 a 5 atributos de qualidade mais críticos para o sucesso do sistema. -->
| Prioridade | Atributo de Qualidade | Meta / Cenário Mensurável |
| :--- | :--- | :--- |
| **1** | [Ex.: Disponibilidade] | [Ex.: >= 99,95% mensal] |
| **2** | [Ex.: Latência] | [Ex.: p95 <= 250 ms no fluxo principal] |
| **3** | [Ex.: Segurança / LGPD] | [Ex.: TLS 1.3, criptografia em repouso, mascaramento de PII] |

### 1.3. Stakeholders
| Papel / Grupo | Expectativas e Necessidades |
| :--- | :--- |
| **[Ex.: Usuários Finais]** | [Experiência fluida, respostas rápidas, confiabilidade] |
| **[Ex.: Equipe de Operações / SRE]** | [Observabilidade, deploys seguros, recuperação rápida a falhas] |
| **[Ex.: Compliance / Segurança]** | [Auditoria, proteção de dados, controle de acesso] |

---

## 2. Restrições Arquiteturais (Architecture Constraints)
<!-- Liste fatores externos ou internos que limitam a liberdade de escolha técnica e arquitetural. -->

- **Restrições Técnicas:** [Ex.: Stack homologada em Java/Spring ou TypeScript/Node; uso obrigatório de PostgreSQL / Kafka]
- **Restrições Organizacionais e de Prazo:** [Ex.: Entrega do MVP em 10 semanas; equipe com 5 engenheiros]
- **Restrições Legais, Regulatórias e de Segurança:** [Ex.: LGPD, PCI-DSS, residência de dados em região específica]
- **Convenções e Padrões:** [Ex.: OpenAPI 3.1, ADRs no formato MADR, pipelines CI/CD corporativos]

---

## 3. Contexto e Escopo (Context and Scope)
<!-- Defina o limite entre o sistema (dentro do escopo) e o ambiente externo (usuários, sistemas terceiros, canais). -->

### 3.1. Contexto de Negócio (Business Context)
<!-- Quais atores, sistemas externos e interfaces de negócio trocam informações com o sistema? -->

```plantuml
@startuml Arc42_Contexto_Negocio
!include [https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml](https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml)

LAYOUT_WITH_LEGEND()

title Contexto de Negócio - [Nome do Sistema]

Person(usuario_principal, "[Ator Principal]", "[Descrição do papel e interação]")
System(sistema_alvo, "[Nome do Sistema]", "[Responsabilidade central do sistema]")
System_Ext(sistema_externo_a, "[Sistema Externo A]", "[Integração / serviço de terceiros]")
System_Ext(sistema_externo_b, "[Sistema Externo B]", "[Provedor de identidade / notificação / pagamento]")

Rel(usuario_principal, sistema_alvo, "Utiliza funcionalidades via", "HTTPS / Web / Mobile")
Rel(sistema_alvo, sistema_externo_a, "Troca dados/eventos com", "REST / Webhook / Mensageria")
Rel(sistema_alvo, sistema_externo_b, "Integra com", "API / TLS 1.3")

@enduml
```

| Parceiro / Ator Externo | Entrada (O que envia) | Saída (O que recebe) | Protocolo / Canal |
| :--- | :--- | :--- | :--- |
| **[Sistema Externo A]** | [Dados/eventos recebidos] | [Comandos/consultas enviados] | [HTTPS / Kafka] |

### 3.2. Contexto Técnico (Technical Context)
<!-- Descreva protocolos de transporte, formatos de payload, autenticação e infraestrutura de borda. -->
- [Ex.: Todo tráfego externo passa por API Gateway com TLS 1.3 e autenticação OAuth2/OIDC (JWT).]
- [Ex.: Eventos assíncronos seguem envelope padrão com `eventId`, `timestamp` e `correlationId`.]

---

## 4. Estratégia da Solução (Solution Strategy)
<!-- Resuma as decisões fundamentais e padrões estruturais que orientam toda a solução. -->

- **Estilo Arquitetural:** [Ex.: Monolito modular / Arquitetura orientada a eventos / Serviços desacoplados por domínio]
- **Estratégia de Dados e Persistência:** [Ex.: Banco relacional principal para consistência transacional + cache para leitura rápida]
- **Estratégia de Resiliência e Integração:** [Ex.: Timeouts explícitos, circuit breakers, idempotência por chave única e filas de dead-letter]
- **Estratégia de Observabilidade:** [Ex.: OpenTelemetry para traces distribuídos, logs JSON estruturados e métricas RED/USE]

---

## 5. Visão de Blocos (Building Block View)
<!-- Decomposição estática do sistema em contêineres, módulos e componentes principais. -->

### 5.1. Nível 1 — Visão Geral de Contêineres
```plantuml
@startuml Arc42_Building_Blocks_Containers
!include [https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml](https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml)

LAYOUT_WITH_LEGEND()

title Visão de Blocos (Nível 1 - Contêineres) - [Nome do Sistema]

Person(cliente, "[Usuário]", "[Descrição]")

System_Boundary(boundary_sistema, "[Nome do Sistema]") {
    Container(frontend, "[Frontend / App]", "[React / Mobile]", "[Interface de interação do usuário]")
    Container(api_gw, "[API Gateway / BFF]", "[Tecnologia]", "[Roteamento, autenticação e agregação]")
    Container(core_service, "[Serviço Principal / Módulo]", "[Linguagem / Framework]", "[Regras de negócio e orquestração]")
    Container(worker, "[Processador Assíncrono]", "[Worker / Consumer]", "[Processa tarefas em background e eventos]")
    ContainerDb(db_principal, "[Banco de Dados]", "[PostgreSQL / etc.]", "[Persistência transacional do domínio]")
    ContainerQueue(fila_eventos, "[Broker de Mensagens]", "[Kafka / RabbitMQ / etc.]", "[Comunicação assíncrona entre componentes]")
}

System_Ext(externo, "[Sistema Externo]", "[Descrição]")

Rel(cliente, frontend, "Acessa", "HTTPS")
Rel(frontend, api_gw, "Chama APIs", "JSON / HTTPS")
Rel(api_gw, core_service, "Encaminha requisições", "REST / gRPC")
Rel(core_service, db_principal, "Lê e escreve dados", "JDBC / Driver")
Rel(core_service, fila_eventos, "Publica eventos", "Async")
Rel(fila_eventos, worker, "Entrega eventos", "Async")
Rel(worker, externo, "Integra com", "HTTPS")

@enduml
```

### 5.2. Catálogo de Blocos / Contêineres
| Bloco / Contêiner | Responsabilidade | Interfaces / Dependências |
| :--- | :--- | :--- |
| **[Nome do Contêiner 1]** | [O que este bloco faz e o que NÃO faz] | [APIs expostas, bancos, filas] |
| **[Nome do Contêiner 2]** | [Responsabilidade principal] | [Dependências] |

### 5.3. Nível 2 — Detalhamento de um Bloco Crítico
<!-- Detalhe os componentes internos de um contêiner complexo quando necessário. -->
- **[Componente A]:** [Responsabilidade interna]
- **[Componente B]:** [Responsabilidade interna]

---

## 6. Visão em Tempo de Execução (Runtime View)
<!-- Mostre como os blocos colaboram nos cenários mais importantes, críticos ou complexos. -->

### 6.1. Cenário 1: [Nome do Fluxo Principal — Ex.: Criação e Confirmação de Operação]
```plantuml
@startuml Arc42_Runtime_Fluxo_Principal
autonumber
skinparam style strictuml

actor "[Usuário]" as U
participant "[Frontend / Gateway]" as GW
participant "[Serviço Principal]" as SVC
database "[Banco de Dados]" as DB
queue "[Broker]" as BRK
participant "[Sistema Externo]" as EXT

U -> GW : Inicia ação
activate GW
GW -> SVC : Requisição autenticada
activate SVC
SVC -> DB : Persiste estado inicial
activate DB
DB --> SVC : Confirmação
deactivate DB
SVC -> BRK : Publica evento de domínio
SVC --> GW : Resposta imediata (201/202)
deactivate SVC
GW --> U : Feedback ao usuário
deactivate GW

BRK -> SVC : Consome evento assíncrono
activate SVC
SVC -> EXT : Executa integração externa
EXT --> SVC : Retorno / Webhook
SVC -> DB : Atualiza estado final
deactivate SVC

@enduml
```

### 6.2. Cenário 2: Tratamento de Falhas, Timeouts e Exceções
- **Falha em dependência externa:** [Descrever fallback, circuit breaker, retry com backoff ou compensação]
- **Mensagem duplicada / reprocessamento:** [Descrever estratégia de idempotência]

---

## 7. Visão de Implantação (Deployment View)
<!-- Descreva infraestrutura, ambientes, nós, redes e topologia de execução. -->

```plantuml
@startuml Arc42_Deployment
title Visão de Implantação - [Nome do Sistema]

node "Nuvem / Região Principal ([ex.: sa-east-1])" {
    node "VPC / Rede Privada" {
        node "Subnet Pública (DMZ)" {
            artifact "[Load Balancer / API Gateway]" as LB
        }
        node "Subnet Privada - Aplicação" {
            node "Cluster / Autoscaling ([ex.: Kubernetes])" {
                artifact "[Réplicas do Serviço Principal]" as APP
                artifact "[Réplicas do Worker]" as WRK
            }
        }
        node "Subnet Privada - Dados" {
            database "[Instância Primária + Réplica]" as DB_NODE
            queue "[Cluster de Mensageria]" as MQ_NODE
        }
    }
}

LB --> APP : Roteamento interno
APP --> DB_NODE : Conexão privada criptografada
APP --> MQ_NODE : Publicação
WRK --> MQ_NODE : Consumo
WRK --> DB_NODE : Atualização

@enduml
```

- **Ambientes:** [Desenvolvimento, Homologação/Staging, Produção]
- **Escalabilidade e Redundância:** [Multi-AZ, autoscaling horizontal por CPU/latência/fila]

---

## 8. Conceitos Transversais (Crosscutting Concepts)
<!-- Regras e soluções aplicadas de forma uniforme em múltiplos componentes. -->

- **Segurança, Autenticação e Autorização:** [Ex.: JWT curto, RBAC/ABAC, validação de entrada, gestão de segredos]
- **Tratamento de Erros e Padronização de APIs:** [Ex.: Problem Details RFC 7807 / RFC 9457, códigos HTTP consistentes]
- **Logs, Métricas e Rastreamento (Observabilidade):** [Ex.: `correlationId` em headers e eventos, métricas de erro/latência]
- **Auditoria e Conformidade (LGPD):** [Ex.: trilha de auditoria para operações sensíveis, retenção e anonimização]
- **Testes e Qualidade:** [Ex.: testes unitários, integração, contratos de API e testes de carga]

---

## 9. Decisões Arquiteturais (Architecture Decisions)
<!-- Resuma as decisões relevantes (ADRs / MADR) e aponte para os registros completos. -->

| ID ADR | Decisão | Status | Resumo do Trade-off |
| :--- | :--- | :--- | :--- |
| **ADR-0001** | [Ex.: Escolha do banco / mensageria / padrão de comunicação] | Aceito | [Ganho obtido vs. complexidade/custo assumido] |
| **ADR-0002** | [Segunda decisão arquitetural relevante] | Proposto | [Ganho obtido vs. complexidade/custo assumido] |

---

## 10. Requisitos de Qualidade (Quality Requirements)
<!-- Detalhe cenários concretos de qualidade que não cabem apenas em frases genéricas. -->

### 10.1. Árvore de Qualidade (Quality Tree)
- **Desempenho:** [Latência alvo, throughput, tempo de resposta de consultas críticas]
- **Disponibilidade e Recuperabilidade:** [RTO, RPO, tolerância a falhas de zona/serviço]
- **Manutenibilidade e Evolução:** [Facilidade para alterar regras, adicionar integrações e testar]

### 10.2. Cenários de Qualidade Verificáveis
| ID Cenário | Atributo | Estímulo / Condição | Resposta Esperada e Métrica |
| :--- | :--- | :--- | :--- |
| **CQ-01** | Desempenho | [Pico de X req/s na operação Y] | [Latência p95 <= Z ms e taxa de erro < 0,1%] |
| **CQ-02** | Resiliência | [Indisponibilidade temporária do serviço externo Z] | [Degradação graciosa / fila de retry sem perda de dados] |

---

## 11. Riscos e Dívida Técnica (Risks and Technical Debt)
<!-- Mapeie riscos arquiteturais abertos e dívidas técnicas conhecidas com planos de ação. -->

| ID | Tipo | Descrição do Risco ou Dívida | Severidade | Mitigação / Plano de Ação |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | Risco | [Ex.: Gargalo de conexão no banco em picos de tráfego] | Alta | [Configurar connection pool, réplica de leitura e teste de carga] |
| **TD-01** | Dívida Técnica | [Ex.: Módulo legado temporariamente acoplado via batch] | Média | [Isolar por fachada/anti-corruption layer e agendar migração na Fase 2] |

---

## 12. Glossário (Glossary)
<!-- Padronize os termos de domínio e técnicos para manter a linguagem ubíqua entre negócio e engenharia. -->

| Termo | Definição no Contexto do Sistema |
| :--- | :--- |
| **[Termo de Negócio 1]** | [Significado exato usado por produto, suporte e código] |
| **[Termo Técnico / Sigla]** | [Significado exato no contexto desta arquitetura] |