# PRD — Product Requirements Document
## Notificações de pedidos por Webhooks

| Campo | Informação |
|---|---|
| Produto | Order Management System (OMS) |
| Funcionalidade | Webhooks de saída para mudanças de status de pedidos |
| Autor | Diego — Engenharia de Software |
| Status | Proposto |
| Data | 04/12/2026 |

## 1. Resumo executivo

Este documento especifica os requisitos de produto para disponibilizar notificações por webhooks quando houver mudanças de status nos pedidos do OMS.

A funcionalidade permitirá que sistemas de clientes B2B recebam notificações automaticamente, reduzindo a dependência de consultas periódicas (*polling*) à API.

A solução deverá garantir que a alteração do pedido e o registro do evento de notificação sejam persistidos atomicamente. O envio HTTP será realizado por um worker independente, com política de retentativas e encaminhamento de eventos não entregues para uma fila de mensagens não processadas (Dead Letter Queue — DLQ).

## 2. Contexto e problema

Atualmente, os clientes B2B precisam consultar periodicamente a API para identificar mudanças no status de seus pedidos. Esse modelo provoca consultas desnecessárias, aumenta o consumo de recursos e pode atrasar a identificação de atualizações.

A reunião de levantamento identificou três clientes interessados na funcionalidade:

- Atlas Comercial;
- MaxDistribuição;
- Nova Cargo.

A Atlas Comercial sinalizou que poderá migrar de fornecedor caso a necessidade não seja atendida até o fim do trimestre.

A solução deverá permitir que os clientes registrem endpoints HTTPS e recebam notificações automaticamente quando ocorrerem mudanças nos status de pedidos.

## 3. Público-alvo

**Clientes B2B integrados ao OMS**

Empresas que precisam acompanhar o ciclo de vida dos pedidos em seus próprios sistemas, sem depender de consultas frequentes à API.

**Equipe de administração e operação**

Responsável por acompanhar falhas de entrega e solicitar o reprocessamento de eventos que tenham sido encaminhados à DLQ.

## 4. Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
|---|---|---|
| Reduzir o atraso das notificações | Tempo entre a confirmação da mudança de status e a entrega ao endpoint | Meta inferior a 10 segundos |
| Reduzir consultas desnecessárias | Necessidade de polling para identificar mudanças de status | Notificações automáticas disponíveis para os clientes inscritos |
| Evitar perda de eventos por falhas de envio | Eventos persistidos na Outbox em relação às mudanças elegíveis confirmadas | 100% das mudanças elegíveis devem registrar evento na mesma transação |
| Permitir recuperação de falhas | Eventos não entregues encaminhados à DLQ | 100% dos eventos que esgotarem as retentativas devem ser registrados na DLQ |
| Permitir rastreabilidade | Identificação de eventos e tentativas de entrega | Identificador único por evento e histórico de entregas |

A meta inferior a 10 segundos é um objetivo de negócio, não uma garantia absoluta de entrega. O tempo efetivo também depende do volume da fila, do processamento do worker e da disponibilidade e latência do endpoint do cliente.

## 5. Escopo

### 5.1 Dentro do escopo

- Cadastro de endpoints HTTPS para recebimento de webhooks.
- Associação dos endpoints a um cliente.
- Seleção dos status de pedido que devem gerar notificações.
- Consulta, edição e remoção de endpoints cadastrados.
- Geração e gerenciamento de secrets individuais por endpoint.
- Assinatura dos payloads utilizando HMAC-SHA256.
- Registro transacional dos eventos na Outbox MySQL.
- Processamento assíncrono por worker independente.
- Envio HTTP com timeout de 10 segundos.
- Retentativas com intervalos progressivos.
- Encaminhamento de eventos sem sucesso para DLQ.
- Consulta ao histórico das entregas.
- Reprocessamento administrativo de eventos da DLQ.
- Identificação única dos eventos para permitir deduplicação pelos consumidores.

### 5.2 Fora do escopo

