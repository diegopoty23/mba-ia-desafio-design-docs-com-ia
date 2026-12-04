# FDD — Feature Design Document
## Notificações de pedidos por Webhooks

| Campo | Informação |
|---|---|
| Projeto | Order Management System (OMS) |
| Autor | Diego — Engenharia de Software |
| Status | Proposto |
| Data | 04/12/2026 |
| Documento relacionado | PRD — Notificações de pedidos por Webhooks |
| RFC relacionada | RFC — Notificações de pedidos por Webhooks |

---

## 1. Contexto

O OMS atualmente exige que os sistemas dos clientes consultem periodicamente a API para identificar alterações no status dos pedidos. Esse modelo de polling aumenta o volume de requisições, gera processamento desnecessário e pode atrasar a atualização das informações nos sistemas integrados.

A solução proposta disponibiliza notificações HTTP outbound por webhooks, permitindo que os sistemas dos clientes recebam eventos quando ocorrerem mudanças de status dos pedidos.

A funcionalidade será implementada com Transactional Outbox no MySQL e um worker independente responsável pelo envio das notificações.

A solução contempla três clientes B2B: Atlas Comercial, MaxDistribuição e Nova Cargo. A entrega é especialmente relevante para a Atlas Comercial, que considera migrar caso a necessidade não seja atendida até o final do trimestre.

## 2. Objetivos

- Notificar os sistemas dos clientes quando ocorrer alteração no status de um pedido.
- Reduzir a dependência de consultas periódicas à API.
- Buscar tempo de entrega inferior a 10 segundos.
- Garantir que a persistência da alteração do pedido e do evento de notificação seja atômica.
- Permitir recuperação de falhas por meio de retentativas e Dead Letter Queue.
- Proteger as notificações por assinatura HMAC-SHA256.

O tempo inferior a 10 segundos é uma meta de negócio. O polling de 2 segundos não garante isoladamente esse prazo, pois também existem processamento interno, volume de fila e tempo de resposta do sistema destinatário.

## 3. Escopo

### 3.1. Incluído

- Cadastro de endpoints de webhook.
- Consulta dos webhooks associados a um customer.
- Atualização e exclusão de endpoints.
- Geração de secret individual por endpoint.
- Rotação de secrets.
- Notificação de alterações de status de pedidos.
- Persistência de eventos por Transactional Outbox.
- Worker independente para processamento e envio.
- Retentativas com backoff progressivo.
- Dead Letter Queue para eventos que excederem as tentativas.
- Reprocessamento administrativo de eventos.
- Histórico das entregas.
- Assinatura HMAC-SHA256.
- Identificação de eventos por UUID.

### 3.2. Fora do escopo

- Recebimento de webhooks enviados pelos clientes (inbound).
- Dashboard visual para acompanhamento dos webhooks pelo cliente.
- Envio de e-mails para notificação de falhas.
- Múltiplos workers em paralelo na primeira versão.
- Rate limiting específico por cliente nesta primeira entrega.
- Implementação do arquivamento automático de eventos entregues após 30 dias.

## 4. Atores e permissões

| Ator | Permissões |
|---|---|
| Usuário autenticado | Cadastrar, consultar, atualizar e excluir endpoints de webhook |
| Administrador | Executar as operações administrativas de reprocessamento da DLQ |
| Worker | Consultar eventos pendentes, realizar envios, atualizar entregas e encaminhar falhas para a DLQ |
| Sistema destinatário | Receber notificações e validar assinatura e identificador do evento |

O cadastro recebe explicitamente o identificador do customer. A reunião não definiu a regra de vínculo entre o usuário autenticado e o customer informado. Essa regra permanece pendente e não deverá ser presumida na implementação.

As operações administrativas de reprocessamento deverão utilizar o mecanismo de autorização por perfil já existente no projeto.

## 5. Fluxos funcionais

### 5.1. Cadastro de endpoint

