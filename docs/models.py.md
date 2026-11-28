# models.py — Paciente e a máquina de estados

**Em uma frase:** define o `Paciente` e **toda** a regra de mudança de estado.

## Máquina de estados
```
(novo) → EM_FILA --chamar()--> EM_ATENDIMENTO --finalizar()--> ATENDIDO
```

## Código importante

### 1. Constantes

```python
EM_FILA = "EM_FILA"
EM_ATENDIMENTO = "EM_ATENDIMENTO"
ATENDIDO = "ATENDIDO"
ESTADOS = (EM_FILA, EM_ATENDIMENTO, ATENDIDO)

PESO_PRIORIDADE = {"vermelho": 0, "amarelo": 1, "verde": 2}
PRIORIDADES = tuple(PESO_PRIORIDADE)
```

**Explicação:** menor peso = mais urgente (o heap devolve o menor primeiro).

### 2. Transição EM_FILA → EM_ATENDIMENTO

```python
def chamar(self):
    if self.estado == EM_ATENDIMENTO:
        raise TransicaoInvalida(
            "Paciente ja esta EM_ATENDIMENTO. Nao e possivel chama-lo novamente.")
    if self.estado == ATENDIDO:
        raise TransicaoInvalida(
            "Paciente ja esta ATENDIDO. Nao ha transicao possivel.")
    self.estado = EM_ATENDIMENTO
```

**Explicação:** só funciona a partir de `EM_FILA`. Qualquer outro estado → `TransicaoInvalida` (→ **409**).

### 3. Validação separada da finalização

```python
def validar_finalizacao(self):
    if self.estado == EM_FILA:
        raise TransicaoInvalida(
            "Paciente esta EM_FILA. Nao e possivel finalizar sem antes "
            "chamar para atendimento.")
    if self.estado == ATENDIDO:
        raise TransicaoInvalida(
            "Paciente ja esta ATENDIDO. Nao ha transicao possivel.")
```

**Explicação:** fica separada para o handler poder dar **409 antes** de validar o body (**400**). Assim a ordem das checagens fica correta.

### 4. Finalizar

```python
def finalizar(self, prognostico):
    self.validar_finalizacao()
    self.prognostico = prognostico
    self.estado = ATENDIDO
```

**Explicação:** só de `EM_ATENDIMENTO`; grava o prognóstico e muda para `ATENDIDO`.

### 5. Serialização para JSON

```python
def to_dict(self):
    return {
        "id": self.id,
        "nome": self.nome,
        "sintoma": self.sintoma,
        "prioridade": self.prioridade,
        "estado": self.estado,
        "horaChegada": self.hora_chegada,
        "prognostico": self.prognostico,
    }
```

**Explicação:** usa os nomes de campo do enunciado (`horaChegada` em camelCase).

## Exceções
- `TransicaoInvalida` → **409 Conflict**
- `PacienteNaoEncontrado` → **404 Not Found**

## Para decorar
**As regras de transição moram na classe**, então nenhum handler consegue quebrar o estado por esquecimento.
