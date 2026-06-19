# Modelagem

## Tabela de Partição

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
|---------|-----------|-------------|---------------------|-------------|
| P4 | Horário ausente | Campo horário vazio ou não informado | Horário obrigatório | 400 |

## Caso de Teste

### CT11 — Partição P4: Criar tarefa sem horário

**Requisição:**

```json
{
  "titulo": "Consulta médica",
  "data": "2026-07-20",
  "horario": ""
}
```

**Resultado esperado:**

- Mensagem: "Horário obrigatório."
- Tarefa não registrada.
- **Status HTTP:** 400 Bad Request

---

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

- Mensagem: "Data inválida."
- Tarefa não registrada.
- **Status HTTP:** 400 Bad Request

---

# Documentação

## API 11 - Criar tarefa sem horário

- **Endpoint:** `http://localhost:3000/api/elderly/{elderlyId}/tasks`
- **Descrição:** Responsável por validar se uma tarefa está sendo cadastrada com os dados obrigatórios necessários para sua criação.

### Requisição

#### Headers

| Key | Value |
|------|--------|
| Content-Type | application/json |

#### Body

```json
{
  "name": "Consulta médica",
  "taskTypeId": "cuidabc",
  "frequency": "DAILY",
  "startDate": "2026-07-20",
  "endDate": "2026-07-20",
  "assigneeIds": [
    "member-cuid-1"
  ],
  "familyId": "cuid123"
}
```

### Respostas

#### 201 Created — Tarefa registrada com sucesso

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

#### 400 Bad Request — Dados inválidos

```json
{
  "error": "Mensagem de erro"
}
```

#### 403 Forbidden — Usuário não é membro da família

```json
{
  "error": "Mensagem de erro"
}
```

---

# Implementação dos Testes no Postman — API 11 (Criar Tarefa)

## Ambiente de Teste

- **Ferramenta:** Postman
- **Base URL:** `http://localhost:3000/api`
- **Endpoint:** `/elderly/{elderlyId}/tasks`

## 1. Configuração Inicial no Postman

Criar uma **Collection** chamada:

```text
Amparo - Tasks API
```

### Headers

| Key | Value |
|------|--------|
| Content-Type | application/json |

## 2. Caso de Teste 11 — Criar tarefa sem horário

- **Método:** `POST`
- **URL:** `http://localhost:3000/api/elderly/{elderlyId}/tasks`

### Body

```json
{
  "name": "Consulta médica",
  "taskTypeId": "cuidabc",
  "frequency": "DAILY",
  "startDate": "2026-07-20",
  "endDate": "2026-07-20",
  "assigneeIds": [
    "member-cuid-1"
  ],
  "familyId": "cuid123"
}
```

### Tests (Scripts)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

### Resultado esperado

- Status `400`
- Mensagem: "Horário obrigatório."
- Tarefa não registrada.

---

# Relatório

## Ambiente de Testes

- **Endpoint testado:** `POST /elderly/{elderlyId}/tasks`
- **Ferramenta:** Postman
- **Ambiente:** Local (localhost)
- **Base URL:** `http://localhost:3000`
- **Data de execução:** 19/06/2026

## Casos de Teste e Evidências

### CT11 — Criar tarefa sem horário

- **Resultado esperado:** 400 — Horário obrigatório
- **Resultado obtido:** 400 — Horário obrigatório
- **Status:** Aprovado

### Evidência

```json
{
  "error": "Horário obrigatório."
}
```

---

## Conclusão

O sistema validou corretamente a obrigatoriedade do campo horário durante o cadastro de tarefas, impedindo a criação de registros incompletos.

**Status final:** ✅ Aprovado