1. O usuário autenticado solicita o cadastro de um endpoint.
2. A API valida os dados recebidos utilizando Zod.
3. A URL deve utilizar HTTPS.
4. O sistema gera uma secret individual para o endpoint.
5. O endpoint é persistido associado ao customer informado.
6. A API retorna os dados cadastrados e a secret gerada.

A secret deverá ser apresentada no momento do cadastro, respeitando os requisitos de proteção e armazenamento definidos para a implementação.

### 5.2. Consulta de endpoints

1. O usuário solicita a listagem de endpoints de um customer.
2. A API consulta os registros associados ao customer informado.
3. A resposta apresenta os dados dos endpoints e seus respectivos status.
4. Secrets não deverão ser expostas na listagem.

### 5.3. Atualização de endpoint

1. O usuário informa o identificador do endpoint.
2. A API valida os dados recebidos.
3. O sistema verifica a existência do endpoint.
4. Os campos permitidos são atualizados.
5. A API retorna os dados atualizados, sem expor a secret.

### 5.4. Exclusão de endpoint

1. O usuário solicita a exclusão de um endpoint.
2. A API verifica se o registro existe.
3. O endpoint é removido ou desativado conforme a estratégia de persistência definida na implementação.
4. A API confirma a operação.

O comportamento de eventos já pendentes na Outbox quando um endpoint for removido ainda precisa ser definido.

### 5.5. Rotação de secret

1. O usuário solicita a rotação da secret de um endpoint.
2. O sistema gera uma nova secret.
3. A secret anterior e a nova permanecem válidas simultaneamente durante 24 horas.
4. Após esse período, somente a nova secret será válida.
5. A API retorna a nova secret ao solicitante.

O endpoint específico para essa operação será definido na implementação da API.

### 5.6. Alteração do status de um pedido

1. O cliente realiza uma operação que altera o status do pedido.
2. O `OrderService.changeStatus()` inicia uma transação no banco.
3. O sistema valida a transição de status.
4. O pedido é atualizado.
5. O histórico da alteração é persistido.
6. O evento correspondente é inserido na Outbox dentro da mesma transação.
7. Caso a persistência do evento falhe, toda a transação deverá ser revertida.
8. Após o commit, o worker poderá identificar o evento pendente.

Somente as alterações de status deverão gerar os eventos previstos para a funcionalidade.

A publicação deverá ocorrer por meio de uma função equivalente a:

`publishWebhookEvent(tx, order, fromStatus, toStatus)`

A função deverá receber o cliente transacional do Prisma, garantindo que a gravação do evento participe da mesma transação da alteração do pedido.

### 5.7. Processamento pelo worker

1. O worker executa em processo independente da API.
2. A cada 2 segundos, consulta a Outbox em busca de eventos pendentes.
3. Os eventos são processados em pequenos lotes.
4. O processamento considera a ordem de criação dos eventos.
5. O worker monta a requisição HTTP utilizando o payload armazenado na Outbox.
6. A assinatura HMAC-SHA256 é calculada sobre o corpo enviado.
7. A requisição é enviada ao endpoint cadastrado.
8. O resultado é registrado no histórico de entregas.
9. Em caso de falha, o evento é programado para nova tentativa ou encaminhado à DLQ.

A primeira versão utilizará um único worker. A ordenação por `created_at` não representa garantia global de ordenação em cenários futuros com múltiplos workers.

### 5.8. Retentativas e Dead Letter Queue

Quando uma entrega falhar, o worker deverá programar novas tentativas utilizando os intervalos progressivos definidos:

| Retentativa | Intervalo após a falha |
|---|---:|
| 1ª | 1 minuto |
| 2ª | 5 minutos |
| 3ª | 30 minutos |
| 4ª | 2 horas |
| 5ª | 12 horas |

A política considera uma tentativa inicial de envio, seguida de até cinco retentativas. Após a falha da quinta retentativa, a entrega deverá ser encaminhada para a tabela `webhook_dead_letter`.

A DLQ deverá armazenar informações suficientes para identificar o evento, consultar seu payload, conhecer o motivo da falha e permitir o reprocessamento.

