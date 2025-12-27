# `Dockerfile`

Build multi-stage para gerar um binário Go estático e publicar em uma imagem Alpine mínima.

## Código (original)

```dockerfile
FROM golang:latest as builder
WORKDIR /app
COPY . .

RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build --ldflags="-w -s" -o ms cmd/microservice/main.go

FROM alpine:latest
COPY --from=builder /app/ms /app/ms
CMD ["/app/ms"]
```

## Anotações técnicas

- **Stage `builder`**: usa imagem Go para compilar.
- **`CGO_ENABLED=0`**: produz binário estático, mais simples de distribuir.
- **`--ldflags="-w -s"`**: remove símbolos e reduz tamanho do binário.
- **Stage final (Alpine)**: imagem pequena para execução.

## Boas práticas sugeridas

- Fixar versões de imagem (`golang:1.xx`, `alpine:3.xx`) para builds reproduzíveis.
- Adicionar `USER` não-root no runtime quando necessário.
