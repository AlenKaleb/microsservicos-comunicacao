# `.docker/prometheus.yaml`

Configuração do Prometheus para scraping das métricas de serviços e do Collector.

## Código (original)

```yaml
scrape_configs:
  - job_name: 'otel-collector'
    scrape_interval: 10s
    static_configs:
      - targets: ['goapp:8080']
      - targets: ['goapp2:8181']
      - targets: ['goapp3:8282']
      - targets: ['otel-collector:8889']
      - targets: ['otel-collector:8888']
```

## Anotações técnicas

- **`job_name`**: identifica o conjunto de targets no Prometheus.
- **`scrape_interval`**: intervalo de coleta (10s) para dados quase em tempo real.
- **`static_configs`**: define endereços fixos (rede interna do Compose).

## Boas práticas sugeridas

- Agrupar targets por `job_name` mais específicos (ex.: `go-services`, `otel-collector`).
- Usar service discovery em ambientes dinâmicos (Kubernetes, Consul).