- Recebimento de webhooks enviados pelos sistemas dos clientes (*inbound webhooks*).
- Dashboard visual para acompanhamento das entregas pelos clientes.
- Envio de notificações por e-mail sobre falhas.
- Garantia de entrega exatamente uma vez (*exactly-once*).
- Execução inicial com múltiplos workers.
- Implementação de rate limiting individual por cliente nesta primeira versão.
- Implementação do arquivamento automático de eventos entregues após 30 dias, conforme discutido na reunião.

## 6. Requisitos funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RF-01 | O sistema deve permitir cadastrar um endpoint HTTPS associado explicitamente a um cliente. | Alta |
| RF-02 | O sistema deve permitir selecionar os status de pedido para os quais o endpoint deseja receber notificações. | Alta |
| RF-03 | O sistema deve permitir consultar, editar e remover endpoints cadastrados. | Alta |
| RF-04 | O sistema deve gerar uma secret individual para cada endpoint e disponibilizá-la no cadastro e na rotação. | Alta |
| RF-05 | O sistema deve gerar eventos para mudanças de status elegíveis e persistir o evento na Outbox na mesma transação da alteração do pedido. | Alta |
| RF-06 | O sistema deve disponibilizar um worker independente que consulte a Outbox em intervalos de 2 segundos, processe os eventos pendentes e realize o envio HTTP. | Alta |
| RF-07 | O sistema deve assinar as notificações com HMAC-SHA256 e disponibilizar os cabeçalhos de identificação e assinatura. | Alta |
| RF-08 | O sistema deve executar retentativas de envio conforme os intervalos definidos e encaminhar eventos sem sucesso à DLQ. | Alta |
| RF-09 | O sistema deve disponibilizar consulta ao histórico das últimas 100 entregas de um endpoint. | Média |
| RF-10 | O sistema deve permitir que usuários com papel ADMIN solicitem o reprocessamento de eventos da DLQ. | Alta |
| RF-11 | O sistema deve registrar quem solicitou o reprocessamento administrativo. | Média |
| RF-12 | O sistema deve disponibilizar um identificador único e estável para cada evento, permitindo que o consumidor identifique notificações duplicadas. | Alta |

## 7. Requisitos não funcionais

| ID | Requisito | Critério |
|---|---|---|
| RNF-01 | Segurança de transporte | Somente URLs HTTPS devem ser aceitas para endpoints. |
| RNF-02 | Autenticidade | Os payloads devem utilizar assinatura HMAC-SHA256. |
| RNF-03 | Proteção de secrets | Secrets não devem ser expostas em logs. O mecanismo de armazenamento protegido deverá ser definido na implementação. |
| RNF-04 | Rotação de credenciais | Durante a rotação, a secret anterior e a nova devem ser aceitas simultaneamente por 24 horas. |
| RNF-05 | Limite de payload | Payloads acima de 64 KB devem ser rejeitados, sem truncamento. |
| RNF-06 | Timeout | Cada tentativa de envio HTTP deve possuir timeout de 10 segundos. |
| RNF-07 | Consistência transacional | A falha ao registrar o evento na Outbox deve provocar rollback da transação de alteração do pedido. |
| RNF-08 | Resiliência | Falhas temporárias de comunicação devem acionar a política de retentativas. |
| RNF-09 | Rastreabilidade | Eventos e entregas devem possuir identificadores que permitam correlacionar o processamento. |
| RNF-10 | Compatibilidade | A implementação deve reutilizar os padrões arquiteturais e bibliotecas já adotados pelo projeto. |

## 8. Regras de negócio

