# Design Docs com IA — Sistema de Webhooks de Notificação de Pedidos

## 1. Sobre o desafio

Este repositório documenta a proposta de implementação de um Sistema de Webhooks de Notificação de Pedidos para um sistema de gerenciamento de pedidos (OMS).

O trabalho foi desenvolvido a partir da análise de uma transcrição de reunião entre profissionais de Produto, Engenharia e Segurança, considerando também a arquitetura e o código-fonte existentes no projeto.

O objetivo foi transformar as decisões e os requisitos discutidos na reunião em documentos técnicos consistentes, rastreáveis e alinhados à realidade do sistema.

A documentação contempla os requisitos do produto, a especificação funcional, a proposta arquitetural, as decisões arquiteturais e a rastreabilidade das informações utilizadas.

## 2. Ferramentas de IA utilizadas

A ferramenta de inteligência artificial utilizada durante a atividade foi:

- **ChatGPT:** apoio à análise da transcrição, compreensão da arquitetura existente, identificação de requisitos e decisões, elaboração dos documentos técnicos e revisão cruzada da documentação.

As demais ferramentas foram utilizadas como apoio ao desenvolvimento e à organização da entrega:

- **Git Bash:** exploração do repositório, execução de comandos Git e conferência dos arquivos.
- **GitHub:** organização e versionamento dos documentos da atividade.
- **Visual Studio Code:** edição e organização dos arquivos Markdown.

A inteligência artificial foi utilizada como apoio à engenharia de software, com validação das informações a partir das fontes disponíveis no repositório. As decisões e os conteúdos foram revisados para evitar informações inventadas ou divergentes das fontes.

A inteligência artificial foi utilizada como apoio à engenharia de software, com validação das informações a partir das fontes disponíveis no repositório.

## 3. Workflow adotado

O desenvolvimento da documentação foi organizado nas seguintes etapas:

1. **Exploração do projeto:** análise da estrutura de diretórios, dos arquivos de configuração, das rotas, dos serviços, dos modelos e dos padrões arquiteturais existentes.
2. **Análise da reunião:** leitura da transcrição para identificar requisitos, restrições, decisões técnicas, participantes, riscos e questões em aberto.
3. **Rastreabilidade:** identificação das informações relevantes da transcrição e dos caminhos de código utilizados como evidência.
4. **Decisões arquiteturais:** elaboração dos ADRs para registrar as principais decisões, alternativas consideradas e consequências.
5. **Proposta arquitetural:** elaboração do RFC com a solução técnica proposta, integração com o sistema existente e pontos que ainda precisam de avaliação.
6. **Especificação funcional:** elaboração do FDD com os fluxos, contratos, regras de negócio, validações e critérios de aceite.
7. **Requisitos do produto:** elaboração do PRD com objetivos, requisitos funcionais e não funcionais, métricas, riscos e itens fora do escopo.
8. **Revisão cruzada:** comparação entre os documentos para identificar divergências e manter consistência entre requisitos, decisões e proposta técnica.

A elaboração foi incremental: os documentos foram revisados e ajustados conforme novas inconsistências eram identificadas.

## 4. Prompts customizados

Foram utilizados prompts específicos para orientar a análise, a produção e a revisão dos documentos.

### 4.1. Análise da transcrição e do código existente

```text
Atue como um engenheiro de software sênior e analista de arquitetura.

Analise a transcrição da reunião e a estrutura do projeto existente.

Identifique:
- Requisitos funcionais e não funcionais.
- Regras de negócio.
- Decisões técnicas explícitas.
- Restrições e dependências.
- Riscos e questões em aberto.
- Alternativas discutidas e seus motivos de descarte.
- Arquivos, classes, métodos, rotas e componentes existentes relacionados à solução.

Não invente informações. Diferencie claramente fatos identificados nas fontes de propostas ou recomendações.

Utilize a transcrição e o código existente como fontes de verdade.
```

### 4.2. Produção dos documentos

