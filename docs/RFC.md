# RFC — Notificações de pedidos por Webhooks

| Campo | Informação |
|---|---|
| Autor | Diego (Engenheiro Sênior — Plataforma) |
| Status | Proposto |
| Data | 04/12/2026 |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno — Pedidos), Sofia (Segurança) |
| ADRs relacionados | ADR-001 a ADR-006 |

## 1. TL;DR

Este RFC propõe uma funcionalidade de webhooks outbound para notificar sistemas B2B sobre mudanças de status dos pedidos.

A solução utiliza o padrão Transactional Outbox no MySQL, com publicação de eventos na mesma transação da alteração do pedido. Um worker independente consulta os eventos pendentes a cada dois segundos e realiza os envios HTTP.

A entrega será at-least-once, com retentativas em intervalos progressivos, Dead Letter Queue (DLQ) e assinatura HMAC-SHA256 por endpoint.

A proposta reutiliza os padrões existentes de autenticação, validação, tratamento de erros e logging.

## 2. Contexto e motivação

Atualmente, os clientes B2B precisam consultar periodicamente a API de pedidos para identificar alterações de status.

Esse modelo de polling aumenta o volume de requisições e torna a integração menos eficiente.

Na reunião técnica, foram identificados três clientes interessados na funcionalidade: Atlas Comercial, MaxDistribuição e Nova Cargo.

A meta de negócio é entregar as notificações em menos de dez segundos. O polling de dois segundos contribui para esse objetivo, mas não representa garantia absoluta de entrega nesse prazo, pois também existem tempos de processamento, fila e resposta dos endpoints externos. A urgência é relevante para a retenção dos clientes, especialmente diante do risco de migração da Atlas Comercial para um concorrente.

O escopo contempla exclusivamente webhooks outbound. O sistema não receberá webhooks de sistemas externos.

## 3. Proposta técnica

### 3.1. Visão geral

A arquitetura proposta possui os seguintes componentes:

1. **API de pedidos:** mantém o fluxo existente de alteração de status.
2. **Módulo de webhooks:** gerencia endpoints cadastrados e regras de publicação.
3. **Tabela webhook_outbox:** armazena eventos na mesma transação da alteração do pedido.
4. **Worker:** consulta eventos pendentes e realiza as chamadas HTTP.
5. **Tabela webhook_dead_letter:** armazena eventos que esgotaram as tentativas.
6. **API administrativa:** permite reprocessar eventos da DLQ.

### 3.2. Fluxo de publicação

Quando um pedido muda de status, o método `OrderService.changeStatus()` deverá:

1. Executar as validações e regras de negócio existentes.
2. Atualizar o pedido e o estoque, quando aplicável.
3. Registrar o histórico da mudança.
4. Identificar os endpoints associados ao customer que estejam inscritos no novo status do pedido.
5. Criar os registros de entrega correspondentes aos endpoints elegíveis na Outbox.
6. Persistir o snapshot do payload e o UUID do evento.
7. Confirmar a transação.

A inserção na Outbox deverá participar da mesma transação Prisma. Se essa inserção falhar, toda a operação deverá sofrer rollback.

O evento representa a alteração de negócio do pedido. Cada endpoint inscrito e elegível receberá uma entrega associada a esse evento. As retentativas de uma mesma entrega deverão preservar o UUID do evento, permitindo deduplicação pelo consumidor.

A modelagem física entre evento e entrega deverá manter a rastreabilidade entre a alteração original, o endpoint destinatário e as tentativas realizadas.

### 3.3. Processamento e entrega

Um processo separado, com entrypoint proposto em `src/worker.ts`, será responsável pelo envio.

O worker utilizará uma instância própria de `PrismaClient`, conectada ao mesmo MySQL utilizado pela API.

O polling ocorrerá a cada dois segundos, em pequenos lotes, priorizando eventos por `created_at`.

A implementação inicial utilizará uma única instância do worker. O processamento sequencial por `created_at` permitirá manter a ordenação de processamento na execução inicial, sem estabelecer garantia global de ordenação entre pedidos distintos.

