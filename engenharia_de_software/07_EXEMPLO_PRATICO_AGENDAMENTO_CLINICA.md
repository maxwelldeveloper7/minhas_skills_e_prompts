# CASO DE ESTUDO DE REFERÊNCIA 2: AGENDAMENTO DE CONSULTAS E PRONTUÁRIO CLÍNICO

Este segundo exemplo de referência demonstra **PRD**, **SRS (ISO/IEC/IEEE 29148)**, **C4 Model**, **UML (PlantUML)** e **ADR (MADR)** em um domínio com alta exigência de consistência concorrencial (evitar *double-booking* de agendas) e privacidade de dados (LGPD).

---

# PARTE 1: PRD (Product Requirements Document)

## PRD: Agendamento Online e Registro de Atendimento Clínico
- **Autor:** Time de Produto & Engenharia de Saúde Digital
- **Status:** Aprovado
- **Data:** 2026-11-25
- **Versão:** 1.0

## 1. Contexto e Problema
- **Cenário Atual:** Pacientes agendam consultas por telefone ou WhatsApp e a recepção preenche planilhas/agenda manual; o médico registra notas em papel ou documento solto.
- **Problema Principal:** 22% das solicitações de agendamento resultam em conflito de horário ou retrabalho da recepção, e pacientes faltam sem aviso prévio (taxa de *no-show* de 19%).
- **Evidências / Dados:** Levantamento em 6 clínicas parceiras indicou que autoatendimento com confirmação automática e lembrete 24h antes pode reduzir conflitos de agenda e *no-show*.

## 2. Objetivos e Métricas de Sucesso (KPIs)
| ID | Objetivo de Negócio | Métrica (KPI) | Baseline Atual | Meta (90 dias) |
| :--- | :--- | :--- | :--- | :--- |
| **OBJ-01** | Eliminar conflitos de agenda | Agendamentos duplicados / conflito de slot | 22,0% de retrabalho | 0% (bloqueio por concorrência) |
| **OBJ-02** | Reduzir faltas de pacientes | Taxa de *no-show* | 19,0% | <= 10,0% |
| **OBJ-03** | Digitalizar o atendimento | Consultas com registro clínico estruturado | 35,0% | >= 95,0% |

## 3. Personas e Atores
- **Paciente:** Busca disponibilidade por especialidade/médico, agenda, reagenda ou cancela consulta.
- **Profissional de Saúde (Médico):** Visualiza agenda do dia, inicia atendimento e salva evolução clínica no prontuário.
- **Recepcionista / Administrador da Clínica:** Gerencia grades de horários, confirma chegada e lida com exceções.

## 4. Escopo e Não-Escopo
### 4.1. Dentro do Escopo (In-Scope)
- Consulta de slots livres e reserva atômica de horário sem duplo agendamento.
- Reagendamento e cancelamento com regra de antecedência mínima (ex.: 12 horas).
- Disparo assíncrono de lembrete/confirmação de consulta.
- Registro de evolução clínica pelo médico vinculado à consulta realizada.

### 4.2. Fora do Escopo (Out-of-Scope / Non-Goals)
- Teleconsulta por vídeo integrada nesta fase.
- Faturamento automático de convênios / guias TISS (Fase 2).
- Prescrição digital com assinatura ICP-Brasil (Fase 2).

## 5. Jornada do Usuário (Alto Nível)
1. O paciente escolhe especialidade, profissional e horário disponível.
2. O sistema reserva o slot de forma atômica e envia confirmação.
3. O sistema dispara lembrete antes do horário marcado.
4. No dia da consulta, o médico abre o atendimento e registra a evolução clínica.

## 6. Riscos, Premissas e Perguntas em Aberto
- **Premissas:** Cada profissional possui grade horária definida com duração padrão de slot (ex.: 30 minutos).
- **Riscos:** Dois pacientes tentarem confirmar o exato mesmo horário simultaneamente.
- **Perguntas em Aberto:** Política de bloqueio após múltiplos *no-shows* consecutivos será definida na Fase 2.

---

# PARTE 2: SRS (Software Requirements Specification — ISO/IEC/IEEE 29148)

## SRS: Serviço de Agenda e Prontuário Clínico (v1.0)
- **Norma de Referência:** ISO/IEC/IEEE 29148
- **Rastreabilidade PRD:** `PRD-CLINICA-2026-01`

## 1. Introdução
### 1.1. Propósito
Especificar os requisitos do sistema de agendamento de consultas e registro de prontuário clínico.

### 1.2. Escopo do Sistema
Abrange gestão de disponibilidade de horários, reserva sem conflito, ciclo de vida da consulta (`AGENDADA`, `CONFIRMADA`, `EM_ATENDIMENTO`, `CONCLUIDA`, `CANCELADA`, `NO_SHOW`) e registro de evolução clínica protegido por controle de acesso.

