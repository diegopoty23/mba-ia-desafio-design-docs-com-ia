# ADR-004 — Assinatura HMAC e rotação de secrets

## Status

Aceito — decisão definida na reunião técnica.

## Contexto

Os webhooks enviam informações de pedidos para endpoints externos configurados pelos clientes B2B.

É necessário permitir que o destinatário verifique a autenticidade e a integridade do conteúdo recebido, evitando que terceiros consigam forjar notificações.

Também é necessário permitir a rotação de secrets sem interromper imediatamente a integração dos clientes.

## Decisão

Adotar assinatura HMAC-SHA256 calculada sobre o corpo do request.

Cada endpoint cadastrado terá uma secret própria, gerada pela aplicação e retornada no momento do cadastro.

A assinatura será enviada no header `X-Signature`.

A comunicação deverá utilizar exclusivamente HTTPS. URLs HTTP deverão ser rejeitadas pela validação do schema Zod.

A secret deverá permitir rotação por API, mantendo a secret antiga e a nova válidas simultaneamente durante uma janela de 24 horas.

O envio também deverá incluir os seguintes headers:

- `X-Event-Id`: identificador UUID do evento.
- `X-Signature`: assinatura HMAC-SHA256 do corpo.
- `X-Timestamp`: timestamp do envio.
- `X-Webhook-Id`: identificador do endpoint cadastrado.
- `Content-Type: application/json`.

O payload terá limite máximo de 64 KB. Payloads acima desse limite deverão resultar em erro, sem truncamento.

## Alternativas Consideradas

### Secret global compartilhada por todos os endpoints

Descartada porque o comprometimento de uma única secret afetaria todas as integrações. Secrets individuais limitam o impacto de um eventual vazamento.

### Comunicação HTTP sem assinatura

Descartada porque não forneceria mecanismo adequado para validar a autenticidade e integridade do payload.

### Substituição imediata da secret antiga

Descartada porque poderia interromper a integração durante o processo de atualização da configuração do cliente.

## Consequências

### Positivas

- Permite verificar a autenticidade e a integridade das notificações.
- Isola as credenciais por endpoint.
- Permite rotação de secrets com período de transição.
- Exige comunicação criptografada por HTTPS.
- Estabelece limite explícito para o tamanho dos payloads.

### Negativas

- Exige geração e armazenamento seguro das secrets.
- A implementação precisa calcular a assinatura de forma consistente com o corpo efetivamente enviado.
- A rotação exige controle temporal para manter as duas secrets válidas durante 24 horas.
- Os clientes precisam implementar a validação da assinatura recebida.

## Referências

- `src/middlewares/validate.middleware.ts`
- `src/modules/customers/customer.schemas.ts`
- `src/config/env.ts`
- `TRANSCRICAO.md` — [09:19] a [09:24] e [09:42] a [09:45]
