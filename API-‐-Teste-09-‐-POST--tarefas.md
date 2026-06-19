# CT09 — Criar Tarefa sem Título

## 1. Modelagem

### Partição P2 — Criar tarefa sem título

**Requisição**

```json
{
  "titulo": "",
  "data": "2026-07-20",
  "horario": "14:00"
}
```

**Resultado Esperado**

- Mensagem: `"Título obrigatório."`
- Status HTTP: `400 Bad Request`

---

## 2. Documentação

### API 09 — Criar tarefa sem título

**Endpoint**

```http
POST http://localhost:3000/api/elderly/{elderlyId}/tasks
```

**Descrição**

Responsável por registrar uma nova tarefa para um idoso no sistema.

### Headers

```http
Content-Type: application/json
```

### Body

```json
{
  "name": "",
  "taskTypeId": "cuidabc",
  "frequency": "DAILY",
  "startDate": "2026-07-20T14:00:00.000Z",
  "endDate": "2026-07-20T15:00:00.000Z",
  "assigneeIds": [
    "member-cuid-1"
  ],
  "familyId": "cuid123"
}
```

### Respostas Possíveis

#### 201 — Tarefa registrada com sucesso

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
  "taskTypeId": "string"
}
```

#### 400 — Dados inválidos

```json
{
  "error": "Mensagem de erro"
}
```

#### 403 — Usuário não é membro da família

```json
{
  "error": "Mensagem de erro"
}
```

---

## 3. Implementação de Teste

### Caso de Teste 09 — Criar tarefa sem título

**Método**

```http
POST
```

**URL**

```http
http://localhost:3000/api/elderly/{elderlyId}/tasks
```

**Body**

```json
{
  "name": "",
  "taskTypeId": "cuidabc",
  "frequency": "DAILY",
  "startDate": "2026-07-20T14:00:00.000Z",
  "endDate": "2026-07-20T15:00:00.000Z",
  "assigneeIds": [
    "member-cuid-1"
  ],
  "familyId": "cuid123"
}
```

### Script de Validação (Postman)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

### Resultado Esperado

```http
HTTP 400 Bad Request
```

---

## 4. Relatório

### Resultado da Execução

| Item | Resultado |
|--------|--------|
| Resultado Esperado | 400 — Título inválido |
| Resultado Obtido | 401 — Token inválido ou expirado |
| Status | Reprovado |

### Evidência

```json
{
  "error": "Token inválido ou expirado"
}
```

### Análise

A validação do campo obrigatório `name` não foi executada, pois a requisição foi interrompida durante a etapa de autenticação. O retorno HTTP 401 indica falha de autorização devido a token inválido ou expirado.