Caso seja necessário escalar horizontalmente, deverão ser avaliadas estratégias de particionamento por `order_id` ou locks pessimistas para evitar concorrência inadequada e problemas de ordenação.

O envio HTTP terá timeout de dez segundos. Falhas serão submetidas à política de retentativas definida no ADR-003.

### 3.4. Política operacional de retentativas

A política adotada nesta proposta considera o envio inicial seguido de até cinco retentativas, com os seguintes intervalos após cada falha:

| Retentativa | Intervalo após a falha |
|---|---|
| 1ª | 1 minuto |
| 2ª | 5 minutos |
| 3ª | 30 minutos |
| 4ª | 2 horas |
| 5ª | 12 horas |

Essa interpretação considera os cinco intervalos definidos na reunião e é compatível com a estimativa de aproximadamente 15 horas entre a primeira falha e a última tentativa. A soma dos intervalos é de 14 horas e 36 minutos.

Após a falha da última retentativa, o evento será encaminhado à DLQ.

### 3.5. Segurança

Cada endpoint terá uma secret individual, gerada no cadastro.

A assinatura será calculada com HMAC-SHA256 sobre o corpo enviado e transmitida pelo header `X-Signature`.

A comunicação exigirá HTTPS. A rotação de secret manterá a credencial anterior e a nova válidas simultaneamente por 24 horas.

O payload terá limite de 64 KB.

As requisições deverão incluir os cabeçalhos `X-Event-Id`, `X-Webhook-Id`, `X-Signature`, `X-Timestamp` e `Content-Type: application/json`. O timestamp deverá representar o momento do envio da tentativa.

O mecanismo de armazenamento das secrets deverá permitir que o worker recupere a credencial para calcular a assinatura, sem expô-la em consultas ou logs. Os detalhes de proteção deverão ser validados na revisão de segurança.

### 3.6. Entrega e deduplicação

A garantia será at-least-once. Um evento poderá ser entregue mais de uma vez.

Cada evento terá um UUID estável, informado no payload e no header `X-Event-Id`, permitindo que o consumidor implemente deduplicação.

O identificador do evento deverá representar a mudança de status original do pedido e permanecer estável nas entregas destinadas aos endpoints inscritos e em suas respectivas retentativas. Cada entrega deverá manter sua associação com o endpoint destinatário para permitir rastreabilidade individual.

As retentativas da mesma entrega deverão manter o identificador do evento. A política de identificador para o replay administrativo deverá ser formalizada antes da implementação.

Não haverá garantia exactly-once.

## 4. Alternativas arquiteturais avaliadas

### 4.1. Envio HTTP síncrono

A chamada HTTP diretamente no fluxo transacional foi descartada.

**Trade-off:** a implementação seria mais simples, mas a indisponibilidade ou lentidão do cliente poderia bloquear a operação do pedido e provocar rollback.

### 4.2. Redis Streams

Foi considerada a utilização de Redis Streams, mas a decisão foi reutilizar o MySQL existente.

**Trade-off:** Redis poderia oferecer uma infraestrutura dedicada ao processamento de eventos, porém exigiria infraestrutura adicional e maior complexidade operacional para a equipe.

### 4.3. Trigger no MySQL

A utilização de triggers foi descartada.

**Trade-off:** triggers permitem executar lógica no banco, mas não oferecem o mecanismo de notificação externa necessário para despertar diretamente o worker.

## 5. Questões abertas e decisões adiadas

### 5.1. Rate limiting por cliente

A aplicação não terá, nesta fase, uma política específica de limitação de envios por cliente.

A necessidade deverá ser observada após a disponibilização da funcionalidade, para avaliar se o volume de notificações exige controles adicionais.

### 5.2. Execução com múltiplos workers

A primeira versão utilizará apenas um worker.

Caso seja necessário escalar horizontalmente, deverão ser avaliadas estratégias de particionamento por `order_id` ou locks pessimistas para evitar concorrência inadequada e problemas de ordenação.