### 1.3. Definições e Acrônimos
| Termo | Definição |
| :--- | :--- |
| **Slot** | Janela de tempo reservável na agenda de um profissional em data/hora específica. |
| **RBAC** | *Role-Based Access Control* — controle de acesso baseado em papéis (`PACIENTE`, `MEDICO`, `RECEPCAO`). |
| **Dado Sensível (LGPD)** | Dado referente à saúde do titular, exigindo criptografia, controle estrito de acesso e trilha de auditoria. |

## 2. Visão Geral e Interfaces Externas
### 2.1. Interfaces Externas
- **Portal Web / Mobile:** Consome API REST (`HTTPS / JSON`) autenticada via JWT.
- **Provedor de Mensagens (SMS / WhatsApp / E-mail):** Integração assíncrona via fila/worker para envio de lembretes e confirmações.
- **Barramento de Eventos:** Publica eventos de ciclo de vida da consulta para auditoria e notificações.

### 2.2. Restrições
- Conformidade com a **LGPD** (dados clínicos são sensíveis; somente o médico responsável ou acesso autorizado por lei/fluxo clínico pode ler/escrever evolução clínica).
- Toda leitura ou escrita de prontuário clínico DEVE gerar registro de auditoria imutável (`quem`, `quando`, `qual prontuário`, `ação`).

## 3. Requisitos Funcionais (RF)

### RF-001: Reservar Horário Sem Conflito de Concorrência
- **Descrição:** O sistema DEVE permitir a reserva de um horário disponível para um profissional e data/hora específicos, garantindo que duas requisições simultâneas para o mesmo slot não resultem em dois agendamentos ativos.
- **Prioridade:** Alta (Must Have)
- **Origem (PRD):** `OBJ-01`
- **Regras de Negócio:**
  - `RN-01`: Um horário já ocupado por consulta ativa (`AGENDADA`, `CONFIRMADA` ou `EM_ATENDIMENTO`) não pode ser reservado novamente.
  - `RN-02`: O horário reservado deve ser futuro em relação ao instante atual do servidor.
- **Critérios de Aceite (BDD):**
  - **Dado** que o slot `2026-12-01T09:00:00` do médico `MED-10` está livre,
  - **Quando** dois pacientes enviam reservas simultâneas para o mesmo slot,
  - **Então** exatamente uma requisição deve ser aceita (`201 Created`) e a outra deve ser rejeitada com conflito (`409 Conflict`).

### RF-002: Cancelar ou Reagendar Consulta
- **Descrição:** O sistema DEVE permitir o cancelamento ou reagendamento de uma consulta em status `AGENDADA` ou `CONFIRMADA`, liberando o slot anterior e registrando o motivo.
- **Prioridade:** Alta (Must Have)
- **Origem (PRD):** `OBJ-02`
- **Critérios de Aceite (BDD):**
  - **Dado** que existe uma consulta `CONS-500` em status `AGENDADA` para o slot `T`,
  - **Quando** o paciente cancela a consulta dentro da janela permitida,
  - **Então** a consulta passa para `CANCELADA` e o slot `T` volta a ficar disponível para novos agendamentos.

### RF-003: Registrar Evolução Clínica no Prontuário
- **Descrição:** O sistema DEVE permitir que o médico autenticado vinculado a uma consulta em `EM_ATENDIMENTO` ou `CONCLUIDA` registre a evolução clínica e salve o atendimento com carimbo de data/hora e autoria.
- **Prioridade:** Alta (Must Have)
- **Origem (PRD):** `OBJ-03`
- **Regras de Negócio:**
  - `RN-03`: Usuários com papel `PACIENTE` ou `RECEPCAO` NÃO podem ler nem escrever o conteúdo clínico da evolução.
- **Critérios de Aceite (BDD):**
  - **Dado** que o médico `MED-10` está autenticado e a consulta `CONS-500` pertence a ele,
  - **Quando** ele submete o texto de evolução clínica válido,
  - **Então** o registro é salvo criptografado e um evento de auditoria é gravado.