Cada retentativa de uma mesma entrega deverá preservar o identificador UUID do evento, permitindo a deduplicação pelo consumidor. O comportamento do identificador durante o replay administrativo deverá ser formalizado antes da implementação.

### 5.9. Reprocessamento administrativo

1. Um administrador solicita o reprocessamento de um evento da DLQ.
2. A API valida a autenticação e a autorização do perfil ADMIN.
3. O sistema verifica a existência do registro.
4. O evento é recolocado como pendente na Outbox.
5. A solicitação de reprocessamento é auditada, identificando o administrador responsável.
6. O worker processará o evento novamente.

A política de preservação ou geração de identificador no replay deverá ser definida antes da implementação, sem comprometer a rastreabilidade da entrega original.

## 6. Contratos da API

Os caminhos abaixo representam a proposta de organização da API. Os caminhos definitivos deverão ser confirmados durante a implementação.

### 6.1. Cadastrar endpoint

**POST /webhooks**

Autenticação: obrigatória.

Request:

- `customer_id`: identificador do customer.
- `url`: endereço HTTPS de destino.
- `status`: situação inicial do endpoint, conforme valores permitidos.

Response — `201 Created`:

- Identificador do endpoint.
- Customer associado.
- URL cadastrada.
- Status.
- Secret gerada.

A secret deverá ser disponibilizada na resposta de criação, não sendo exposta nas consultas posteriores.

### 6.2. Listar endpoints de um customer

**GET /customers/:customerId/webhooks**

Autenticação: obrigatória.

Response — `200 OK`:

- Lista de endpoints associados ao customer.
- Identificador.
- URL.
- Status.
- Informações de criação e atualização, quando disponíveis.

Secrets não deverão ser retornadas.

### 6.3. Atualizar endpoint

**PATCH /webhooks/:id**

Autenticação: obrigatória.

Request:

- Campos permitidos para atualização, como URL e status.

Response — `200 OK`:

- Identificador do endpoint.
- Dados atualizados.
- Status atual.

### 6.4. Excluir endpoint

**DELETE /webhooks/:id**

Autenticação: obrigatória.

Response — `204 No Content`.

### 6.5. Consultar histórico de entregas

**GET /webhooks/:id/deliveries**

Autenticação: obrigatória.

Response — `200 OK`:

- Histórico das últimas 100 entregas.
- Resultado de cada tentativa.
- Payload enviado.
- Resposta recebida.
- Tempo de resposta.
- Informações de falha, quando existentes.

### 6.6. Reprocessar evento da DLQ

**POST /admin/webhooks/dead-letter/:id/replay**

Autenticação: obrigatória.

Autorização: perfil ADMIN.

Response — `200 OK`:

- Identificador do evento.
- Confirmação de que foi recolocado na Outbox.

O reprocessamento deverá registrar o administrador responsável pela solicitação.

### 6.7. Rotacionar secret

**POST /webhooks/:id/rotate-secret**

Autenticação: obrigatória.

Este caminho é uma proposta para a operação de rotação.

Response — `200 OK`:

- Nova secret gerada.
- Informação sobre o período de sobreposição de 24 horas.

A secret anterior deverá continuar válida durante o período de sobreposição.

## 7. Payload e headers do webhook

### 7.1. Estrutura do payload

O evento deverá conter:

| Campo | Descrição |
|---|---|
| `event_id` | UUID único do evento |
| `event_type` | Tipo do evento, por exemplo `order.status_changed` |
| `timestamp` | Data e hora do evento em ISO 8601 |
| `order_id` | Identificador do pedido |
| `order_number` | Número do pedido |
| `from_status` | Status anterior |
| `to_status` | Novo status |
| `customer_id` | Identificador do customer |
| `total_cents` | Valor total do pedido em centavos |

Os itens do pedido não serão incluídos no payload. Caso o consumidor necessite dessas informações, deverá consultar o endpoint de pedidos existente.

O payload deverá ser renderizado e armazenado como snapshot no momento da inserção na Outbox. Dessa forma, uma alteração posterior no pedido não modificará o conteúdo do evento já registrado.

