# API 08 - Criar Tarefa

# Modelagem de Testes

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

# Relatório / Resultado de Teste de API

## Endpoint testado
**POST** `/cadastro`

---

## Ambiente de testes

- Ferramenta: Insomnia  
- Ambiente: Local (localhost)  
- Base URL: http://localhost:3000/  
- Data de execução: 15/06/2026  

---

## Casos de Teste e Evidências

### CT08 — Criar tarefa com dados válidos

- **Resultado esperado:** 201 — Atividade criada com sucesso  
- **Resultado obtido:** 201 — Atividade criada com sucesso  
- **Status:** Aprovado  

---

## Evidência

```json
{
  "id": "cmqk9qc2w0005d5ctqxp3l57a",
  "name": "Tomar remédio",
  "frequency": "DAILY",
  "startDate": "2026-07-01T08:00:00.000Z",
  "endDate": "2026-12-31T08:00:00.000Z",
  "completedAt": null,
  "createdAt": "2026-06-19T01:46:59.624Z",
  "elderlyId": "cmqk6e5ss000lx2mge3w81jw4",
  "taskTypeId": "MEDICATION",
  "creatorId": "73ca8d9c-e9da-4a18-8546-b453c3c38379",
  "familyMemberCreatorId": "cmqk6dn8n000jx2mgqqs21yk2",
  "taskType": {
    "id": "MEDICATION",
    "name": "Administração de Medicamentos",
    "baseType": "MEDICATION",
    "isDefault": true
  },
  "assignments": [
    {
      "id": "cmqk9qc2w0007d5ctkpzbwesd",
      "assignedAt": "2026-06-19T01:46:59.624Z",
      "taskId": "cmqk9qc2w0005d5ctqxp3l57a",
      "memberId": "cmqk50kbk00028et1ahpwfnkg",
      "userId": "73ca8d9c-e9da-4a18-8546-b453c3c38379",
      "member": {
        "id": "cmqk50kbk00028et1ahpwfnkg",
        "role": "ADMIN",
        "joinedAt": "2026-06-18T23:34:58.782Z",
        "userId": "893efc8f-e206-4fd9-aef4-8e62f1846868",
        "familyId": "cmqk50kbi00008et199xmbpsv",
        "user": {
          "id": "893efc8f-e206-4fd9-aef4-8e62f1846868",
          "email": "testeapi@gmail.com",
          "name": "Filipi",
          "createdAt": "2026-06-18T23:06:23.312Z"
        }
      }
    }
  ],
  "status": "PENDING"
}