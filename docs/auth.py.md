# auth.py — autenticação por chave de sessão (bônus)

**Em uma frase:** valida login e emite/verifica chaves de sessão guardadas em memória.

## Fluxo
1. `POST /login` com `{"usuario", "senha"}`.
2. Credenciais conferem → gera chave aleatória e devolve `{"chave": ...}`.
3. O cliente manda essa chave em `Authorization` em todo POST (menos `/login`).

## Código importante

### 1. Credenciais fixas + chaves em memória

```python
USUARIO = "admin"
SENHA = "admin123"

_chaves_validas = set()     # chaves de sessao emitidas e ainda validas
```

**Explicação:** credenciais fixas no servidor (o enunciado permite). As chaves vivem só na memória — reiniciar o servidor invalida tudo.

### 2. Comparação em tempo constante

```python
def credenciais_validas(usuario, senha):
    ok_usuario = secrets.compare_digest(usuario.encode("utf-8"), USUARIO.encode("utf-8"))
    ok_senha = secrets.compare_digest(senha.encode("utf-8"), SENHA.encode("utf-8"))
    return ok_usuario and ok_senha
```

**Explicação:**
- `compare_digest` leva o mesmo tempo independentemente de onde diferem → evita **timing attack**.
- Exige `bytes` quando há caracteres não-ASCII, por isso o `.encode("utf-8")`.
- Os dois testes rodam sempre (sem curto-circuito), mantendo o tempo constante.

### 3. Gerar chave

```python
def criar_sessao():
    chave = secrets.token_hex(16)
    _chaves_validas.add(chave)
    return chave
```

**Explicação:** `token_hex(16)` gera 16 bytes → **32 caracteres hexadecimais** aleatórios e seguros.

### 4. Extrair a chave do header

```python
def extrair_chave(headers):
    valor = headers.get("authorization", "").strip()
    partes = valor.split(None, 1)
    if len(partes) == 2 and partes[0].lower() == "bearer":
        return partes[1].strip()
    return valor
```

**Explicação:** aceita tanto a **chave pura** quanto o formato **`Bearer <chave>`**. Devolve `""` se o header não existe.

### 5. Validar

```python
def chave_valida(chave):
    return bool(chave) and chave in _chaves_validas
```

**Explicação:** chave vazia nunca é válida; senão, basta estar no set.

## Concorrência
Este módulo só é usado dentro do router, que já roda sob o lock do `server.py` — por isso o `set` **não precisa de lock próprio**.

## Para decorar
**Login gera chave aleatória; o resto exige essa chave.** Comparação segura com `compare_digest`.