### 7.2. Headers HTTP

As requisições deverão incluir:

| Header | Descrição |
|---|---|
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento |
| `X-Signature` | Assinatura HMAC-SHA256 |
| `X-Timestamp` | Timestamp do envio |
| `X-Webhook-Id` | Identificador do endpoint de webhook |

O timestamp do header `X-Timestamp` representa o momento do envio da requisição. O campo `timestamp` do payload representa o momento de ocorrência do evento.

### 7.3. Assinatura

A assinatura será calculada utilizando HMAC-SHA256 sobre o corpo da requisição, com a secret individual do endpoint.

O consumidor deverá utilizar a mesma secret para validar a assinatura recebida.

A rotação de secret permitirá a utilização simultânea da secret antiga e da nova durante 24 horas.

## 8. Resiliência e segurança

### 8.1. Transactional Outbox

A alteração do pedido e a criação do evento deverão ocorrer na mesma transação do banco.

Essa abordagem evita que uma alteração seja confirmada sem que o respectivo evento tenha sido persistido.

A indisponibilidade do sistema destinatário não deverá impedir a alteração do pedido.

### 8.2. Worker e processamento

O worker deverá:

- Consultar a Outbox a cada 2 segundos.
- Processar pequenos lotes.
- Utilizar timeout HTTP de 10 segundos.
- Registrar o resultado das entregas.
- Programar retentativas com backoff progressivo.
- Encaminhar eventos sem sucesso para a DLQ após as tentativas previstas.

### 8.3. Entrega e duplicidade

A estratégia de entrega será at-least-once.

Um evento poderá ser entregue mais de uma vez, por exemplo, quando o destinatário receber a requisição, mas a resposta não chegar ao worker.

O identificador UUID do evento deverá ser enviado no header `X-Event-Id`, permitindo que o consumidor implemente deduplicação.

Não haverá garantia de entrega exactly-once.

### 8.4. Validação de URL e payload

- Somente URLs HTTPS serão aceitas.
- A validação de entrada será realizada com Zod.
- O tamanho máximo do payload será de 64 KB.
- Payloads acima do limite deverão ser rejeitados, sem truncamento.
- O timeout das requisições HTTP será de 10 segundos.

### 8.5. Proteção de secrets

- Cada endpoint terá uma secret individual.
- A secret será gerada pelo sistema.
- A secret não deverá ser retornada em consultas comuns.
- A rotação deverá manter duas secrets válidas por 24 horas.
- O armazenamento e o acesso às secrets deverão seguir os requisitos de segurança definidos para a implementação.

## 9. Observabilidade

A funcionalidade deverá utilizar o logger Pino já existente no projeto.

### 9.1. Logs

Os registros deverão permitir identificar:

- Evento processado.
- Endpoint destinatário.
- Tentativa de entrega.
- Resultado da requisição.
- Código HTTP recebido.
- Tempo de resposta.
- Erro ocorrido.
- Encaminhamento para DLQ.
- Solicitação administrativa de replay.

Secrets e informações sensíveis não deverão ser registradas nos logs.

### 9.2. Métricas

Deverão ser acompanhadas métricas para:

- Quantidade de eventos pendentes na Outbox.
- Quantidade de eventos processados.
- Quantidade de entregas bem-sucedidas.
- Quantidade de entregas com falha.
- Quantidade de eventos encaminhados à DLQ.
- Tempo de resposta dos endpoints.
- Quantidade de retentativas.
- Idade do evento pendente mais antigo.

A instrumentação específica dessas métricas deverá ser definida conforme os recursos de monitoramento disponíveis no ambiente.

### 9.3. Tracing

A possibilidade de rastreamento distribuído entre a API, o worker e o endpoint destinatário poderá ser avaliada posteriormente. A adoção de uma solução de tracing não foi definida na reunião.

## 10. Dependências

