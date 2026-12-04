# Tracker — Matriz de Rastreabilidade

## 1. Objetivo

Relacionar requisitos, regras de negócio, decisões arquiteturais e integrações técnicas da funcionalidade de webhooks às suas respectivas fontes.

Fontes utilizadas:

- `TRANSCRICAO`: reunião técnica registrada em `TRANSCRICAO.md`.
- `CODIGO`: arquivos existentes no repositório do OMS.

## 2. Matriz de rastreabilidade

| ID | Documento | Tipo | Conteúdo rastreado | Fonte | Localização |
|---|---|---|---|---|---|
| TR-001 | PRD | Objetivo | Reduzir a dependência de polling dos clientes B2B. | TRANSCRICAO | `[09:00] Marcos` |
| TR-002 | PRD / FDD | Requisito | Disponibilizar webhooks outbound para mudanças de status dos pedidos. | TRANSCRICAO | `[09:02] Marcos` |
| TR-003 | PRD / FDD | Objetivo | Considerar tempo real uma entrega inferior a 10 segundos. | TRANSCRICAO | `[09:02] Marcos` |
| TR-004 | PRD / RFC / ADR-001 | Decisão | Utilizar Transactional Outbox no MySQL existente. | TRANSCRICAO | `[09:06] Diego` |
| TR-005 | PRD / FDD / ADR-001 | Regra | Registrar o evento na mesma transação da alteração do pedido. | TRANSCRICAO | `[09:06] Diego` |
| TR-006 | PRD / RFC / ADR-002 | Decisão | Executar o worker em processo separado da API. | TRANSCRICAO | `[09:11] Diego` |
| TR-007 | PRD / FDD / ADR-002 | Decisão | Consultar eventos pendentes por polling a cada dois segundos. | TRANSCRICAO | `[09:09] Diego` |
| TR-008 | PRD / FDD / ADR-002 | Restrição | Iniciar a solução com um único worker. | TRANSCRICAO | `[09:12] Diego` |
| TR-009 | PRD / FDD / ADR-003 | Decisão | Executar cinco tentativas com intervalos de 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas. | TRANSCRICAO | `[09:17] Larissa` |
| TR-010 | PRD / FDD / ADR-003 | Decisão | Encaminhar eventos sem sucesso para uma tabela DLQ separada. | TRANSCRICAO | `[09:18] Diego` |
| TR-011 | PRD / FDD / ADR-003 | Requisito | Permitir reprocessamento manual de eventos da DLQ por endpoint administrativo. | TRANSCRICAO | `[09:18] Diego` |
| TR-012 | PRD / FDD / ADR-004 | Requisito | Assinar os payloads utilizando HMAC-SHA256. | TRANSCRICAO | `[09:20] Sofia` |
| TR-013 | PRD / FDD / ADR-004 | Requisito | Exigir HTTPS nos endpoints cadastrados. | TRANSCRICAO | `[09:23] Sofia` |
| TR-014 | PRD / FDD / ADR-004 | Regra | Manter a secret anterior e a nova válidas simultaneamente por 24 horas durante a rotação. | TRANSCRICAO | `[09:21] Sofia` |
| TR-015 | PRD / FDD | Restrição | Rejeitar payloads superiores a 64 KB, sem truncamento. | TRANSCRICAO | `[09:24] Larissa` |
| TR-016 | PRD / FDD / ADR-005 | Decisão | Adotar entrega at-least-once, sem garantia exactly-once. | TRANSCRICAO | `[09:24] Diego` |
| TR-017 | PRD / FDD / ADR-005 | Requisito | Utilizar UUID no cabeçalho X-Event-Id para permitir deduplicação pelo consumidor. | TRANSCRICAO | `[09:25] Diego` |
| TR-018 | PRD / FDD | Requisito | Disponibilizar histórico das últimas 100 entregas, incluindo sucesso, falha, payload, resposta e tempo de resposta. | TRANSCRICAO | `[09:34] Marcos` |
| TR-019 | PRD / FDD | Requisito | Restringir replay da DLQ ao papel ADMIN e registrar quem solicitou a operação. | TRANSCRICAO | `[09:36] Sofia` |
| TR-020 | PRD / RFC | Alternativa descartada | Não adotar Redis Streams/Redis Cluster na primeira versão, evitando infraestrutura adicional. | TRANSCRICAO | `[09:07] Diego` |
| TR-021 | PRD / RFC | Alternativa descartada | Não utilizar triggers MySQL como mecanismo de notificação do worker. | TRANSCRICAO | `[09:09] Diego` |
| TR-022 | PRD / FDD | Requisito | Utilizar timeout de 10 segundos nas chamadas HTTP do worker. | TRANSCRICAO | `[09:42] Diego` |
| TR-023 | PRD / FDD / ADR-001 | Decisão | Persistir o snapshot do payload no momento da inserção na Outbox. | TRANSCRICAO | `[09:52] Larissa` |
| TR-024 | FDD / ADR-006 | Integração | Integrar a publicação do evento ao fluxo de alteração de status do pedido. | CODIGO | `src/modules/orders/order.service.ts` |
| TR-025 | FDD / ADR-006 | Integração | Reutilizar a transação Prisma existente para persistência atômica. | CODIGO | `src/modules/orders/order.service.ts` |
| TR-026 | FDD / ADR-006 | Integração | Reutilizar os mecanismos existentes de autenticação e autorização. | CODIGO | `src/middlewares/auth.middleware.ts` |
| TR-027 | FDD / ADR-006 | Integração | Reutilizar a validação de requisições com Zod. | CODIGO | `src/middlewares/validate.middleware.ts` |
| TR-028 | FDD / ADR-006 | Integração | Reutilizar o padrão de erros da aplicação. | CODIGO | `src/shared/errors/app-error.ts` |
| TR-029 | FDD / ADR-006 | Integração | Reutilizar o logger estruturado Pino. | CODIGO | `src/shared/logger/index.ts` |
| TR-030 | FDD | Integração | Seguir a composição existente da aplicação Express. | CODIGO | `src/app.ts` |
| TR-031 | FDD | Integração | Seguir o padrão de registro das rotas dos módulos. | CODIGO | `src/routes/index.ts` |
| TR-032 | FDD | Integração | Reutilizar a configuração de conexão com o banco de dados. | CODIGO | `src/config/database.ts` |
| TR-033 | FDD | Integração | Seguir a estrutura de configuração e validação de variáveis de ambiente. | CODIGO | `src/config/env.ts` |
| TR-034 | FDD | Integração | Seguir as convenções de persistência e modelagem do Prisma. | CODIGO | `prisma/schema.prisma` |
| TR-035 | FDD | Testes | Considerar os testes existentes do módulo de pedidos na estratégia de validação. | CODIGO | `tests/orders.test.ts` |
| TR-036 | FDD | Testes | Reutilizar factories de teste existentes quando aplicável. | CODIGO | `tests/helpers/factories.ts` |

## 3. Resumo de cobertura

| Indicador | Resultado |
|---|---:|
| Total de itens rastreados | 36 |
| Itens originados da transcrição | 23 |
| Itens originados do código | 13 |
| Itens da transcrição com timestamp e participante | 23 (100%) |
| Itens com caminho de código explícito | 13 |

A matriz contém referências temporais para todos os itens originados da transcrição e caminhos explícitos para os arquivos de código utilizados como referência.

A cobertura global dos requisitos deverá ser confirmada no cruzamento final entre o PRD, FDD, RFC, ADRs e a transcrição.

## 4. Critérios de rastreabilidade

- Cada item possui identificador único.
- Cada requisito ou decisão aponta para uma fonte identificável.
- Referências à transcrição utilizam o formato `[hh:mm] Nome`.
- Referências ao código utilizam caminhos de arquivos existentes no repositório.
- Alternativas descartadas são identificadas como tais.
- Propostas técnicas e pontos pendentes não devem ser apresentados como decisões confirmadas da reunião.