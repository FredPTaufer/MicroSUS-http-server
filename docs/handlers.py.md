# handlers.py — funções de cada rota

**Em uma frase:** implementa as rotas; valida a entrada, chama o repositório e devolve a resposta.

## Assinatura
```python
handler(req, params) -> bytes da resposta
```
- `req`: objeto `Requisicao` (método, caminho, headers, body)
- `params`: parâmetros da URL, ex.: `{"id": "3"}`

## Rotas

| Rota | Função | Status |
|---|---|---|
| `POST /login` | `login` | 200 / 403 |
| `POST /pacientes` | `cadastrar_paciente` | 201 |
| `GET /fila` | `visualizar_fila` | 200 (HTML) |
| `GET /pacientes/{id}` | `consultar_paciente` | 200 / 404 |
| `POST /chamar` | `chamar_proximo` | 200 / 404 (fila vazia) |
| `POST /pacientes/{id}/finalizar` | `finalizar_atendimento` | 200 / 404 / 409 / 400 |
| `GET /estatisticas` | `estatisticas` | 200 |

## Código importante

### 1. Ler e validar o JSON do body

```python
def _ler_json_objeto(req):
    if not req.body:
        raise ErroRequisicao("Body vazio: envie um JSON")
    try:
        dados = json.loads(req.body.decode("utf-8-sig"))
    except (UnicodeDecodeError, json.JSONDecodeError):
        raise ErroRequisicao("JSON invalido")
    if not isinstance(dados, dict):
        raise ErroRequisicao("O JSON deve ser um objeto, ex.: {\"campo\": \"valor\"}")
    return dados
```

**Explicação:**
- `utf-8-sig` aceita UTF-8 **com ou sem BOM** (o PowerShell 5 costuma pôr BOM).
- Precisa ser um **objeto** JSON (`{...}`), não lista nem número.

### 2. Buscar paciente pelo `{id}` da URL

```python
def _buscar_paciente_ou_404(params):
    texto = params["id"]
    if not (texto.isascii() and texto.isdigit()):   # "abc", "-1", "1.5"...
        raise PacienteNaoEncontrado(f"Paciente {texto!r} nao existe")
    paciente = repositorio.buscar(int(texto))
    if paciente is None:
        raise PacienteNaoEncontrado(f"Paciente {texto} nao existe")
    return paciente
```

**Explicação:** id que não é número **também** vira 404 (não 400), mantendo a semântica de "recurso não existe".

### 3. Campo de texto obrigatório

```python
def _texto_obrigatorio(dados, campo):
    if campo not in dados:
        raise ErroRequisicao(f"Campo obrigatorio ausente: {campo}")
    valor = dados[campo]
    if not isinstance(valor, str):
        raise ErroRequisicao(f"Campo '{campo}' deve ser texto (string)")
    valor = valor.strip()
    if not valor:
        raise ErroRequisicao(f"Campo '{campo}' nao pode ser vazio")
    return valor
```

**Explicação:** valida existência, tipo e conteúdo (não vazio) em um só lugar, reaproveitado por várias rotas.

### 4. Cadastrar

```python
def cadastrar_paciente(req, params):
    dados = _ler_json_objeto(req)
    nome = _texto_obrigatorio(dados, "nome")
    sintoma = _texto_obrigatorio(dados, "sintoma")
    prioridade = _texto_obrigatorio(dados, "prioridade")

    if prioridade not in PRIORIDADES:
        raise ErroRequisicao(
            f"Prioridade invalida: {prioridade!r}. Use vermelho, amarelo ou verde")

    paciente = repositorio.cadastrar(nome, sintoma, prioridade)
    return resposta_json(201, paciente.to_dict())
```

**Explicação:** valida os 3 campos, confere a prioridade e devolve **201** com o paciente criado.

### 5. Finalizar — ordem das checagens

```python
def finalizar_atendimento(req, params):
    paciente = _buscar_paciente_ou_404(params)   # 404: existe?
    paciente.validar_finalizacao()               # 409: estado permite?

    dados = _ler_json_objeto(req)                # 400: body ok?
    prognostico = _texto_obrigatorio(dados, "prognostico")

    paciente = repositorio.finalizar(paciente.id, prognostico)
    return resposta_json(200, paciente.to_dict())
```

**Explicação:** a ordem é **404 → 409 → 400**. Checar o estado antes do body evita responder "JSON inválido" para um paciente que nem poderia ser finalizado.

### 6. Chamar próximo

```python
def chamar_proximo(req, params):
    paciente = repositorio.chamar_proximo()
    if paciente is None:
        return resposta_erro(404, "Fila vazia: nenhum paciente EM_FILA")
    return resposta_json(200, paciente.to_dict())
```

**Explicação:** não lê body — o servidor escolhe quem chamar (prioridade + FIFO). Fila vazia → **404**.

## Exceção local
```python
class ErroRequisicao(Exception):
    """Dados invalidos enviados pelo cliente. O roteador responde 400."""
```
**Explicação:** o handler só levanta; quem converte para **400** é o `router.py`.

## Para decorar
Handlers são **finos**: validam, delegam ao `repositorio` e montam a resposta. Regra de negócio fica em `models`/`repository`.
