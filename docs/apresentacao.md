# Roteiro de apresentação — MicroSUS

---

## 0. Antes de começar (2 min antes)

- [ ] Servidor **reiniciado** (memória limpa, IDs começando em 1).
- [ ] `http://localhost:8080/fila` **aberto no navegador** (numa aba).
- [ ] Terminal do servidor visível — o log é prova de thread por conexão.
- [ ] `demo.http` aberto como plano B (blocos já prontos).

```powershell
python main.py
```

**Fale:** "Servidor HTTP/1.1 construído direto sobre sockets TCP, sem framework, dados em memória."

### Cole estas 4 linhas no PowerShell (uma vez só)

```powershell
$h = "http://127.0.0.1:8080"
$auth = @{}
function Req($metodo, $rota, $corpo) {
  try {
    $r = Invoke-WebRequest "$h$rota" -Method $metodo -Headers $auth -ContentType "application/json" -Body $corpo -UseBasicParsing
    "== $($r.StatusCode)"; $r.Content
  } catch { "== $([int]$_.Exception.Response.StatusCode)"; $_.ErrorDetails.Message }
}
```

Agora **toda** a demo é `Req MÉTODO "/rota" '{"json":...}'`. Mostra o status e o corpo, inclusive nos erros.

---

## 1. Sistema no ar (30 s) — critério "Visualização no Navegador"

```powershell
Req GET "/estatisticas"
Req GET "/fila"
```

**Esperado:** 200; estatísticas zeradas; `/fila` em HTML com "Nenhum paciente na fila".

**Fale:** "O `GET /fila` devolve `Content-Type: text/html`, por isso o navegador renderiza. O HTML é gerado em `views.py`, separado dos handlers."

👉 **Abra o navegador agora** em `/fila`. Não deixe para o fim.

---

## 2. Autenticação (bônus, 1 min)

```powershell
# sem chave -> 401
Req POST "/pacientes" '{"nome":"Teste","sintoma":"x","prioridade":"verde"}'

# senha errada -> 403
Req POST "/login" '{"usuario":"admin","senha":"errada"}'

# login certo -> 200 + chave (e já guarda no $auth)
$auth = @{ Authorization = (Invoke-RestMethod "$h/login" -Method Post -ContentType 'application/json' -Body '{"usuario":"admin","senha":"admin123"}').chave }
$auth.Authorization
```

**Fale:** "Todo POST, exceto `/login`, exige a chave no header `Authorization`. Ausente ou desconhecida → 401. Credenciais erradas no login → 403. As chaves ficam em memória: reiniciar o servidor as invalida."

---

## 3. Cadastro (1 min) — `POST /pacientes` → 201

Cadastre **4**, nesta ordem (a ordem importa para o FIFO):

```powershell
Req POST "/pacientes" '{"nome":"Ana Costa","sintoma":"tosse leve","prioridade":"verde"}'
Req POST "/pacientes" '{"nome":"Joao Pedro","sintoma":"febre alta","prioridade":"amarelo"}'
Req POST "/pacientes" '{"nome":"Maria Silva","sintoma":"dor no peito","prioridade":"vermelho"}'
Req POST "/pacientes" '{"nome":"Pedro Lima","sintoma":"enjoo","prioridade":"verde"}'
```

**Esperado:** 201, IDs 1–4, `"estado": "EM_FILA"`, `"horaChegada"` preenchida, `"prognostico": null`.

**Fale:** "O ID é gerado pelo servidor, sequencial. O paciente nasce sempre em `EM_FILA` — e isso está dentro da classe `Paciente`, não no handler."

👉 **F5 no navegador**: fila na ordem **Maria (vermelho), João (amarelo), Ana, Pedro (verdes)** — apesar da ordem de cadastro.

**Fale:** "A fila é um `heapq` de tuplas `(peso, id)`: vermelho=0, amarelo=1, verde=2. O `id` desempata e garante FIFO dentro da mesma prioridade."

---

## 4. Máquina de estados — o coração (3 min)

### 4.1 Inválida ANTES de começar → 409

