# http_parser.py — bytes do socket → objeto Requisicao

**Em uma frase:** lê o HTTP cru que chega pelo TCP e monta um objeto `Requisicao`.

## Formato que ele lê
```
POST /pacientes HTTP/1.1\r\n     <- request line
Host: localhost\r\n              <- headers
Content-Length: 53\r\n
\r\n                             <- linha vazia: fim dos headers
{"nome": ...}                    <- body (Content-Length bytes)
```

## Código importante

### 1. Ler até o fim dos headers

```python
buffer = b""
while FIM_HEADERS not in buffer:
    pedaco = conexao.recv(4096)
    if not pedaco:
        raise RequisicaoInvalida("Conexao encerrada antes do fim dos headers")
    buffer += pedaco
    if len(buffer) > MAX_HEADERS:
        raise RequisicaoInvalida("Headers grandes demais")

cabecalho, _, resto = buffer.partition(FIM_HEADERS)
return cabecalho, resto
```

**Explicação:**
- TCP é um **stream**: um `recv()` pode trazer só um pedaço (ou mais de uma requisição).
- Por isso acumula no `buffer` até aparecer `\r\n\r\n` (`FIM_HEADERS`).
- `partition` separa os headers do que já veio do body (`resto`).

### 2. Request line

```python
partes = linha.split(" ")
if len(partes) != 3:
    raise RequisicaoInvalida(f"Request line invalida: {linha!r}")
metodo, alvo, versao = partes
...
caminho = alvo.split("?", 1)[0]
return metodo.upper(), caminho, versao
```

**Explicação:**
- Deve ter exatamente 3 partes: método, alvo e versão.
- `split("?")` descarta a **query string** (`?a=1`), que este trabalho não usa.

### 3. Headers em minúsculo

```python
headers[nome.strip().lower()] = valor.strip()
```

**Explicação:** nomes de header **não diferenciam maiúsculas** (RFC 7230), então tudo é guardado em minúsculo para buscar sempre do mesmo jeito.

### 4. Ler exatamente `Content-Length` bytes

```python
def _ler_body(conexao, ja_lido, content_length):
    body = ja_lido
    while len(body) < content_length:
        faltam = content_length - len(body)
        pedaco = conexao.recv(min(4096, faltam))
        if not pedaco:
            raise RequisicaoInvalida("Conexao encerrada antes do fim do body")
        body += pedaco
    return body[:content_length]
```

**Explicação:**
- Lê só o que falta e **nunca mais que o necessário**.
- Se vier byte extra (outra requisição colada), corta com `[:content_length]`.

### 5. Função principal

```python
def ler_requisicao(conexao):
    cabecalho_bytes, resto = _ler_ate_fim_dos_headers(conexao)
    texto = cabecalho_bytes.decode("latin-1")
    linhas = texto.split("\r\n")

    metodo, caminho, versao = _parsear_request_line(linhas[0])
    headers = _parsear_headers(linhas[1:])
    ...
    body = _ler_body(conexao, resto, content_length)
    return Requisicao(metodo, caminho, versao, headers, body)
```

**Explicação:** headers são decodificados em `latin-1` (padrão HTTP); o body fica em **bytes** e quem usa decide a codificação (JSON usa UTF-8).

## Proteções
- Headers > 16 KB (`MAX_HEADERS`) ou body > 1 MB (`MAX_BODY`) → `RequisicaoInvalida`.
- Request line malformada ou versão não suportada → `RequisicaoInvalida`.
- Cliente fecha no meio → `RequisicaoInvalida` (vira **400**).

## Para decorar
**"Lê headers até `\r\n\r\n`, depois lê o body pelo `Content-Length`."**
