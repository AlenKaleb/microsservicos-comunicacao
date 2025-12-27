# `cmd/microservice/main.go`

Este arquivo é o *entrypoint* do serviço. Ele inicializa observabilidade, carrega configurações, cria o servidor HTTP e controla o ciclo de vida do processo.

## Código (original)

```go
package main

import (
    "context"
    "fmt"
    "log"
    "net/http"
    "os"
    "os/signal"
    "time"

    "github.com/devfullcycle/microservices-demo/internal/web"
    "github.com/spf13/viper"

    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"

    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    "go.opentelemetry.io/otel/propagation"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.21.0"
)

func initProvider(serviceName, collectorURL string) (func(context.Context) error, error) {
    ctx := context.Background()

    res, err := resource.New(ctx,
        resource.WithAttributes(
            semconv.ServiceName(serviceName),
        ),
    )
    if err != nil {
        return nil, fmt.Errorf("failed to create resource: %w", err)
    }
    ctx, cancel := context.WithTimeout(ctx, time.Second)
    defer cancel()
    conn, err := grpc.DialContext(ctx, collectorURL,
        grpc.WithTransportCredentials(insecure.NewCredentials()),
        grpc.WithBlock(),
    )
    if err != nil {
        return nil, fmt.Errorf("failed to create gRPC connection to collector: %w", err)
    }

    traceExporter, err := otlptracegrpc.New(ctx, otlptracegrpc.WithGRPCConn(conn))
    if err != nil {
        return nil, fmt.Errorf("failed to create trace exporter: %w", err)
    }

    bsp := sdktrace.NewBatchSpanProcessor(traceExporter)
    tracerProvider := sdktrace.NewTracerProvider(
        sdktrace.WithSampler(sdktrace.AlwaysSample()),
        sdktrace.WithResource(res),
        sdktrace.WithSpanProcessor(bsp),
    )
    otel.SetTracerProvider(tracerProvider)

    otel.SetTextMapPropagator(propagation.TraceContext{})

    return tracerProvider.Shutdown, nil
}

// load env vars cfg
func init() {
    // viper env vars setup
    viper.AutomaticEnv()
    // viper.SetDefault("TITLE", "Microservice Demo")
    // viper.SetDefault("BACKGROUND_COLOR", "green")
    // viper.SetDefault("RESPONSE_TIME", 1000)
    // viper.SetDefault("EXTERNAL_CALL_URL", "http://google.com")
    // viper.SetDefault("EXTERNAL_CALL_METHOD", "GET")
    // viper.SetDefault("REQUEST_NAME_OTEL", "microservice-demo")
    // viper.SetDefault("OTEL_SERVICE_NAME", "microservice-demo")
    // viper.SetDefault("OTEL_EXPORTER_OTLP_ENDPOINT", "localhost:4317")
    // viper.SetDefault("HTTP_PORT", ":8080")
}

func main() {
    sigCh := make(chan os.Signal, 1)
    signal.Notify(sigCh, os.Interrupt)

    ctx, cancel := signal.NotifyContext(context.Background(), os.Interrupt)
    defer cancel()

    shutdown, err := initProvider(viper.GetString("OTEL_SERVICE_NAME"), viper.GetString("OTEL_EXPORTER_OTLP_ENDPOINT"))
    if err != nil {
        log.Fatal(err)
    }
    defer func() {
        if err := shutdown(ctx); err != nil {
            log.Fatal("failed to shutdown TracerProvider: %w", err)
        }
    }()

    tracer := otel.Tracer("microservice-tracer")

    templateData := &web.TemplateData{
        Title:              viper.GetString("TITLE"),
        BackgroundColor:    viper.GetString("BACKGROUND_COLOR"),
        ResponseTime:       time.Duration(viper.GetInt("RESPONSE_TIME")),
        ExternalCallURL:    viper.GetString("EXTERNAL_CALL_URL"),
        ExternalCallMethod: viper.GetString("EXTERNAL_CALL_METHOD"),
        RequestNameOTEL:    viper.GetString("REQUEST_NAME_OTEL"),
        OTELTracer:         tracer,
    }
    server := web.NewServer(templateData)
    router := server.CreateServer()

    go func() {
        log.Println("Starting server on port", viper.GetString("HTTP_PORT"))
        if err := http.ListenAndServe(viper.GetString("HTTP_PORT"), router); err != nil {
            log.Fatal(err)
        }
    }()

    select {
    case <-sigCh:
        log.Println("Shutting down gracefully, CTRL+C pressed...")
    case <-ctx.Done():
        log.Println("Shutting down due to other reason...")
    }

    // Create a timeout context for the graceful shutdown
    _, shutdownCancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer shutdownCancel()
}
```

## Anotações técnicas

### 1. *Imports* e dependências
- **`viper`**: leitura de variáveis de ambiente sem necessidade de parse manual.
- **OpenTelemetry SDK**: cria *tracer provider* e exporta spans via OTLP (gRPC).
- **`grpc` com `insecure`**: conexão sem TLS, adequada para redes internas do Docker Compose.

### 2. `initProvider`
- **Resource com `ServiceName`**: adiciona metadados essenciais ao trace (identidade do serviço).
- **`WithTimeout`**: evita bloqueios eternos ao tentar conectar no Collector.
- **`BatchSpanProcessor`**: agrega spans e envia em lote, reduzindo overhead.
- **`AlwaysSample`**: garante 100% de amostragem, útil em demo; em produção, use *sampling* configurável.
- **Propagador `TraceContext`**: habilita compatibilidade W3C para continuidade de trace entre serviços.

### 3. `init()` com Viper
- **`AutomaticEnv()`**: lê todas as variáveis de ambiente automaticamente.
- **Defaults comentados**: indicam valores esperados, embora aqui sejam fornecidos pelo `docker-compose.yaml`.

### 4. `main()`
- **`signal.NotifyContext`**: cria contexto cancelável para *graceful shutdown*.
- **`initProvider`**: inicializa o pipeline de observabilidade e retorna função de shutdown para flush de spans.
- **`TemplateData`**: configura parâmetros de renderização e o tracer usado pelo handler HTTP.
- **Goroutine para `ListenAndServe`**: permite que o `main` continue esperando sinal de término.
- **`select` com `sigCh`**: aguarda interrupção (CTRL+C) ou cancelamento do contexto.

## Boas práticas sugeridas

- Configurar `sampling` via env (ex.: `OTEL_TRACES_SAMPLER`), evitando `AlwaysSample` em produção.
- Adicionar **timeout** e **cancelamento** reais no shutdown HTTP (ex.: `http.Server.Shutdown`).
- Validar configuração obrigatória (porta, OTEL endpoint) ao iniciar.
