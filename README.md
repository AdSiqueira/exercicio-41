# Exercício 4.1 — API REST de uma aplicação de TODO list (POST/GET/PUT)

**Aluno:** Alexandre Duarte Siqueira
**Disciplina:** IDP-TD 2026
**Framework usado:** FastAPI + Uvicorn

---

## O que esta API faz

API REST que serve de **backend de uma aplicação de TODO list** — gerencia
**tarefas** (`{id, titulo, concluida}`), com armazenamento em memória, rodando em
`http://localhost:8000`. Implementa POST (criar), GET (ler) e
PUT (atualizar), seguindo o contrato da seção 3 do tutorial do Exercício 4.1.

## Estrutura

- [app/main.py](app/main.py) — implementação da API
- [requirements.txt](requirements.txt) — dependências (`fastapi`, `uvicorn`)
- [`.autograde-exercise`](.autograde-exercise) — marcador do autograder (conteúdo: `4.1`)

## Como rodar

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

## Como validar

Com a API rodando (recém-reiniciada, store vazio), em outro terminal dentro do repo:

```bash
autograde validar 4.1
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | liveness — `{"status":"ok"}` |
| POST | `/tarefas` | cria tarefa a partir de `{"titulo": "..."}` |
| GET | `/tarefas/{id}` | lê uma tarefa (404 se não existe) |
| GET | `/tarefas` | lista todas |
| PUT | `/tarefas/{id}` | atualiza `titulo` e `concluida` |

## Decisões de implementação

- **Framework — FastAPI:** valida o corpo das requisições com modelos Pydantic
  (`TarefaIn`, `TarefaUpdate`), serializa as respostas em JSON automaticamente e
  garante que `concluida` seja um booleano de verdade, não uma string. Também
  gera documentação interativa em `/docs`.
- **Store em memória:** um `dict[int, dict]` indexado pelo `id`, mais um contador
  `_proximo_id` que começa em `1` e é incrementado a cada POST. O store zera
  quando o processo reinicia, como o contrato exige.
- **404:** GET e PUT em `/tarefas/{id}` verificam se o `id` existe no store e,
  se não existir, lançam `HTTPException(status_code=404)`.
- **PUT:** exige `titulo` e `concluida` no corpo (uma requisição incompleta recebe
  `422`), substitui os dois campos e devolve a tarefa atualizada.
- **Status codes:** POST responde `201 Created`; as leituras e a atualização
  respondem `200 OK`.
