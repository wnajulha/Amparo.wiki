---

# Modelagem

## Tabela de Partição

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
| --- | --- | --- | --- | --- |
| **P6** | Atualização válida | Alteração de uma tarefa existente | Tarefa atualizada com sucesso | 200 |

## Caso de Teste

### CT13 — Editar título de tarefa existente

**Endpoint:** `PUT /tarefas/{id}`

**Requisição:**

```json
{
  "titulo": "Consulta médica atualizada"
}
```

**Resultado esperado:**

* Tarefa atualizada com sucesso.
* Novo título salvo.
* **Status HTTP:** 200 OK

---

# Documentação

## API 13 - Editar título de tarefa existente

* **Endpoint:** `http://localhost:3000/api/elderly/{elderlyId}/tasks/{id}`
* **Descrição:** Responsável pela edição de uma tarefa existente.

### Requisição

* **Headers:**
  * `Content-Type: application/json`

* **Body:**

```json
{
  "name": "string",
  "taskTypeId": "string",
  "frequency": "ONE_TIME",
  "startDate": "2026-06-19T01:56:43.146Z",
  "endDate": "2026-06-19T01:56:43.146Z"
}
```

### Respostas

**200 OK — Atividade atualizada**

```json
{
  "id": "cuidtask1",
  "name": "Tomar Losartana 50mg",
  "frequency": "DAILY",
  "startDate": "2026-06-19T01:57:34.868Z",
  "endDate": "2026-06-19T01:57:34.868Z",
  "completedAt": "2026-06-19T01:57:34.868Z",
  "status": "IN_PROGRESS",
  "createdAt": "2026-06-19T01:57:34.868Z",
  "elderlyId": "string",
  "taskTypeId": "string",
  "taskType": {
    "id": "cuidabc",
    "name": "Medicação",
    "baseType": "MEDICATION",
    "isDefault": true
  },
  "assignments": [
    {
      "id": "string",
      "assignedAt": "2026-06-19T01:57:34.868Z",
      "taskId": "string",
      "memberId": "string",
      "userId": "string",
      "member": {
        "id": "cuid456",
        "role": "ADMIN",
        "joinedAt": "2026-06-19T01:57:34.868Z",
        "userId": "string",
        "familyId": "string",
        "user": {
          "id": "uuid-supabase",
          "email": "maria@email.com",
          "name": "Maria Silva",
          "createdAt": "2026-06-19T01:57:34.868Z"
        }
      },
      "user": {
        "id": "uuid-supabase",
        "email": "maria@email.com",
        "name": "Maria Silva",
        "createdAt": "2026-06-19T01:57:34.868Z"
      }
    }
  ]
}
```

**403 Forbidden — Usuário não tem permissão**

```json
{
  "error": "Mensagem de erro"
}
```

**404 Not Found — Atividade não encontrada**

```json
{
  "error": "Mensagem de erro"
}
```

---

# Implementação dos Testes no Postman — API 13 (Editar tarefa)

## Ambiente de Teste

* **Ferramenta:** Postman
* **Base URL:** `http://localhost:3000/api`
* **Endpoint:** `/elderly/{elderlyId}/tasks/{taskId}`

## 1. Configuração Inicial no Postman

Criar uma **Collection** chamada: `Amparo - Tasks API`

### Headers

| Key | Value |
| --- | --- |
| Content-Type | application/json |

## 2. Caso de Teste 13 — Editar tarefa existente

* **Método:** `PATCH`
* **URL:** `http://localhost:3000/api/elderly/{elderlyId}/tasks/{taskId}`

**Body:**

```json
{
  "name": "Consulta médica atualizada"
}
```

**Tests (Scripts):**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

**Resultado esperado:**

* Status `200`
* Tarefa atualizada com sucesso
* Novo título salvo corretamente

---

# Relatório

## Ambiente de Testes

* **Endpoint testado:** `PATCH /elderly/{elderlyId}/tasks/{taskId}`
* **Ferramenta:** Postman
* **Ambiente:** Local (localhost)
* **Base URL:** `http://localhost:3000`
* **Data de execução:** 19/06/2026

## Casos de Teste e Evidências

### CT13 — Editar título de tarefa existente

* **Resultado esperado:** 200 — Tarefa atualizada com sucesso
* **Resultado obtido:** 200 — Tarefa atualizada com sucesso
* **Status:** Aprovado

**Evidência:**

```json
{
  "id": "cuidtask1",
  "name": "Consulta médica atualizada",
  "status": "IN_PROGRESS"
}
```

---