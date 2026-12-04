# ADR-001 — Persistência de eventos com Outbox no MySQL

## Status

Aceito — decisão definida na reunião técnica.

## Contexto

O Order Management System precisa notificar sistemas externos sempre que houver mudança no status de um pedido.

A alteração do pedido, a atualização do estoque e o registro do histórico são realizados dentro de uma transação Prisma em `OrderService.changeStatus()`.

Realizar uma chamada HTTP diretamente nesse fluxo poderia fazer com que a lentidão ou indisponibilidade do cliente externo bloqueasse a operação ou provocasse rollback da transação.

Também é necessário garantir que a alteração do pedido e o registro do evento sejam persistidos atomicamente.

## Decisão

Adotar o padrão Transactional Outbox utilizando uma tabela `webhook_outbox` no MySQL já utilizado pela aplicação.

A inserção do evento deverá ocorrer na mesma transação que atualiza o pedido e registra seu histórico.

O payload será armazenado como snapshot no momento da transação, contendo os dados do evento daquela mudança de status.

Um worker independente será responsável por consultar os eventos pendentes e realizar os envios HTTP.

A tabela deverá possuir índices que apoiem a consulta por status e data de criação.

## Alternativas Consideradas

### Envio HTTP síncrono dentro da transação

Descartado porque a disponibilidade e o tempo de resposta do endpoint externo poderiam bloquear a operação do pedido ou causar rollback.

### Redis Streams

Descartado porque exigiria infraestrutura adicional, aumentando a complexidade operacional para uma equipe pequena, enquanto o MySQL existente atende à necessidade.

## Consequências

### Positivas

- Garante atomicidade entre a mudança do pedido e a criação do evento.
- Evita chamadas HTTP dentro da transação de negócio.
- Reutiliza a infraestrutura MySQL existente.
- Permite que o envio seja realizado de forma assíncrona.
- Preserva o conteúdo do evento por meio do snapshot armazenado.

### Negativas

- Introduz novas tabelas e lógica de persistência.
- O worker precisa consultar periodicamente o banco.
- A tabela de outbox exige estratégia de retenção e manutenção, embora o arquivamento após 30 dias tenha sido adiado.
- A entrega assíncrona exige tratamento de falhas, tentativas e duplicidades.

## Referências

- `src/modules/orders/order.service.ts`
- `src/config/database.ts`
- `prisma/schema.prisma`
- `TRANSCRICAO.md` — [09:03] a [09:08] e [09:52]
