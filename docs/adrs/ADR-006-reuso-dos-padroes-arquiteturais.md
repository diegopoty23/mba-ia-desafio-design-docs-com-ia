# ADR-006 — Reutilização dos padrões arquiteturais existentes

## Status

Aceito — decisão definida na reunião técnica.

## Contexto

O Order Management System possui padrões estabelecidos para organização dos módulos, validação de requisições, autenticação, tratamento de erros, persistência e logging.

A nova funcionalidade de webhooks precisa ser integrada sem introduzir convenções incompatíveis com o restante da aplicação.

Também é necessário manter a alteração de status do pedido como ponto de integração para geração dos eventos, preservando a atomicidade da transação existente.

## Decisão

Criar o módulo `src/modules/webhooks`, seguindo a organização utilizada pelos demais módulos da aplicação:

- Controller;
- Service;
- Repository;
- Routes;
- Schemas.

A validação das entradas deverá utilizar Zod e o middleware `validate` existente.

A autenticação deverá reutilizar o middleware `authenticate`. As operações administrativas de replay deverão utilizar `requireRole('ADMIN')`.

Os erros específicos da funcionalidade deverão seguir o padrão `AppError`, com códigos iniciados pelo prefixo `WEBHOOK_`, mantendo a integração com o middleware central de erros.

O logging deverá utilizar o logger Pino existente.

A integração com o fluxo de pedidos ocorrerá no método `OrderService.changeStatus()`. A inserção do evento na Outbox deverá receber o transaction client e participar da mesma transação que atualiza o pedido e seu histórico.

A função de publicação do evento deverá receber a transação, o pedido e os status anterior e novo, seguindo a proposta discutida na reunião:

`publishWebhookEvent(tx, order, fromStatus, toStatus)`.

O filtro de status de cada endpoint deverá ser aplicado no momento da inserção do evento na Outbox.

## Alternativas Consideradas

### Criar uma arquitetura independente para webhooks

Descartada porque duplicaria responsabilidades já atendidas pela aplicação, aumentando a complexidade de manutenção e a inconsistência entre módulos.

### Concentrar toda a lógica no módulo de pedidos

Descartada porque misturaria as responsabilidades de gerenciamento e entrega de webhooks com as regras de negócio de pedidos.

A integração deverá ocorrer no fluxo de alteração de status, mas as responsabilidades próprias de webhooks permanecerão no módulo dedicado.

### Implementar autenticação e tratamento de erros próprios

Descartada porque a aplicação já possui middlewares e classes compartilhados que atendem às necessidades da funcionalidade.

## Consequências

### Positivas

- Preserva a consistência arquitetural do sistema.
- Reutiliza autenticação, validação, logging e tratamento de erros.
- Mantém as responsabilidades de webhooks isoladas em um módulo próprio.
- Garante atomicidade entre a alteração do pedido e a criação do evento.
- Facilita a manutenção e a revisão de segurança.

### Negativas

- O módulo de webhooks dependerá dos componentes compartilhados da aplicação.
- A integração transacional exige atenção aos limites de responsabilidade entre pedidos e webhooks.
- A evolução dos padrões compartilhados poderá afetar a funcionalidade.

## Referências

- `src/modules/orders/order.service.ts`
- `src/modules/orders/order.routes.ts`
- `src/modules/customers/customer.routes.ts`
- `src/middlewares/auth.middleware.ts`
- `src/middlewares/validate.middleware.ts`
- `src/middlewares/error.middleware.ts`
- `src/shared/errors/app-error.ts`
- `src/shared/logger/index.ts`
- `src/routes/index.ts`
- `TRANSCRICAO.md` — [09:27] a [09:30] e [09:40] a [09:42]
