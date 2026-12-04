# ADR-003 — Política de retentativas e Dead Letter Queue

## Status

Aceito — decisão definida na reunião técnica.

## Contexto

O envio de webhooks depende da disponibilidade dos endpoints externos. Falhas temporárias, indisponibilidade do cliente ou demora na resposta podem impedir a entrega imediata de um evento.

A solução precisa permitir novas tentativas sem bloquear o processamento de outros pedidos e preservar informações sobre eventos que não puderam ser entregues.

## Decisão

Adotar uma política de retentativas com backoff exponencial, utilizando os seguintes intervalos após falhas:

- 1 minuto;
- 5 minutos;
- 30 minutos;
- 2 horas;
- 12 horas.

Após esgotar as tentativas previstas, o evento deverá ser transferido para uma tabela separada chamada `webhook_dead_letter`.

A DLQ deverá preservar o payload, o motivo da falha e o timestamp, permitindo análise e posterior reprocessamento.

Será disponibilizado o endpoint administrativo:

`POST /admin/webhooks/dead-letter/:id/replay`

Esse endpoint deverá recolocar o evento na Outbox como pendente. A operação deverá exigir a role `ADMIN` e registrar quem realizou o replay.

A política operacional considera o envio inicial seguido de até cinco retentativas, nos intervalos de 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas. Essa interpretação concilia os cinco intervalos definidos na reunião com a estimativa de aproximadamente 15 horas entre a primeira falha e a última tentativa.

## Alternativas Consideradas

### Retry indefinido

Descartado porque poderia manter eventos pendentes indefinidamente, sem permitir identificar claramente os casos que exigem intervenção.

### Apenas três tentativas

Descartado porque uma indisponibilidade planejada de aproximadamente duas horas poderia fazer o evento ser encerrado antes da recuperação do endpoint.

### Armazenar falhas somente na Outbox

Não adotado porque uma tabela separada permite distinguir eventos em processamento daqueles que esgotaram as tentativas e precisam de análise ou intervenção administrativa.

## Consequências

### Positivas

- Permite recuperar falhas temporárias sem intervenção manual imediata.
- Evita retentativas indefinidas.
- Preserva informações necessárias para diagnóstico.
- Permite reprocessamento administrativo.
- Mantém separadas as responsabilidades da Outbox e da DLQ.

### Negativas

- Introduz uma tabela adicional e operações de transferência e replay.
- Aumenta a complexidade do processamento e do monitoramento.
- Eventos definitivamente inválidos podem exigir intervenção administrativa.

## Referências

- `src/shared/errors/app-error.ts`
- `src/middlewares/auth.middleware.ts`
- `TRANSCRICAO.md` — [09:14] a [09:19] e [09:27] a [09:30]
