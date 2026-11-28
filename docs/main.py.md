# main.py — ponto de entrada

**Em uma frase:** é o "liga o servidor". Lê a porta da linha de comando e chama `iniciar_servidor()`.

## Código importante

```python
if __name__ == "__main__":
    if len(sys.argv) > 1:
        iniciar_servidor(porta=int(sys.argv[1]))
    else:
        iniciar_servidor()
```

**Explicação:**
- `__name__ == "__main__"` → só executa quando o arquivo é rodado direto (`python main.py`), não quando é importado.
- `sys.argv[1]` → primeiro argumento depois do nome do script, ou seja, a porta.
- Sem argumento → usa a porta padrão do `server.py` (8080).

## Como usar
- `python main.py` → porta **8080**
- `python main.py 9000` → porta **9000**

## Para decorar
Não tem lógica de HTTP: só **argumento → `server.iniciar_servidor(porta)`**. É o único arquivo que você roda.
