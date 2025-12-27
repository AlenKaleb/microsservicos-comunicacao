# `internal/web/server.go`

Define o roteamento HTTP, o handler principal e a integração com OpenTelemetry e Prometheus.

## Código (original)

```go
package web

import (
    "embed"
    "fmt"
    "io"
    "net/http"
    "text/template"
    "time"

    "github.com/go-chi/chi/middleware"
    "github.com/go-chi/chi/v5"
    "github.com/prometheus/client_golang/prometheus/promhttp"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/propagation"
    "go.opentelemetry.io/otel/trace"
)

//go:embed template/*
var templateContent embed.FS

type Webserver struct {
    TemplateData *TemplateData
}

// NewServer creates a new server instance
func NewServer(templateData *TemplateData) *Webserver {
    return &Webserver{
        TemplateData: templateData,
    }
}

// createServer creates a new server instance with go chi router
func (we *Webserver) CreateServer() *chi.Mux {
    router := chi.NewRouter()

    router.Use(middleware.RequestID)
    router.Use(middleware.RealIP)
    router.Use(middleware.Recoverer)
    router.Use(middleware.Logger)
    router.Use(middleware.Timeout(60 * time.Second))
    // promhttp
    router.Handle("/metrics", promhttp.Handler())
    router.Get("/", we.HandleRequest)
    return router
}

type TemplateData struct {
    Title              string
    BackgroundColor    string
    ResponseTime       time.Duration
    ExternalCallMethod string
    ExternalCallURL    string
    Content            string
    RequestNameOTEL    string
    OTELTracer         trace.Tracer
}

func (h *Webserver) HandleRequest(w http.ResponseWriter, r *http.Request) {
    carrier := propagation.HeaderCarrier(r.Header)
    ctx := r.Context()
    ctx = otel.GetTextMapPropagator().Extract(ctx, carrier)
    ctx, span := h.TemplateData.OTELTracer.Start(ctx, h.TemplateData.RequestNameOTEL)
    defer span.End()

    time.Sleep(time.Millisecond * h.TemplateData.ResponseTime)

    if h.TemplateData.ExternalCallURL != "" {
        var req *http.Request
        var err error
        if h.TemplateData.ExternalCallMethod == "GET" {
            req, err = http.NewRequestWithContext(ctx, "GET", h.TemplateData.ExternalCallURL, nil)
        } else if h.TemplateData.ExternalCallMethod == "POST" {
            req, err = http.NewRequestWithContext(ctx, "POST", h.TemplateData.ExternalCallURL, nil)
        } else {
            http.Error(w, "Invalid ExternalCallMethod", http.StatusInternalServerError)
            return
        }
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }
        otel.GetTextMapPropagator().Inject(ctx, propagation.HeaderCarrier(req.Header))
        resp, err := http.DefaultClient.Do(req)
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }
        defer resp.Body.Close()
        bodyBytes, err := io.ReadAll(resp.Body)
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }
        h.TemplateData.Content = string(bodyBytes)
    }

    tpl := template.Must(template.New("index.html").ParseFS(templateContent, "template/index.html"))
    err := tpl.Execute(w, h.TemplateData)
    if err != nil {
        http.Error(w, fmt.Sprintf("Error executing template: %v", err), http.StatusInternalServerError)
        return
    }
}
```

## Anotações técnicas

### 1. Embedding de template
- **`//go:embed template/*`**: empacota o HTML no binário final, evitando dependências externas de arquivos.
- **`embed.FS`**: facilita leitura com `ParseFS` do pacote `text/template`.

### 2. Router e middlewares
- **`RequestID`**: gera um ID único por request, útil em logs e correlação.
- **`RealIP`**: extrai IP real de cabeçalhos `X-Forwarded-For`.
- **`Recoverer`**: impede que panics derrubem o servidor.
- **`Logger`**: log básico de requisições.
- **`Timeout(60s)`**: impõe limite máximo de execução por request.
- **`/metrics`**: expõe métricas compatíveis com Prometheus.

### 3. `TemplateData`
- **DTO de view**: estrutura que fornece dados de renderização ao template.
- **`OTELTracer`**: injetado a partir do `main` para iniciar spans com contexto correto.

### 4. `HandleRequest`
- **Extração de contexto**: `Extract` lê headers W3C Trace Context para manter o trace distribuído.
- **Criação de span**: `Start` usa `RequestNameOTEL` para nomear spans.
- **Simulação de latência**: `Sleep` usa `ResponseTime` (configurável por env).
- **Chamada externa**:
  - Cria `http.Request` com `Context` propagado.
  - `Inject` injeta headers de trace na chamada downstream.
  - Resposta é lida e usada como `Content` no template.
- **Template**: `template.Must` falha rapidamente em problemas de parse; `Execute` renderiza o HTML.

## Boas práticas sugeridas

- Evitar usar `TemplateData` mutável e compartilhado para requests concorrentes (potencial *data race*).
  - Em produção, copie ou crie um struct por request.
- Reaproveitar `*template.Template` pré-parseado para reduzir overhead.
- Considerar `http.Client` com timeout configurado.
