# Exercício 4.1 — API REST de TODO list

API REST mínima (FastAPI) que gerencia **tarefas** em memória, com os verbos POST, GET e PUT.

## Como rodar

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

A API fica em `http://localhost:8000` (documentação interativa em `/docs`).
O armazenamento é em memória: **reiniciar a API zera as tarefas**.

## Contrato

Recurso `tarefa`: `{ "id": 1, "titulo": "estudar APIs", "concluida": false }`

| Método | Rota            | Corpo                                      | Resposta |
|--------|-----------------|--------------------------------------------|----------|
| GET    | `/health`       | —                                          | `200` `{"status":"ok"}` |
| POST   | `/tarefas`      | `{"titulo": "<str>"}`                      | `201` tarefa criada (`concluida:false`) |
| GET    | `/tarefas`      | —                                          | `200` lista de tarefas |
| GET    | `/tarefas/{id}` | —                                          | `200` tarefa; `404` se não existe |
| PUT    | `/tarefas/{id}` | `{"titulo": "<str>", "concluida": <bool>}` | `200` tarefa atualizada; `404` se não existe |

O `id` autoincrementa a partir de `1`.

## Exemplos

```bash
curl -s http://localhost:8000/health
curl -s -X POST http://localhost:8000/tarefas -H "Content-Type: application/json" -d '{"titulo":"estudar APIs"}'
curl -s http://localhost:8000/tarefas/1
curl -s -X PUT http://localhost:8000/tarefas/1 -H "Content-Type: application/json" -d '{"titulo":"estudar APIs REST","concluida":true}'
```

## Validação

Com a API recém-iniciada, em outro terminal:

```bash
autograde validar 4.1
```