- Banco MySQL existente.
- Prisma ORM.
- Processo independente para execução do worker.
- Variável de ambiente `DATABASE_URL`.
- Endpoints HTTPS dos clientes.
- Biblioteca ou recurso compatível com HMAC-SHA256.
- Mecanismo de autenticação e autorização existente.
- Mecanismo de validação Zod.
- Logger Pino.

## 11. Critérios de aceite

- [ ] Usuários autenticados conseguem cadastrar endpoints de webhook.
- [ ] O cadastro valida URLs HTTPS.
- [ ] Cada endpoint recebe uma secret individual.
- [ ] A listagem não expõe secrets.
- [ ] É possível atualizar e excluir endpoints.
- [ ] A rotação mantém a secret antiga e a nova válidas por 24 horas.
- [ ] Alterações de status de pedidos geram eventos na Outbox.
- [ ] A gravação do pedido, histórico e evento ocorre na mesma transação.
- [ ] Falha ao persistir o evento provoca rollback da transação.
- [ ] O worker executa independentemente da API.
- [ ] O worker consulta eventos pendentes a cada 2 segundos.
- [ ] O envio utiliza timeout de 10 segundos.
- [ ] O payload contém os campos definidos nesta especificação.
- [ ] O payload armazenado representa um snapshot do evento.
- [ ] A assinatura HMAC-SHA256 pode ser validada pelo consumidor.
- [ ] O header `X-Event-Id` identifica unicamente o evento.
- [ ] Falhas são submetidas às retentativas previstas.
- [ ] A política contempla uma tentativa inicial e até cinco retentativas.
- [ ] Eventos sem sucesso são encaminhados para a DLQ.
- [ ] Administradores conseguem solicitar o replay de eventos.
- [ ] Solicitações de replay são auditadas.
- [ ] O histórico disponibiliza as últimas 100 entregas.
- [ ] Logs não expõem secrets.
- [ ] Payloads acima de 64 KB são rejeitados sem truncamento.

## 12. Estratégia de testes

A implementação deverá seguir os padrões existentes de testes com Vitest e Supertest.

### 12.1. Testes unitários

Cobrir:

- Validação de URL HTTPS.
- Validação do tamanho do payload.
- Geração e validação de assinatura HMAC.
- Rotação de secrets.
- Identificação de eventos.
- Cálculo dos intervalos de retentativa.
- Transições de estado dos eventos.
- Encaminhamento para DLQ.

### 12.2. Testes de integração

Cobrir:

- Cadastro, consulta, atualização e exclusão de endpoints.
- Associação dos endpoints ao customer informado.
- Persistência da Outbox na transação de alteração do pedido.
- Rollback quando a persistência do evento falhar.
- Processamento de eventos pelo worker.
- Registro do histórico de entregas.
- Encaminhamento de eventos para DLQ.
- Reprocessamento administrativo.
- Auditoria de replay.

### 12.3. Testes de contrato e segurança

Cobrir:

- Estrutura do payload.
- Headers enviados.
- Validação HMAC-SHA256.
- Rejeição de URLs HTTP.
- Rejeição de payload acima de 64 KB.
- Controle de acesso administrativo.
- Não exposição de secrets em consultas e logs.

## 13. Integração com o sistema existente

A implementação deverá respeitar a arquitetura e os padrões já presentes no OMS. Os arquivos a seguir foram identificados durante a análise do código existente.

### 13.1. Serviço de pedidos

Arquivo: `src/modules/orders/order.service.ts`

O método `changeStatus()` é o ponto de integração da funcionalidade.

A inserção do evento deverá participar da mesma transação que atualiza o pedido e registra seu histórico de status.

### 13.2. Repositório de pedidos

Arquivo: `src/modules/orders/order.repository.ts`

O repositório atual concentra operações de persistência relacionadas aos pedidos.

A funcionalidade de webhooks deverá manter suas próprias responsabilidades de persistência em um módulo específico, evitando adicionar ao repositório de pedidos responsabilidades de entrega HTTP.

### 13.3. Regras de transição de status

Arquivo: `src/modules/orders/order.status.ts`

As regras existentes de transição deverão continuar sendo respeitadas.

