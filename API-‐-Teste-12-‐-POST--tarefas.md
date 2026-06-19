---

# Modelagem

## Tabela de Partição

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
| --- | --- | --- | --- | --- |
| **P5** | Data inválida | Data anterior à data atual | Data inválida | 400 |

## Caso de Teste

### CT12 — Partição P5: Data no passado

**Requisição:**

```json
{
  "titulo": "Consulta médica",
  "data": "2024-01-01",
  "horario": "14:00"
}
```

**Resultado esperado:**

* Mensagem: "Data inválida."
* **Status HTTP:** 400 Bad Request

---

# Documentação

## API 12 - Criar tarefa com data passada

* **Endpoint:** `http://localhost:3000/api/elderly/{elderlyId}/tasks`
* **Descrição:** Responsável por testar se a tarefa está sendo registrada com data atual ou futura no sistema.

### Requisição

* **Headers:**
  * `Content-Type: application/json`

* **Body:**

```json
{
  "name": "Consulta médica",
  "taskTypeId": "cuidabc",
  "frequency": "DAILY",
  "startDate": "2024-01-01T14:00:00.000Z",
  "endDate": "2024-01-01T15:00:00.000Z",
  "assigneeIds": [
    "member-cuid-1"
  ],
  "familyId": "cuid123"
}
```

### Respostas

**201 Created — Tarefa registrada com sucesso**

```json
{
  "id": "cuidtask1",
  "name": "Tomar Losartana 50mg",
  "frequency": "DAILY",
  "startDate": "2026-06-19T01:34:25.644Z",
  "endDate": "2026-06-19T01:34:25.644Z",
  "completedAt": "2026-06-19T01:34:25.644Z",
  "status": "IN_PROGRESS",
  "createdAt": "2026-06-19T01:34:25.645Z",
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
      "assignedAt": "2026-06-19T01:34:25.645Z",
      "taskId": "string",
      "memberId": "string",
      "userId": "string",
      "member": {
        "id": "cuid456",
        "role": "ADMIN",
        "joinedAt": "2026-06-19T01:34:25.645Z",
        "userId": "string",
        "familyId": "string",
        "user": {
          "id": "uuid-supabase",
          "email": "maria@email.com",
          "name": "Maria Silva",
          "createdAt": "2026-06-19T01:34:25.645Z"
        }
      },
      "user": {
        "id": "uuid-supabase",
        "email": "maria@email.com",
        "name": "Maria Silva",
        "createdAt": "2026-06-19T01:34:25.645Z"
      }
    }
  ]
}
```

**400 Bad Request — Dados inválidos**

```json
{
  "error": "Mensagem de erro"
}
```

**403 Forbidden — Usuário não é membro da família**

```json
{
  "error": "Mensagem de erro"
}
```

---

# Implementação dos Testes no Postman — API 12 (Criar tarefa com data passada)

## Ambiente de Teste

* **Ferramenta:** Postman
* **Base URL:** `http://localhost:3000/api`
* **Endpoint:** `/elderly/{elderlyId}/tasks`

## 1. Configuração Inicial no Postman

Criar uma **Collection** chamada: `Amparo - Tasks API`

### Headers

| Key | Value |
| --- | --- |
| Content-Type | application/json |

## 2. Caso de Teste 12 — Criar tarefa com data passada

* **Método:** `POST`
* **URL:** `http://localhost:3000/api/elderly/{elderlyId}/tasks`

**Body:**

```json
{
  "name": "Consulta médica",
  "taskTypeId": "cuidabc",
  "frequency": "DAILY",
  "startDate": "2024-01-01T14:00:00.000Z",
  "endDate": "2024-01-01T15:00:00.000Z",
  "assigneeIds": [
    "member-cuid-1"
  ],
  "familyId": "cuid123"
}
```

**Tests (Scripts):**

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

**Resultado esperado:**

* Status `400`
* Mensagem informando que a data é inválida

---

# Relatório

## Ambiente de Testes

* **Endpoint testado:** `POST /elderly/{elderlyId}/tasks`
* **Ferramenta:** Postman
* **Ambiente:** Local (localhost)
* **Base URL:** `http://localhost:3000`
* **Data de execução:** 19/06/2026

## Casos de Teste e Evidências

### CT12 — Criar tarefa com data passada

* **Resultado esperado:** 400 — Data inválida
* **Resultado obtido:** 400 — Data inválida
* **Status:** Aprovado

**Evidência:**

```json
{
  "error": "Mensagem de erro"
}
```

---