# repository.py — armazenamento em memória + fila de prioridade

**Em uma frase:** guarda os pacientes num `dict` e mantém a fila num **heap** ordenado por prioridade e chegada.

## Estruturas
```python
self._pacientes = {}     # {id: Paciente}  -> busca O(1)
self._heap = []          # [(peso_prioridade, id)] -> fila de prioridade
self._proximo_id = 1     # IDs sequenciais
```

**Explicação:** a chave do heap é a tupla `(peso, id)`:
- `peso`: vermelho=0, amarelo=1, verde=2 → o heap devolve o **menor** primeiro.
- `id`: desempate; id menor = chegou antes → **FIFO** dentro da mesma prioridade.

## Código importante

### 1. Cadastrar

```python
def cadastrar(self, nome, sintoma, prioridade):
    if prioridade not in PESO_PRIORIDADE:
        raise ValueError(f"Prioridade invalida: {prioridade!r}")

    paciente = Paciente(self._proximo_id, nome, sintoma, prioridade)
    self._proximo_id += 1

    self._pacientes[paciente.id] = paciente
    heapq.heappush(self._heap, (PESO_PRIORIDADE[prioridade], paciente.id))
    return paciente
```

**Explicação:** cria o paciente (já nasce `EM_FILA`), guarda no dict e empurra no heap com o peso da prioridade.

### 2. Listar a fila sem alterar o heap

```python
def listar_fila(self):
    return [self._pacientes[id] for _, id in sorted(self._heap)]
```

**Explicação:** `sorted()` cria uma **cópia ordenada**; o heap original continua intacto. Só entram pacientes que estão no heap (ou seja, `EM_FILA`).

### 3. Chamar o próximo (cuidado com a ordem)

```python
def chamar_proximo(self):
    if not self._heap:
        return None
    _, id = self._heap[0]        # espia o topo, sem remover
    paciente = self._pacientes[id]
    paciente.chamar()            # valida a transição; se falhar, levanta exceção
    heapq.heappop(self._heap)    # só remove DEPOIS de dar certo
    return paciente
```

**Explicação:** espia o topo → muda o estado → só então remove. Se a transição falhar, nada se perde na fila.

### 4. Finalizar com 404 e 409

```python
def finalizar(self, id, prognostico):
    paciente = self.buscar(id)
    if paciente is None:
        raise PacienteNaoEncontrado(f"Paciente {id} nao existe")
    paciente.finalizar(prognostico)
    return paciente
```

**Explicação:** não existe → **404**; estado errado → **409** (vem do `paciente.finalizar`).

### 5. Estatísticas

```python
def estatisticas(self):
    por_estado = {e: 0 for e in ESTADOS}
    por_prioridade = {p: 0 for p in PRIORIDADES}
    for p in self._pacientes.values():
        por_estado[p.estado] += 1
        por_prioridade[p.prioridade] += 1
    return {"total": len(self._pacientes),
            "porEstado": por_estado, "porPrioridade": por_prioridade}
```

**Explicação:** conta **todos** os pacientes (não só a fila), por estado e por prioridade.

### 6. Instância única

```python
repositorio = Repositorio()
```

**Explicação:** um único objeto compartilhado por todos os handlers — o estado do sistema é **global em memória**.

## Para decorar
**dict para buscar + heap para priorizar.** A concorrência é resolvida pelo lock do `server.py`, não aqui.
