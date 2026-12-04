# ADR-002 — Processamento assíncrono com worker separado e polling

## Status

Aceito — decisão definida na reunião técnica.

## Contexto

Os eventos de webhook precisam ser enviados sem bloquear as operações realizadas pela API.

A aplicação atualmente possui um processo de inicialização em `src/server.ts`, responsável por configurar o Express, conectar o Prisma e controlar o encerramento do servidor.

É necessário processar os eventos pendentes de forma independente, permitindo que falhas ou lentidão nos endpoints externos não comprometam o funcionamento da API.

## Decisão

Criar um processo worker independente, com entrypoint em `src/worker.ts` e script de execução `npm run worker`.

O worker utilizará a mesma configuração de conexão com o MySQL (`DATABASE_URL`), mas deverá criar seu próprio `PrismaClient`.

A cada dois segundos, o worker consultará a tabela `webhook_outbox`, buscando eventos pendentes em pequenos lotes.

Inicialmente, será utilizada uma única instância do worker, processando os eventos em ordem de `created_at`.

Essa decisão não estabelece garantia de ordenação global. A ordenação implícita por `order_id` é considerada apenas no cenário inicial de worker único.

## Alternativas Consideradas

### Processamento dentro do processo da API

Descartado porque associaria o envio dos webhooks ao ciclo de vida e aos recursos do servidor HTTP, aumentando o risco de interferência entre o processamento assíncrono e as requisições da API.

### Trigger no MySQL

Descartado porque triggers executam operações no banco, mas não oferecem um mecanismo nativo adequado para notificar diretamente um processo externo sobre novos eventos.

### Múltiplos workers desde a primeira versão

Adiado para uma evolução futura. A execução concorrente poderia comprometer a ordenação dos eventos de um mesmo pedido e exigiria mecanismos adicionais de coordenação.

## Consequências

### Positivas

- Isola o processamento de webhooks do servidor HTTP.
- Permite reiniciar o worker independentemente da API.
- Reutiliza o MySQL e a configuração de conexão existentes.
- O intervalo de polling de dois segundos atende à meta de entrega abaixo de dez segundos, conforme a decisão da reunião.

### Negativas

- Introduz um processo adicional para implantação e monitoramento.
- O polling gera consultas periódicas ao banco, inclusive quando não existem eventos pendentes.
- A solução inicial depende de uma única instância do worker.
- A ordenação não possui garantia global e precisará ser reavaliada caso haja processamento concorrente.

## Evolução futura

Caso seja necessário executar múltiplos workers, deverão ser avaliadas estratégias de particionamento por `order_id` ou utilização de locks pessimistas para coordenar o processamento.

Essas estratégias não fazem parte da implementação inicial.

## Referências

- `src/server.ts`
- `src/config/database.ts`
- `src/modules/orders/order.service.ts`
- `TRANSCRICAO.md` — [09:08] a [09:13]
