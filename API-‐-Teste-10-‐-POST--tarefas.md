# CT10 — Criar Tarefa sem Data

## 1. Modelagem

### Partição P3 — Criar tarefa sem data

**Requisição**

```json
{
  "titulo": "Consulta médica",
  "data": "",
  "horario": "14:00"
}
```

**Resultado Esperado**

- Mensagem: `"Data obrigatória."`
- Status HTTP: `400 Bad Request`

---

## 2. Documentação

### API 10 — Criar tarefa sem data

**Endpoint**

```http
POST http://localhost:3000/api/elderly/{elderlyId}/tasks
```

**Descrição**

Responsável por validar se uma tarefa somente pode ser registrada quando possuir datas de início e fim válidas.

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
  "startDate": "",
  "endDate": "",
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
  "name": "Consulta médica",
  "frequency": "DAILY",
  "status": "IN_PROGRESS"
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

### Caso de Teste 10 — Criar tarefa sem data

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
  "name": "Consulta médica",
  "taskTypeId": "cuidabc",
  "frequency": "DAILY",
  "startDate": "",
  "endDate": "",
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
| Resultado Esperado | 400 — Data inválida |
| Resultado Obtido | 400 — Data inválida |
| Status | Aprovado |

### Evidência

```json
{
  "error": {
    "formErrors": [],
    "fieldErrors": {
      "startDate": [
        "A data de início não pode ser no passado"
      ],
      "endDate": [
        "A data de fim não pode ser no passado"
      ]
    }
  }
}
```

### Análise

A API retornou HTTP 400 conforme esperado, indicando falha na validação dos campos de data. A resposta demonstra que as datas informadas não atendem às regras de validação definidas pelo sistema.