```text
Atue como um engenheiro de software sênior responsável pela documentação técnica.

Elabore o documento solicitado utilizando como fontes a transcrição da reunião, o código existente e as decisões arquiteturais já registradas.

Requisitos:
- Mantenha consistência com a arquitetura existente.
- Não invente requisitos ou decisões.
- Diferencie decisões confirmadas de questões em aberto.
- Registre alternativas consideradas quando aplicável.
- Inclua rastreabilidade para as informações relevantes.
- Utilize linguagem técnica clara e objetiva.
- Evite contradições com os demais documentos.

Antes de concluir, confira se o conteúdo está coerente com as fontes disponíveis.
```

### 4.3. Revisão cruzada da documentação

```text
Atue como um revisor técnico independente.

Revise os documentos PRD, FDD, RFC e ADRs em conjunto.

Verifique:
- Consistência entre requisitos e especificação funcional.
- Alinhamento entre a solução arquitetural e as decisões registradas.
- Coerência com a transcrição da reunião.
- Compatibilidade com os padrões identificados no código existente.
- Contradições, informações duplicadas ou requisitos sem rastreabilidade.
- Decisões apresentadas como definitivas que ainda deveriam estar em aberto.
- Critérios de aceite e métricas mensuráveis.

Apresente os problemas encontrados e as correções recomendadas.

Não altere o código-fonte do projeto. O escopo desta atividade é a documentação.
```

## 5. Iterações e ajustes realizados

A elaboração da documentação ocorreu de forma incremental, em seis ciclos principais de produção e revisão. Em cada ciclo, os documentos foram analisados e ajustados conforme inconsistências, lacunas ou necessidades de maior detalhamento eram identificadas.

Entre os principais ajustes realizados estão:

- Revisão dos requisitos para manter alinhamento com as decisões registradas na reunião.
- Ajustes na política de retentativas, diferenciando a tentativa inicial das cinco retentativas posteriores.
- Alinhamento do comportamento da Dead Letter Queue com o fluxo de replay administrativo.
- Esclarecimento da estratégia de entrega *at-least-once* e da deduplicação por identificador do evento.
- Revisão da arquitetura do worker separado e da estratégia de polling.
- Registro das limitações relacionadas à ordenação dos eventos quando houver múltiplos workers.
- Ajustes na especificação dos contratos e das regras de segurança.
- Revisão dos ADRs para garantir contexto, decisão, alternativas e consequências.
- Atualização da rastreabilidade para relacionar informações da transcrição e caminhos do código.
- Revisão cruzada do PRD, FDD, RFC e ADRs para eliminar divergências.

As alterações foram realizadas somente nos arquivos de documentação, preservando o código-fonte original do projeto.

## 6. Como navegar pela entrega

A documentação está organizada da seguinte maneira:

| Documento | Descrição |
|---|---|
| [PRD](docs/PRD.md) | Requisitos do produto, objetivos, métricas, riscos e escopo. |
| [FDD](docs/FDD.md) | Especificação funcional, fluxos, regras de negócio, contratos e critérios de aceite. |
| [RFC](docs/RFC.md) | Proposta técnica e arquitetural da solução. |
| [ADRs](docs/adrs/README.md) | Índice das decisões arquiteturais registradas. |
| [ADR-001](docs/adrs/ADR-001-outbox-no-mysql.md) | Transactional Outbox no MySQL. |
| [ADR-002](docs/adrs/ADR-002-worker-separado-com-polling.md) | Worker separado com polling. |
| [ADR-003](docs/adrs/ADR-003-retry-e-dead-letter-queue.md) | Política de retentativas e Dead Letter Queue. |
| [ADR-004](docs/adrs/ADR-004-assinatura-hmac-e-rotacao-de-secrets.md) | Assinatura HMAC e rotação de secrets. |
| [ADR-005](docs/adrs/ADR-005-entrega-at-least-once-e-deduplicacao.md) | Entrega at-least-once e deduplicação. |
| [ADR-006](docs/adrs/ADR-006-reuso-dos-padroes-arquiteturais.md) | Reutilização dos padrões arquiteturais existentes. |
| [TRACKER](docs/TRACKER.md) | Rastreabilidade entre informações da transcrição e evidências no código. |

---

**Observação:** esta entrega tem como objetivo documentar e propor a solução de Webhooks. Não foram realizadas alterações na implementação do sistema.