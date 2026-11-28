# router.py — (método + caminho) → handler

**Em uma frase:** é a **tabela de rotas** e o tradutor de exceções em códigos HTTP.

## Código importante

### 1. Tabela de rotas

```python
ROTAS = [
    ("POST", "/login",                     handlers.login),
    ("POST", "/pacientes",                 handlers.cadastrar_paciente),
    ("GET",  "/fila",                      handlers.visualizar_fila),
    ("GET",  "/pacientes/{id}",            handlers.consultar_paciente),
    ("POST", "/chamar",                    handlers.chamar_proximo),
    ("POST", "/pacientes/{id}/finalizar",  handlers.finalizar_atendimento),
    ("GET",  "/estatisticas",              handlers.estatisticas),
]
```

**Explicação:**
- Cada linha é `(método, padrão do caminho, função)`.
- `{id}` entre chaves é um **parâmetro de URL**, capturado em tempo de execução.

### 2. Casamento de rota com parâmetro

```python
def _casar(padrao, caminho):
    trechos_padrao = padrao.strip("/").split("/")
    trechos_caminho = caminho.strip("/").split("/")

    if len(trechos_padrao) != len(trechos_caminho):
        return None

    params = {}
    for esperado, recebido in zip(trechos_padrao, trechos_caminho):
        if esperado.startswith("{") and esperado.endswith("}"):
            if recebido == "":
                return None
            params[esperado[1:-1]] = recebido
        elif esperado != recebido:
            return None
    return params
```

**Explicação:**
- Divide padrão e caminho por `/` e compara **trecho a trecho**.
- Se o trecho do padrão é `{nome}`, guarda `params["nome"] = valor_da_URL`.
- `/pacientes/3` casa com `/pacientes/{id}` → `{"id": "3"}`.
- Número de trechos diferente já descarta a rota.

### 3. Autenticação antes do handler

```python
if req.metodo == "POST" and req.caminho.strip("/") != "login":
    chave = auth.extrair_chave(req.headers)
    if not auth.chave_valida(chave):
        motivo = ("Header Authorization ausente. Faca POST /login para obter a chave"
                  if not chave else "Chave de sessao invalida")
        return resposta_json(401, {"erro": motivo}, {"WWW-Authenticate": "Bearer"})
```

**Explicação:**
- Todo `POST` **exceto `/login`** exige chave válida em `Authorization`.
- Só roda **depois** de confirmar que rota e método existem, para não mascarar 404/405 com 401.

### 4. Exceção → status HTTP

```python
try:
    return handler(req, params)
except handlers.ErroRequisicao as erro:
    return resposta_erro(400, str(erro))
except PacienteNaoEncontrado as erro:
    return resposta_erro(404, str(erro))
except TransicaoInvalida as erro:
    return resposta_erro(409, str(erro))
except Exception:
    traceback.print_exc()
    return resposta_erro(500, "Erro interno do servidor")
```

| Exceção | Status |
|---|---|
| `ErroRequisicao` | 400 |
| `PacienteNaoEncontrado` | 404 |
| `TransicaoInvalida` | 409 |
| qualquer outra | 500 |

**Explicação:** o handler só levanta a exceção; o router é quem decide o código HTTP. Detalhes do erro inesperado ficam só no terminal (`traceback`).

### 5. 405 com header `Allow`

```python
if metodos_permitidos:
    return resposta_json(
        405,
        {"erro": f"Metodo {req.metodo} nao permitido para {req.caminho}",
         "permitidos": sorted(set(metodos_permitidos))},
        {"Allow": ", ".join(sorted(set(metodos_permitidos)))},
    )
```

**Explicação:** se o caminho existe mas o método não, responde **405** informando quais métodos valem — tanto no JSON quanto no header `Allow`.

## Para decorar
Router = **despacha** a requisição e **converte exceção em status HTTP**. Ordem: 404 (não existe) / 405 (método errado) / 401 (sem chave).