1. Somente mudanças de status de pedidos contempladas pela inscrição do endpoint devem gerar notificações para ele.
2. A alteração do pedido e a persistência do evento na Outbox devem ocorrer na mesma transação.
3. O payload deve representar um snapshot dos dados relevantes no momento da geração do evento.
4. A entrega será do tipo *at-least-once*. Portanto, um evento poderá ser enviado mais de uma vez.
5. O identificador `X-Event-Id` deverá permanecer estável durante as retentativas do mesmo evento.
6. O consumidor deverá utilizar o identificador do evento para implementar deduplicação.
7. A assinatura deverá utilizar HMAC-SHA256 e uma secret individual por endpoint.
8. A rotação de secret deverá manter a validade da secret anterior e da nova durante 24 horas.
9. O limite máximo do payload será de 64 KB. Payloads maiores não poderão ser truncados.
10. O reprocessamento de eventos da DLQ deverá ser restrito a usuários com papel ADMIN e registrar o responsável pela solicitação.

## 9. Política de retentativas e recuperação

Os envios que falharem deverão ser submetidos a intervalos progressivos de retentativa:

| Etapa | Intervalo |
|---|---:|
| 1ª retentativa | 1 minuto |
| 2ª retentativa | 5 minutos |
| 3ª retentativa | 30 minutos |
| 4ª retentativa | 2 horas |
| 5ª retentativa | 12 horas |

Após o esgotamento das retentativas, o evento deverá ser encaminhado à DLQ, preservando as informações necessárias para auditoria e reprocessamento.

A política adotada considera o envio inicial seguido de até cinco retentativas, respeitando os intervalos definidos na tabela acima. Após a falha da quinta retentativa, o evento será encaminhado à DLQ.

## 10. Segurança e controle de acesso

- As operações de gerenciamento de endpoints deverão exigir autenticação.
- O cliente deverá ser informado explicitamente nas operações de cadastro.
- O reprocessamento da DLQ deverá exigir papel ADMIN.
- Os endpoints deverão utilizar HTTPS.
- As notificações deverão ser assinadas com HMAC-SHA256.
- As secrets não deverão aparecer em logs ou respostas de consulta.
- A rotação deverá permitir período de transição de 24 horas entre as credenciais.

A validação de vínculo entre o usuário autenticado e o cliente informado no cadastro ainda não foi definida na reunião e deverá ser decidida antes da disponibilização da funcionalidade.

Também deverão ser avaliadas medidas de proteção contra SSRF, incluindo bloqueio de destinos internos e validação de redirecionamentos. HTTPS, isoladamente, não elimina esse risco.

## 11. Critérios de aceite

| ID | Critério |
|---|---|
| CA-01 | Um usuário autenticado consegue cadastrar um endpoint HTTPS associado a um cliente. |
| CA-02 | URLs HTTP são rejeitadas durante a validação. |
| CA-03 | O endpoint recebe somente notificações dos status aos quais está inscrito. |
| CA-04 | A alteração do pedido e o registro do evento na Outbox são confirmados atomicamente. |
| CA-05 | Uma falha na persistência da Outbox provoca rollback da alteração do pedido. |
| CA-06 | O worker processa eventos pendentes sem bloquear a requisição de alteração do pedido. |
| CA-07 | O payload enviado contém os dados definidos no contrato e possui assinatura válida. |
| CA-08 | Uma falha temporária aciona as retentativas previstas. |
| CA-09 | Eventos que esgotam as retentativas são encaminhados à DLQ. |
| CA-10 | A consulta de histórico retorna no máximo as últimas 100 entregas. |
| CA-11 | Usuários sem papel ADMIN não conseguem solicitar replay da DLQ. |
| CA-12 | O replay administrativo registra quem solicitou a operação. |
| CA-13 | O mesmo evento mantém seu identificador durante as retentativas. |
| CA-14 | A implementação disponibiliza métricas e logs suficientes para acompanhar o processamento e as falhas. |

## 12. Estratégia de testes

### 12.1 Testes unitários

- Validação de URLs HTTPS.
- Validação dos status inscritos.
- Geração e validação de assinatura HMAC.
- Aplicação dos intervalos de retentativa.
- Regras de encaminhamento para a DLQ.
- Regras de autorização administrativa.

### 12.2 Testes de integração

