# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-sales-catalog-engine.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-sales-catalog-engine.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-sales-catalog-engine.state.mcp.create` - Criação de novo MCP
- `mcp-sales-catalog-engine.state.mcp.update` - Atualização de MCP existente
- `mcp-sales-catalog-engine.state.mcp.delete` - Exclusão de MCP
- `mcp-sales-catalog-engine.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-sales-catalog-engine.state.events.>` - Todos os eventos de estado
- `mcp-sales-catalog-engine.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-sales-catalog-engine.state.events.template` - Eventos relacionados a templates
- `mcp-sales-catalog-engine.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-sales-catalog-engine.state.cache.invalidate` - Invalidação de cache
- `mcp-sales-catalog-engine.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-sales-catalog-engine.mcp.generate` - Geração de projeto MCP
- `mcp-sales-catalog-engine.mcp.validate` - Validação de projeto MCP
- `mcp-sales-catalog-engine.mcp.deploy` - Deploy de projeto MCP
- `mcp-sales-catalog-engine.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-sales-catalog-engine.mcp.handlers.>` - Todos os handlers MCP
- `mcp-sales-catalog-engine.mcp.handlers.tools` - Handlers de tools
- `mcp-sales-catalog-engine.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-sales-catalog-engine.ai.chat` - Requisições de chat
- `mcp-sales-catalog-engine.ai.rag` - Operações de RAG
- `mcp-sales-catalog-engine.ai.memory` - Operações de memória
- `mcp-sales-catalog-engine.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-sales-catalog-engine.ai.models.>` - Operações com modelos
- `mcp-sales-catalog-engine.ai.models.load` - Carregamento de modelo
- `mcp-sales-catalog-engine.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-sales-catalog-engine.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-sales-catalog-engine.infrastructure.storage.>` - Operações de storage
- `mcp-sales-catalog-engine.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-sales-catalog-engine.services.orchestration.>` - Operações de orquestração
- `mcp-sales-catalog-engine.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-sales-catalog-engine.monitoring.metrics.>` - Publicação de métricas
- `mcp-sales-catalog-engine.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-sales-catalog-engine.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-sales-catalog-engine.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-sales-catalog-engine.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-sales-catalog-engine.<componente>.<evento>` ou `mcp-sales-catalog-engine.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-sales-catalog-engine-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-sales-catalog-engine.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-sales-catalog-engine.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-sales-catalog-engine.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-sales-catalog-engine.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