## 4. Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição e Métrica Alvo (Verificável) | Método de Verificação |
| :--- | :--- | :--- | :--- |
| **RNF-001** | Consistência | O banco de dados DEVE impedir sobreposição de consultas ativas para o mesmo profissional/horário em 100% dos testes concorrentes. | Teste de concorrência / Constraint DB |
| **RNF-002** | Desempenho | Endpoints de consulta de agenda e reserva DEVEM responder com latência **p95 <= 250 ms** sob carga de 150 req/s. | Teste de carga (k6) |
| **RNF-003** | Segurança / LGPD | Dados clínicos DEVEM ser criptografados em repouso (AES-256) e em trânsito (TLS 1.3), com bloqueio `403 Forbidden` em acessos não autorizados. | Teste de autorização RBAC / Auditoria |
| **RNF-004** | Disponibilidade | O serviço de agenda e prontuário DEVE manter disponibilidade mínima de **99,9%** ao mês. | Monitoramento APM |

## 5. Matriz de Rastreabilidade
| Objetivo PRD | Requisitos (SRS) | Contêineres / Componentes (C4) | Decisão Arquitetural |
| :--- | :--- | :--- | :--- |
| `OBJ-01` | `RF-001`, `RNF-001`, `RNF-002` | `Scheduling Service`, `PostgreSQL` | `ADR-0002` |
| `OBJ-02` | `RF-002` | `Scheduling Service`, `Reminder Worker` | — |
| `OBJ-03` | `RF-003`, `RNF-003` | `Clinical Record Service`, `Audit Log` | — |

---

# PARTE 3: DIAGRAMAS DE ARQUITETURA E COMPORTAMENTO (PLANTUML)

## 3.1. C4 Model — Nível 2: Diagrama de Contêineres
```plantuml
@startuml C4_Container_Clinica
!include [https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml](https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml)

LAYOUT_WITH_LEGEND()

title Diagrama de Contêineres - Agendamento e Prontuário Clínico

Person(paciente, "Paciente", "Agenda, reagenda ou cancela consultas.")
Person(medico, "Médico", "Atende pacientes e registra evolução clínica.")
Person(recepcao, "Recepção", "Gerencia agendas e confirma presença.")

System_Boundary(sistema_clinica, "Plataforma Clínica") {
    Container(web_app, "Aplicação Web Clínica", "React / TypeScript", "Interface para pacientes, recepção e médicos.")
    Container(api_gw, "API Gateway", "Kong / NGINX", "Autenticação JWT, RBAC inicial, rate limiting e TLS 1.3.")
    Container(sched_svc, "Scheduling Service", "Node.js / TypeScript", "Gerencia grades, reserva atômica de slots, reagendamento e cancelamento.")
    Container(record_svc, "Clinical Record Service", "Java / Spring Boot", "Gerencia prontuário, evolução clínica e trilha de auditoria.")
    Container(notif_worker, "Notification Worker", "Worker Assíncrono", "Dispara confirmações e lembretes de consulta.")
    ContainerDb(db_relacional, "Banco de Dados Clínico", "PostgreSQL 16", "Armazena agendas, consultas, prontuários criptografados e logs de auditoria.")
    ContainerQueue(broker, "Message Broker", "RabbitMQ / Kafka", "Transporta eventos de agendamento, cancelamento e lembrete.")
}

System_Ext(gateway_msg, "Provedor de Mensagens", "Serviço externo de WhatsApp / SMS / E-mail.")

Rel(paciente, web_app, "Usa", "HTTPS")
Rel(medico, web_app, "Usa", "HTTPS")
Rel(recepcao, web_app, "Usa", "HTTPS")
Rel(web_app, api_gw, "Chama APIs REST", "JSON / HTTPS")
Rel(api_gw, sched_svc, "Rotas de agenda/consulta", "REST / HTTPS")
Rel(api_gw, record_svc, "Rotas de prontuário", "REST / HTTPS")

Rel(sched_svc, db_relacional, "Reserva slots e atualiza consultas", "SQL / TLS")
Rel(sched_svc, broker, "Publica ConsultaAgendada / Cancelada", "AMQP / Kafka")
Rel(record_svc, db_relacional, "Salva evolução e auditoria", "SQL / TLS")
Rel(broker, notif_worker, "Consome eventos de consulta", "Async")
Rel(notif_worker, gateway_msg, "Envia lembretes/confirmações", "HTTPS")

@enduml
```

## 3.2. UML — Diagrama de Sequência (Reserva Atômica de Horário)
```plantuml
@startuml Sequencia_Reserva_Slot
autonumber
skinparam style strictuml

actor "Paciente" as P
participant "Web App" as W
participant "Scheduling Service" as S
database "PostgreSQL 16" as DB
queue "Message Broker" as B

P -> W : Escolhe médico e horário e confirma
W -> S : POST /v1/consultas (medicoId, pacienteId, inicioSlot)
activate S

S -> DB : BEGIN TRANSACTION
activate DB
S -> DB : INSERT consulta (status=AGENDADA) [Constraint única ativo por medicoId+inicioSlot]

alt Slot disponível (sem conflito)
    DB --> S : COMMIT OK (consultaId)
    deactivate DB
    S -> B : Publica evento ConsultaAgendada
    S --> W : 201 Created (consultaId, status=AGENDADA)
    W --> P : Exibe confirmação de agendamento
else Conflito de horário (violação de unicidade)
    DB --> S : ROLLBACK (UniqueViolation)
    deactivate DB
    S --> W : 409 Conflict ("Horário indisponível")
    W --> P : Solicita escolha de outro horário
end

deactivate S
@enduml
```

