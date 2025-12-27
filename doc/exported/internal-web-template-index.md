# `internal/web/template/index.html`

Template HTML renderizado pelo serviço web. Ele usa o pacote `text/template` para interpolar dados dinâmicos.

## Código (original)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Microservice</title>
    <style>
        body {
           background-color: {{.BackgroundColor}};
        }
        h1 {
            text-align: center;
        }
    </style>
</head>
<body>
    <h1>{{.Title}}</h1>
    {{.Content}}
</body>
</html>
```

## Anotações técnicas

- **Interpolação de dados**: `{{.BackgroundColor}}`, `{{.Title}}` e `{{.Content}}` são campos de `TemplateData`.
- **Estilo inline**: define background e alinhamento centralizado do título.
- **Simplicidade**: mantém o template mínimo para facilitar demonstração de observabilidade.

## Boas práticas sugeridas

- Escapar conteúdo não confiável (o `text/template` já faz escaping para HTML por padrão).
- Externalizar CSS para melhorar organização e cache em aplicações maiores.
