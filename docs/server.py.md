# server.py — camada de rede (TCP + threads)

**Em uma frase:** cria o socket TCP, aceita conexões e atende **cada cliente em uma thread própria**.

## Código importante

### 1. Criar e preparar o socket

```python
servidor = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
servidor.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
servidor.bind((host, porta))
servidor.listen(128)
servidor.settimeout(1.0)
```

**Explicação:**
- `AF_INET` = IPv4; `SOCK_STREAM` = TCP.
- `SO_REUSEADDR` permite reiniciar o servidor sem esperar o SO liberar a porta.
- `bind` associa o socket ao IP + porta; `listen` coloca em modo de escuta.
- `settimeout(1.0)` no `accept` existe porque, no Windows, um `accept` bloqueante impede o **Ctrl+C**.

### 2. Loop de aceitação: 1 thread por cliente

```python
while True:
    try:
        conexao, endereco = servidor.accept()
    except socket.timeout:
        continue

    threading.Thread(target=atender_cliente, args=(conexao, endereco),
                     daemon=True).start()
```

**Explicação:**
- `accept()` devolve um **novo socket** exclusivo daquele cliente + o endereço dele.
- `daemon=True` → se o programa for encerrado, as threads não seguram o processo.

### 3. Seção crítica com lock

```python
with _trava_dados:
    resposta = rotear(req)
```

**Explicação:**
- `_trava_dados` garante que **só uma thread por vez** mexe na fila, nos IDs e nos estados.
- A leitura (`ler_requisicao`) e o envio (`sendall`) ficam **fora** do lock, pois são E/S de rede e podem demorar.

### 4. Log com lock próprio

```python
def log(texto):
    with _trava_log:
        print(texto, flush=True)
```

**Explicação:**
- `_trava_log` impede que os prints de threads diferentes se misturem.
- `flush=True` força a saída imediata no terminal.

## Tratamento de erros
- `socket.timeout` → responde 400 "Timeout".
- `RequisicaoInvalida` → responde 400.
- `OSError` (ex.: cliente resetou a conexão) → só loga e descarta.

## Para decorar
`accept` em loop + **1 thread por cliente** + **2 locks** (`_trava_dados` para os dados, `_trava_log` para o log).