- Persistência atômica do pedido e do evento na Outbox.
- Rollback quando a gravação na Outbox falhar.
- Processamento de eventos pelo worker.
- Envio HTTP para endpoints simulados.
- Registro do histórico de entregas.
- Reprocessamento de eventos da DLQ.
- Rotação de secrets e período de validade simultânea.

### 12.3 Testes de segurança

- Rejeição de endpoints HTTP.
- Validação de assinatura e integridade do payload.
- Verificação de proteção das secrets em logs e respostas.
- Verificação das permissões para operações administrativas.
- Avaliação de SSRF e de destinos internos.

### 12.4 Testes de desempenho e resiliência

- Medição do tempo entre a mudança de status e a entrega.
- Avaliação do processamento em lotes pelo worker.
- Simulação de indisponibilidade do endpoint.
- Verificação do comportamento após timeout.
- Verificação da recuperação de eventos pendentes após reinicialização do worker.

## 13. Dependências

- Banco de dados MySQL já utilizado pelo OMS.
- Prisma ORM para persistência.
- Serviço de pedidos e transação de alteração de status.
- Infraestrutura para execução de um processo worker independente.
- Endpoints HTTPS disponibilizados pelos clientes.
- Configuração de secrets e mecanismo seguro de armazenamento.
- Autenticação e autorização já existentes no sistema.

## 14. Riscos

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Indisponibilidade do endpoint do cliente | Alta | Alto | Timeout, retentativas progressivas e DLQ. |
| Crescimento excessivo da Outbox ou DLQ | Média | Alto | Monitorar o volume das filas, arquivar eventos entregues após 30 dias e definir posteriormente a política de retenção dos eventos da DLQ. |
| Exposição de secrets | Média | Alto | Não registrar secrets em logs, restringir acesso e definir armazenamento protegido. |
| Entrega duplicada | Alta | Médio | Identificador estável por evento e deduplicação pelo consumidor. |
| Atraso superior à meta de 10 segundos | Média | Alto | Monitorar latência, volume pendente e tempo de processamento. |
| Comprometimento de endpoint por SSRF | Média | Alto | Validar destinos, bloquear redes internas e controlar redirecionamentos. |
| Falha no registro da Outbox | Baixa | Alto | Persistência na mesma transação do pedido, com rollback em caso de falha. |
| Perda de ordenação com futura execução paralela | Média | Médio | Iniciar com worker único e definir estratégia de particionamento ou bloqueio antes de escalar. |

## 15. Decisões e pontos pendentes

As decisões arquiteturais detalhadas estão documentadas no RFC e nos ADRs associados.

Os seguintes pontos ainda precisam de confirmação ou detalhamento:

1. Definir os valores e estados operacionais permitidos para os endpoints.
2. Definir a regra de autorização que vincula o usuário autenticado ao cliente informado.
3. Definir o comportamento de eventos pendentes quando um endpoint for editado ou removido.
4. Definir o tratamento de eventos cujo payload ultrapasse 64 KB, considerando a transação de alteração do pedido.
5. Definir os detalhes operacionais da futura política de arquivamento dos eventos entregues após 30 dias.
6. Definir o mecanismo de proteção das secrets em repouso e de gerenciamento da chave de criptografia.
7. Definir a estratégia de ordenação caso a solução evolua para múltiplos workers.
8. Definir a política de rate limiting por cliente, adiada para uma etapa posterior.

## 16. Documentos relacionados

- [FDD — Functional Design Document](FDD.md)
- [RFC — Notificações de pedidos por Webhooks](RFC.md)
- [ADR-001 — Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker separado com polling](adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003 — Retry e Dead Letter Queue](adrs/ADR-003-retry-e-dead-letter-queue.md)
- [ADR-004 — Assinatura HMAC e rotação de secrets](adrs/ADR-004-assinatura-hmac-e-rotacao-de-secrets.md)
- [ADR-005 — Entrega at-least-once e deduplicação](adrs/ADR-005-entrega-at-least-once-e-deduplicacao.md)
- [ADR-006 — Reuso dos padrões arquiteturais](adrs/ADR-006-reuso-dos-padroes-arquiteturais.md)