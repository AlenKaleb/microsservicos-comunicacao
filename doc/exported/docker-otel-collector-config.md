# `.docker/otel-collector-config.yaml`

Configura o pipeline do OpenTelemetry Collector para receber OTLP gRPC e exportar traces e métricas.

## Código (original)

```yaml
receivers:
  otlp:
    protocols:
      grpc:

exporters:
  prometheus:
    endpoint: "0.0.0.0:8889"
    const_labels:
      label1: value1

  logging:

  zipkin:
    endpoint: "http://zipkin-all-in-one:9411/api/v2/spans"
    format: proto

  otlp:
    endpoint: jaeger-all-in-one:4317
    tls:
      insecure: true

processors:
  batch:

extensions:
  health_check:
  pprof:
    endpoint: :1888
  zpages:
    endpoint: :55679

service:
  extensions: [pprof, zpages, health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [logging, zipkin, otlp]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [logging, prometheus]
```

## Anotações técnicas

### Receivers
- **`otlp/grpc`**: recebe spans e métricas do SDK Go.

### Exporters
- **`prometheus`**: expõe métricas em `/metrics` para scraping.
- **`logging`**: escreve dados em log, útil para debug.
- **`zipkin`**: envia traces no formato `proto` para Zipkin.
- **`otlp`**: envia traces para Jaeger via OTLP.

### Processors
- **`batch`**: agrupa dados para reduzir overhead de exportação.

### Extensions
- **`health_check`**: endpoint de saúde.
- **`pprof`**: profiling.
- **`zpages`**: diagnóstico interno.

### Pipelines
- **`traces`**: OTLP → batch → logging/zipkin/otlp.
- **`metrics`**: OTLP → batch → logging/prometheus.

## Boas práticas sugeridas

- Adicionar `resource` e `attributes` processors para enriquecer dados.
- Configurar fila e retry em exportadores críticos.
