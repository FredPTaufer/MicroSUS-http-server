# views.py — HTML da página `/fila`

**Em uma frase:** monta a página HTML da fila (separado dos handlers para manter responsabilidades).

## Código importante

### 1. Escape contra XSS

```python
def _linha(posicao, p):
    return (
        "<tr>"
        f"<td>{posicao}</td>"
        f"<td>{p.id}</td>"
        f"<td>{escape(p.nome)}</td>"
        f"<td>{escape(p.sintoma)}</td>"
        f'<td><span class="badge {p.prioridade}">{ROTULO_PRIORIDADE[p.prioridade]}</span></td>'
        f"<td>{escape(p.hora_chegada)}</td>"
        "</tr>"
    )
```

**Explicação:**
- `html.escape()` converte `<`, `>`, `&`, `"`, `'` em entidades HTML.
- **Sem isso**, um paciente cadastrado com nome `<script>...</script>` executaria código no navegador (**XSS**).
- `posicao` e `p.id` são seguros (int), por isso não precisam de escape.

### 2. Montar a página

```python
def html_fila(pacientes):
    if pacientes:
        linhas = "\n".join(_linha(i, p) for i, p in enumerate(pacientes, start=1))
        conteudo = (
            "<table>\n<thead><tr><th>Posição</th><th>ID</th><th>Nome</th>"
            "<th>Sintoma</th><th>Prioridade</th><th>Chegada</th></tr></thead>\n"
            f"<tbody>\n{linhas}\n</tbody>\n</table>"
        )
        total = f"{len(pacientes)} paciente(s) aguardando atendimento"
    else:
        conteudo = '<div class="vazio">Nenhum paciente na fila.</div>'
        total = "Fila vazia"
```

**Explicação:**
- Recebe a lista **já ordenada** pelo repositório — a view não ordena nada.
- `enumerate(..., start=1)` gera a coluna "Posição" (1, 2, 3...).
- Fila vazia → mensagem amigável em vez de tabela vazia.

### 3. Página completa

```python
return f"""<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>MicroSUS - Fila de Atendimento</title>
<link rel="icon" href="data:,">
<style>{CSS}</style>
</head>
<body>
<h1>MicroSUS - Fila de Atendimento</h1>
<p class="sub">{total} · ordem: vermelho &gt; amarelo &gt; verde, e por chegada dentro de cada prioridade</p>
{conteudo}
</body>
</html>
"""
```

**Explicação:**
- `charset="utf-8"` garante acentos corretos no navegador.
- `<link rel="icon" href="data:,">` evita a requisição automática do `/favicon.ico` (que daria 404 no log).
- O CSS fica embutido (`<style>`), então a página é **autocontida**.

## Outros elementos
- `ROTULO_PRIORIDADE`: traduz `vermelho` → `Vermelho` etc.
- `CSS`: estilo da tabela e das badges coloridas de prioridade.

## Para decorar
`handlers` decide **o quê** responder; `views` decide **como** o HTML é escrito. Sempre **escape** dados do usuário.