### 5.3. Autorização e vínculo com customer

O CRUD de webhooks estará disponível para qualquer usuário autenticado nesta fase. O `customer_id` será informado explicitamente na requisição, não sendo obtido do JWT.

A reunião não definiu uma regra de vínculo entre o usuário autenticado e o customer informado. Essa regra deverá ser esclarecida antes da implementação para evitar acesso indevido a configurações de outros clientes.

### 5.4. Payload acima do limite

O payload terá limite de 64 KB e deverá ser rejeitado sem truncamento.

A reunião não definiu se um payload acima desse limite deverá provocar rollback da alteração do pedido ou ser tratado por outro fluxo. Essa decisão deverá ser tomada antes da implementação.

### 5.5. Ciclo de vida de entregas e endpoints

Ainda deverá ser definido se entregas pendentes utilizarão o destino e as configurações do endpoint vigentes no momento da criação do evento ou se considerarão alterações posteriores do endpoint.

Também deverá ser formalizada a política de identificador e rastreabilidade para o replay administrativo.

## 6. Impactos e riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Indisponibilidade do endpoint externo | Alto | Intervalos progressivos de retentativa e DLQ |
| Duplicidade de notificações | Médio | UUID estável e deduplicação pelo consumidor |
| Vazamento ou comprometimento de secret | Alto | Secret individual, proteção em armazenamento, controle de acesso, rotação e revisão de segurança |
| Falha ao persistir evento | Alto | Inserção na mesma transação do pedido |
| Aumento de volume na Outbox | Médio | Monitorar o volume e considerar o arquivamento dos eventos entregues após 30 dias, cuja implementação está fora do escopo inicial |
| Crescimento da DLQ sem política de retenção definida | Médio | Monitorar volume e definir política de retenção antes da operação em produção |
| Concorrência com múltiplos workers | Alto | Manter worker único nesta versão |
| Acesso indevido a configurações de customers | Alto | Definir regra de autorização e vínculo antes da implementação |
| Requisição para destino de rede não permitido | Alto | Avaliar validação de destinos e proteção contra SSRF na implementação |

A avaliação de proteção contra SSRF é uma recomendação técnica adicional, não uma decisão registrada na reunião.

## 7. Impactos na arquitetura existente

A proposta adiciona um módulo de webhooks e um processo worker, sem alterar a responsabilidade central dos módulos existentes.

A integração com pedidos ocorrerá em `OrderService.changeStatus()`, mantendo a persistência do evento na transação existente.

A autenticação, validação, tratamento de erros e logging deverão reutilizar os componentes compartilhados.

As alterações de schema, criação das tabelas e implementação do worker são propostas futuras. Este RFC documenta a arquitetura, não representa funcionalidades já implementadas.

## 8. Dependências

- MySQL existente e conexão configurada por `DATABASE_URL`.
- Prisma para persistência transacional.
- Processo independente para execução do worker.
- Endpoints externos acessíveis por HTTPS.
- Geração e armazenamento seguro de secrets.
- Revisão de segurança antes do deploy, com pelo menos dois dias úteis reservados para Sofia.

## 9. Plano de entrega

A estimativa discutida na reunião é de três sprints, incluindo revisão de segurança.

A revisão deverá ocorrer antes do deploy, com atenção especial à implementação HMAC e à geração e rotação de secrets.

## 10. ADRs relacionados

- [ADR-001 — Persistência de eventos com Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker separado e polling](adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003 — Retry e Dead Letter Queue](adrs/ADR-003-retry-e-dead-letter-queue.md)
- [ADR-004 — Assinatura HMAC e rotação de secrets](adrs/ADR-004-assinatura-hmac-e-rotacao-de-secrets.md)
- [ADR-005 — Entrega at-least-once e deduplicação](adrs/ADR-005-entrega-at-least-once-e-deduplicacao.md)
- [ADR-006 — Reutilização dos padrões arquiteturais existentes](adrs/ADR-006-reuso-dos-padroes-arquiteturais.md)