# http_response.py — monta a resposta HTTP em bytes

**Em uma frase:** transforma status + corpo em bytes prontos para `sendall()`.

## Formato que ele monta
```
HTTP/1.1 201 Created\r\n
Content-Type: application/json; charset=utf-8\r\n
Content-Length: 142\r\n
Connection: close\r\n
\r\n
{"id": 1, ...}
```

## Código importante

### 1. Função base

```python
def montar_resposta(status, corpo, content_type, headers_extras=None):
    if isinstance(corpo, str):
        corpo = corpo.encode("utf-8")

    linhas = [
        f"HTTP/1.1 {status} {MOTIVOS.get(status, 'Unknown')}",
        f"Content-Type: {content_type}",
        f"Content-Length: {len(corpo)}",
        "Connection: close",
    ]
    for nome, valor in (headers_extras or {}).items():
        linhas.append(f"{nome}: {valor}")

    cabecalho = "\r\n".join(linhas) + "\r\n\r\n"
    return cabecalho.encode("utf-8") + corpo
```

**Explicação:**
- **O corpo vira bytes ANTES de medir** — `Content-Length` conta **bytes**, não caracteres ("João" = 4 letras, 5 bytes em UTF-8).
- `MOTIVOS.get(status, ...)` pega o texto do status ("201 Created").
- `\r\n\r\n` no fim encerra os headers; depois vem o corpo.
- `Connection: close` avisa que a conexão fecha após a resposta.
- `headers_extras` permite adicionar headers como `Allow` ou `WWW-Authenticate`.

### 2. JSON

```python
def resposta_json(status, dados, headers_extras=None):
    texto = json.dumps(dados, ensure_ascii=False)
    return montar_resposta(status, texto, JSON, headers_extras)
```

**Explicação:** `ensure_ascii=False` mantém "João" legível em vez de `"Jo\u00e3o"`.

### 3. Atalho de erro

```python
def resposta_erro(status, mensagem):
    return resposta_json(status, {"erro": mensagem})
```

**Explicação:** padroniza todo erro como `{"erro": "..."}` em JSON.

## Dicionário de status

```python
MOTIVOS = {
    200: "OK", 201: "Created", 400: "Bad Request", 401: "Unauthorized",
    403: "Forbidden", 404: "Not Found", 405: "Method Not Allowed",
    409: "Conflict", 500: "Internal Server Error",
}
```

## Para decorar
Resposta = **status line + headers + `\r\n\r\n` + body**, e `Content-Length` é o tamanho do body em **bytes**.