A geração de eventos deverá considerar apenas as transições válidas efetivamente realizadas.

### 13.4. Composição dos controllers

Arquivo: `src/app.ts`

A aplicação Express deverá receber os controllers do novo módulo, seguindo o padrão atual de composição e injeção de dependências.

### 13.5. Registro das rotas

Arquivo: `src/routes/index.ts`

O módulo de webhooks deverá ser registrado no roteador principal, seguindo a organização dos módulos existentes.

### 13.6. Autenticação e autorização

Arquivo: `src/middlewares/auth.middleware.ts`

Deverá ser reutilizado o middleware de autenticação existente.

As operações administrativas deverão utilizar a verificação de perfil por meio do mecanismo `requireRole`.

### 13.7. Validação das requisições

Arquivo: `src/middlewares/validate.middleware.ts`

As entradas da API deverão utilizar o middleware de validação existente, com schemas definidos por Zod.

### 13.8. Tratamento de erros

Arquivos:

- `src/shared/errors/app-error.ts`
- `src/middlewares/error.middleware.ts`

O novo módulo deverá reutilizar o padrão de erros da aplicação, utilizando `AppError` e o middleware global de tratamento.

Os códigos de erro específicos deverão utilizar o prefixo `WEBHOOK_*`.

### 13.9. Inicialização da API

Arquivo: `src/server.ts`

O entrypoint da API deverá continuar responsável pela inicialização do servidor HTTP e pelo encerramento controlado dos recursos utilizados pela aplicação.

A execução do worker será independente desse processo.

### 13.10. Inicialização do worker

Arquivo proposto: `src/worker.ts`

Será criado um entrypoint independente da API, com instância própria de `PrismaClient` e conexão com o mesmo banco.

O worker deverá ter ciclo de vida e encerramento controlados, sem depender do processo HTTP da API.

### 13.11. Configuração do banco

Arquivo: `src/config/database.ts`

A conexão será feita por meio do Prisma, utilizando o banco MySQL existente. O worker deverá criar seu próprio cliente Prisma, pois será executado em processo separado.

### 13.12. Configuração de ambiente

Arquivo: `src/config/env.ts`

A configuração existente utiliza Zod para validar variáveis de ambiente. Eventuais novas configurações necessárias ao worker deverão ser adicionadas seguindo esse padrão.

### 13.13. Persistência

Arquivo: `prisma/schema.prisma`

Serão propostos os modelos e relacionamentos necessários para endpoints, Outbox e DLQ, utilizando UUIDs e convenções compatíveis com o schema atual.

As alterações de schema e migrations ainda não foram implementadas.

### 13.14. Testes existentes

Arquivos:

- `tests/orders.test.ts`
- `tests/helpers/factories.ts`
- `tests/setup.ts`

Os testes da nova funcionalidade deverão seguir os padrões de Vitest e Supertest já utilizados pelo projeto.

As factories poderão ser estendidas para criação de endpoints de webhook e dados relacionados. A rotina de limpeza dos testes deverá considerar as novas tabelas quando elas forem implementadas.

## 14. Riscos e pontos pendentes

- Definir a regra de vínculo entre usuário autenticado e customer.
- Definir o comportamento de eventos pendentes quando um endpoint for removido.
- Definir se o destino e as configurações do endpoint serão congelados no momento da criação da entrega.
- Definir o comportamento transacional quando o payload ultrapassar 64 KB.
- Formalizar a política de preservação do identificador no replay administrativo.
- Avaliar a política de retenção e limpeza das tabelas.
- Monitorar o crescimento da Outbox e da DLQ.
- Avaliar rate limiting por cliente após observar o uso real.
- Reavaliar ordenação e concorrência caso sejam necessários múltiplos workers.
- Definir os detalhes de armazenamento e proteção das secrets.
- Avaliar proteção contra SSRF no envio para URLs externas.

---

**Observação:** Este documento especifica a solução proposta. Os arquivos, modelos, endpoints e componentes identificados como novos ainda não foram implementados no código-fonte.