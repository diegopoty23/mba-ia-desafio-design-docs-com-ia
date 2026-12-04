# ADR-005 — Entrega at-least-once e deduplicação de eventos

## Status

Aceito — decisão definida na reunião técnica.

## Contexto

O processamento assíncrono de webhooks envolve falhas de comunicação, timeouts e retentativas.

Em determinadas situações, o servidor pode enviar um evento e não receber a confirmação do destinatário, mesmo que ele tenha processado a notificação.

Uma nova tentativa poderá resultar no recebimento duplicado do mesmo evento pelo cliente.

Garantir que cada evento seja processado exatamente uma vez exigiria coordenação adicional entre o OMS e os sistemas destinatários.

## Decisão

Adotar o modelo de entrega at-least-once.

O sistema poderá realizar mais de uma entrega do mesmo evento em razão de falhas ou retentativas.

Cada evento receberá um identificador UUID (`event_id`) no momento de sua inserção na Outbox.

O identificador deverá ser enviado ao destinatário por meio do header `X-Event-Id` e também estará presente no payload.

Os clientes consumidores serão responsáveis por utilizar esse identificador para implementar mecanismos de deduplicação.

O sistema não oferecerá garantia de processamento exactly-once.

## Alternativas Consideradas

### Entrega exactly-once

Descartada porque exigiria coordenação entre o OMS e os sistemas externos para garantir que um evento fosse processado uma única vez, aumentando significativamente a complexidade da solução.

### Entrega at-most-once

Descartada porque evitaria duplicidades à custa da possibilidade de perda definitiva de notificações diante de falhas de comunicação.

## Consequências

### Positivas

- Simplifica o mecanismo de entrega e retentativas.
- Permite recuperar falhas de comunicação sem descartar eventos.
- Utiliza um identificador único para facilitar a deduplicação.
- Evita a complexidade de coordenar atomicamente o processamento entre sistemas independentes.

### Negativas

- Os clientes precisam implementar deduplicação.
- O mesmo evento poderá ser recebido mais de uma vez.
- A documentação da integração deve deixar explícito que recebimento não significa processamento único.

## Referências

- `prisma/schema.prisma`
- `src/modules/orders/order.service.ts`
- `TRANSCRICAO.md` — [09:24] a [09:27] e [09:43] a [09:45]