## 3.3. UML — Diagrama de Máquina de Estados (Ciclo de Vida da Consulta)
```plantuml
@startuml Estados_Consulta
skinparam state {
  BackgroundColor #F8F9FA
  BorderColor #2B2D42
}

[*] --> AGENDADA : reservarSlot() [RF-001]

AGENDADA --> CONFIRMADA : confirmarPresenca()
AGENDADA --> CANCELADA : cancelar() [RF-002]
AGENDADA --> NO_SHOW : naoCompareceu()

CONFIRMADA --> EM_ATENDIMENTO : iniciarAtendimento()
CONFIRMADA --> CANCELADA : cancelar() [RF-002]
CONFIRMADA --> NO_SHOW : naoCompareceu()

EM_ATENDIMENTO --> CONCLUIDA : finalizarE RegistrarEvolucao() [RF-003]

CANCELADA --> [*]
NO_SHOW --> [*]
CONCLUIDA --> [*]

@enduml
```

---

# PARTE 4: ADR (Architecture Decision Record — Padrão MADR)

## ADR-0002: Garantir exclusividade de horário via constraint parcial no PostgreSQL em vez de lock distribuído em memória

- **Status:** Aceito
- **Data:** 2026-11-25
- **Decisores:** Arquitetura de Software, Backend Lead, DBA
- **Requisitos Relacionados:** `RF-001`, `RNF-001`, `OBJ-01`

## Contexto e Declaração do Problema
Quando dois pacientes tentam agendar o mesmo horário de um médico simultaneamente, o sistema deve garantir que apenas uma reserva seja confirmada (`0%` de conflito de agenda), mesmo com múltiplas instâncias do `Scheduling Service` em execução concorrente.

## Drivers de Decisão
- **Corretude estrita (`RNF-001`):** Zero possibilidade de *double-booking* em condições de corrida.
- **Simplicidade operacional:** Evitar dependências extras ou *locks* com expiração mal configurada que possam travar horários em falhas de rede.
- **Desempenho (`RNF-002`):** Manter latência `p95 <= 250 ms` na operação de reserva.

## Opções Consideradas
1. **Constraint de Unicidade Parcial no PostgreSQL (sobre consultas ativas) dentro de transação ACID**
2. **Lock distribuído em cache externo (ex.: Redis SETNX com TTL) sem restrição no banco**
3. **Verificação em aplicação (`SELECT` antes de `INSERT`) sem bloqueio/constraint**

## Análise das Opções

### Opção 1: Constraint de Unicidade Parcial no PostgreSQL + Transação ACID
- **Prós:** Garantia atômica no nível do banco de dados (fonte da verdade); funciona com qualquer número de réplicas da aplicação; não deixa *locks* órfãos se um processo cair.
- **Contras:** Exige tratar erro de conflito (`UniqueViolation`) e mapeá-lo para HTTP `409 Conflict` na camada de aplicação.

### Opção 2: Lock Distribuído em Cache Externo sem Constraint no Banco
- **Prós:** Rápido em memória.
- **Contras:** Se o *TTL* expirar durante uma lentidão ou o cache reiniciar, duas reservas podem passar; adiciona complexidade de expiração e renovação de *lock*.

### Opção 3: Verificação em Aplicação (`SELECT` seguido de `INSERT`)
- **Prós:** Simples de escrever inicialmente.
- **Contras:** Sofre com *race condition* clássica: duas transações leem "livre" ao mesmo tempo e ambas inserem, gerando conflito de agenda.

## Decisão Escolhida
**Opção escolhida:** **Constraint de Unicidade Parcial no PostgreSQL + Transação ACID**, por garantir consistência forte diretamente na persistência de forma simples e resiliente a falhas de instâncias da aplicação.

## Consequências
- **Positivas:** Eliminação estrutural de agendamentos duplicados concorrentes e menor complexidade operacional.
- **Negativas / Trade-offs Assumidos:** A aplicação deve tratar exceções de violação de unicidade de forma limpa e retornar `409 Conflict` ao usuário.
- **Ações de Mitigação:** Cobrir cenários de concorrência simultânea com testes automatizados e monitorar taxa de `409 Conflict` para observar disputa por horários populares.