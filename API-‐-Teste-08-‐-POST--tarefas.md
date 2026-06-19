# API 08 - Criar Tarefa

## Modelagem de Testes

### Testes de API

Foram selecionados dois endpoints para validação:

- Login
- Tarefas

---

## Endpoint de Tarefas

### CT08 - Criar tarefa com dados válidos

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
|---------|-----------|------------|-------------------|------------|
| P1 | Dados válidos | Título, data e horário válidos | Tarefa criada com sucesso | 201 |

---

## Caso de Teste

### CT08 — Partição P1: Criar tarefa com dados válidos

#### Requisição

```json
{
  "titulo": "Consulta médica",
  "data": "2026-07-20",
  "horario": "14:00"
}
```

#### Resultado Esperado

- Tarefa criada com sucesso.
- Identificador da tarefa retornado.
- Status HTTP: **201 Created**

---

# Documentação da API

## Endpoint

```http
POST /api/elderly/{elderlyId}/tasks
```

**URL Exemplo**

```text
http://localhost:3000/api/elderly/{elderlyId}/tasks
```

### Descrição

Responsável pelo cadastro de novas atividades para o idoso no sistema.

---

## Requisição

### Headers

```http
Content-Type: application/json
```

### Body

```json
{
  "name": "Consulta médica",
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

---

## Respostas

### 201 - Tarefa registrada com sucesso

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

---

### 400 - Dados inválidos

```json
{
  "error": "Mensagem de erro"
}
```

---

### 403 - Usuário não é membro da família

```json
{
  "error": "Mensagem de erro"
}
```

---

# Implementação dos Testes no Postman

## Ambiente de Teste

| Configuração | Valor |
|-------------|--------|
| Ferramenta | Postman |
| Método HTTP | POST |
| Content-Type | application/json |
| Endpoint | `/api/elderly/{elderlyId}/tasks` |

---

## Cenário CT08 - Criar tarefa com dados válidos

### Request

```http
POST /api/elderly/{elderlyId}/tasks
```

```json
{
  "name": "Consulta médica",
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

### Validações

- Status Code igual a `201`
- Corpo da resposta contém `id`
- Corpo da resposta contém `name`
- Corpo da resposta contém `status`
- Corpo da resposta contém `createdAt`
- Corpo da resposta contém `taskType`

### Resultado Esperado

```text
201 Created
```

A tarefa deve ser criada e retornar o identificador gerado pelo sistema.