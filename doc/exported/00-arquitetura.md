# Visão Geral da Arquitetura

Este documento descreve a arquitetura da branch atual e os principais conceitos usados no projeto.

## Topologia e fluxo

- **Três microsserviços Go (goapp, goapp2, goapp3)**: cada serviço expõe HTTP e métricas em `/metrics`, além de emitir *traces* para o OpenTelemetry Collector.
- **OpenTelemetry Collector**: recebe dados OTLP (gRPC) e distribui *traces* para Jaeger/Zipkin e métricas para Prometheus.
- **Jaeger/Zipkin**: ferramentas de *tracing* distribuído.
- **Prometheus**: coleta métricas expostas pelos serviços e pelo próprio Collector.
- **Grafana**: visualização de métricas (não há dashboard versionado aqui, mas está presente no stack).

## Conceitos e padrões relevantes

- **Instrumentação manual com OpenTelemetry**: o serviço cria *spans* manualmente e propaga contexto entre chamadas HTTP, permitindo rastreabilidade ponta-a-ponta.
- **Observabilidade**: uso combinado de *traces* (latência e causalidade), métricas (saúde e performance) e logs (apenas log básico no exemplo).
- **Configuração via ambiente**: Viper lê variáveis de ambiente, permitindo variar comportamento por serviço sem recompilar.
- **Graceful shutdown**: o processo reage a sinais do sistema operacional para encerramento ordenado.
- **Separation of Concerns**:
  - `cmd/microservice/main.go` coordena *bootstrap* (config, observabilidade, HTTP).
  - `internal/web/server.go` concentra HTTP handlers e roteamento.
  - `internal/web/template/index.html` contém a renderização da UI simples.

## Boas práticas aplicadas

- **Imagens Docker multi-stage**: reduz tamanho final da imagem e expõe binário minimalista.
- **Routers com middlewares padrão (chi)**: request ID, logs, recovery e timeout.
- **Propagação de contexto**: cabeçalhos de trace são preservados em chamadas externas.
- **Observability-first**: endpoints de métricas e *traces* habilitados por padrão.