```powershell
Req POST "/pacientes/1/finalizar" '{"prognostico":"alta"}'
```

**Esperado:** **409** — "Paciente esta EM_FILA. Nao e possivel finalizar sem antes chamar..."

**Fale:** "409 e não 400: o dado enviado está correto, o problema é o **estado atual** do recurso."

### 4.2 Chamar o próximo (transição válida)

```powershell
Req POST "/chamar"
```

**Esperado:** 200, **Maria (id 3)**, `estado: EM_ATENDIMENTO`.

**Fale:** "`/chamar` não recebe id: o servidor escolhe pela prioridade. Quem decide é o heap."

### 4.3 Um vermelho chega por último e fura a fila

```powershell
Req POST "/pacientes" '{"nome":"Carlos Souza","sintoma":"falta de ar","prioridade":"vermelho"}'
```

👉 **F5 no navegador**: Carlos em **1º**, mesmo tendo chegado por último.

```powershell
Req POST "/chamar"
```

**Esperado:** 200, **Carlos (id 5)**.

**Fale:** "Prioridade vence ordem de chegada — é o que a triagem de pronto-socorro exige."

### 4.4 Finalizar

```powershell
Req POST "/pacientes/3/finalizar" '{"prognostico":"Alta com repouso e retorno em 7 dias"}'
```

**Esperado:** 200, `estado: ATENDIDO`, prognóstico preenchido.

### 4.5 Tentar quebrar o estado terminal → 409 (**passo mais importante**)

```powershell
Req POST "/pacientes/3/finalizar" '{"prognostico":"tentando sobrescrever"}'
```

**Esperado:** **409** — "Paciente ja esta ATENDIDO. Nao ha transicao possivel."

**Fale (decore):** "`ATENDIDO` é estado terminal. As transições estão **dentro da classe `Paciente`**, então nenhum handler consegue burlar a máquina por esquecimento — no máximo a exceção vira 409."

```powershell
Req GET "/pacientes/3"
```

**Esperado:** `ATENDIDO` com o prognóstico **original preservado**.

---

## 5. Erros e roteamento (1,5 min)

```powershell
Req GET "/pacientes/999"                                   # 404 id inexistente
Req GET "/xyz"                                             # 404 rota inexistente
Req GET "/pacientes"                                       # 405 (só POST)
Req DELETE "/pacientes/1"                                  # 405 + Allow: GET
Req POST "/pacientes" '{"nome":"Sem Sintoma","prioridade":"verde"}'          # 400 campo faltando
Req POST "/pacientes" '{"nome":"X","sintoma":"y","prioridade":"azul"}'       # 400 prioridade
Req POST "/pacientes" '{"nome":123,"sintoma":"y","prioridade":"verde"}'      # 400 tipo
```

**Fale:** "Caminho existe mas método não → 405 com header `Allow`. Caminho não existe → 404. Dado inválido → 400. O handler só **levanta a exceção**; quem converte em status é o router."

---

## 6. Estatísticas (30 s)

```powershell
Req GET "/estatisticas"
```

**Esperado:** total 5 · EM_FILA 3 · EM_ATENDIMENTO 1 · ATENDIDO 1 · vermelho 2 · amarelo 1 · verde 2.

**Fale:** "Contagem por estado, por prioridade e total, percorrendo o `dict` de pacientes."

---

## 7. Bônus multithread (1 min)

Terminal 2: deixe uma conexão **ociosa** aberta.

```powershell
python -c "import socket,time; s=socket.create_connection(('127.0.0.1',8080)); time.sleep(20)"
```

Enquanto ela existe, rode qualquer `Req` no terminal 1: **responde na hora**.

**Fale:** "O `accept` roda em loop e dispara uma thread por conexão; uma conexão lenta ocupa só a própria thread. Dois locks: `_trava_dados` protege fila, IDs e estados; `_trava_log` evita prints misturados. Leitura e escrita ficam **fora** do lock porque são E/S de rede."

---

## 8. Encerramento (20 s)

**Fale:** "Fluxo: o `http_parser` transforma bytes em `Requisicao`; o `router` mapeia método + caminho para o handler; o `repository` mantém o estado em memória com `dict` + `heapq`; o `http_response` monta a resposta HTTP. A máquina de estados é garantida na própria classe `Paciente`."

---

# Perguntas prováveis → resposta de 1 frase

| Pergunta                                        | Resposta                                                                                                          |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| "Como sabe onde acaba o header?"                | Procura a sequência `\r\n\r\n` no buffer acumulado.                                                            |
| "Como lê o body?"                              | Lê **exatamente `Content-Length` bytes** — não usa readLine.                                           |
| "E se não vier `Content-Length`?"            | Body vazio (`content_length = 0`).                                                                              |
| "`Content-Length` conta o quê?"              | Bytes, não caracteres — "João" = 5 bytes.                                                                      |
| "Por que 409 e não 400?"                       | 400 é dado inválido; 409 é conflito com o estado atual do recurso.                                             |
| "Como impede quebrar a máquina?"               | Transições dentro de `Paciente`; handlers só chamam `chamar()`/`finalizar()`.                            |
| "Como a fila mantém FIFO?"                     | Tupla `(peso, id)` no heap: menor id = chegou antes.                                                            |
| "Por que `Connection: close`?"                | Simplificação: uma requisição por conexão, sem keep-alive.                                                   |
| "Dois clientes chamando juntos?"                | O lock `_trava_dados` serializa: um leva o paciente, o outro o seguinte.                                        |
| "Reiniciar perde tudo?"                         | Sim — estado e chaves só em memória (permitido pelo enunciado).                                                |
| "Chamar quem já está EM_ATENDIMENTO dá 409?" | A transição existe em `Paciente.chamar()`, mas `/chamar` não recebe id, então pela API é inalcançável. |
| "Por que a ordem das checagens no finalizar?"   | 404 (existe?) → 409 (estado?) → 400 (body?), para não responder "JSON inválido" a quem nem poderia finalizar. |

---

# Plano B

| Problema                                            | Solução                                                                                                  |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Porta ocupada                                       | `python main.py 9000` e `$h = "http://127.0.0.1:9000"`                                                 |
| Primeira requisição lenta (~2 s)                  | Use `127.0.0.1` em vez de `localhost` (IPv6)                                                           |
| **`curl.exe` com JSON dá "JSON invalido"** | No PowerShell 5 as aspas do JSON são comidas ao chamar `.exe`. **Use `Req` ou o `demo.http`** |
| 401 em tudo                                         | Reiniciou o servidor? Refaça o login (redefine `$auth`)                                                 |
| `Invoke-WebRequest` dá erro de parser            | Falta `-UseBasicParsing` (já está no helper)                                                           |
| Erro sem corpo no catch                             | Use `$_.ErrorDetails.Message` (já está no helper)                                                      |
| Navegador mostra texto cru                          | Confira `Content-Type: text/html` na resposta                                                            |

### Se preferir o `demo.http` (REST Client do VS Code)

| Blocos (na ordem do arquivo)                          | Mostra                                                                          |
| ----------------------------------------------------- | ------------------------------------------------------------------------------- |
| Servidor no ar + Fila vazia                           | sistema vazio (estatísticas + fila)                                            |
| AUTENTICACAO + Chave ERRADA + senha errada + LOGIN    | 401 sem chave, 401 chave errada, 403 senha errada, login (guarda `{{token}}`) |
| 4 cadastros + 4 blocos ERRO                           | cadastros, erros 400 (JSON, prioridade, campo faltando, tipo errado)            |
| FILA ordenada + Consultar 1 + Consultar 999           | fila ordenada, consulta válida, 404                            |
| MAQUINA DE ESTADOS até Consultar Maria                | 409 finalizar EM_FILA, chamar, vermelho furando fila, finalizar, 409 terminal   |
| ESTATISTICAS + Rota inexistente + 3× Método não permitido | estatísticas, 404, 405 (três casos)                                        |
| Roteiro B (login até Chamar 6)                        | **Roteiro B**: FIFO puro com fila limpa (reiniciar o servidor antes)      |
