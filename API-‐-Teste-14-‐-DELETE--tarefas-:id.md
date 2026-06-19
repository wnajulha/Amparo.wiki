---

# Modelagem

## Tabela de Partição

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
| --- | --- | --- | --- | --- |
| **P7** | Exclusão válida | Remoção de uma tarefa existente | Tarefa excluída com sucesso | 200 ou 204 |

## Caso de Teste

### CT14 — Deletar tarefa existente

**Endpoint:** `DELETE /tarefas/{id}`

**Requisição:**

```http
DELETE /tarefas/1
```

**Resultado esperado:**

* Tarefa removida com sucesso.
* Registro não encontrado em consultas posteriores.
* **Status HTTP:** 200 OK

ou

* **Status HTTP:** 204 No Content

---

# Documentação

## API 14 - Excluir tarefa

* **Endpoint:** `http://localhost:3000/api/elderly/{elderlyId}/tasks/{id}`
* **Descrição:** Responsável pela exclusão de tarefas.

### Requisição

* **Headers:**
  * `Content-Type: application/json`

* **Body:**

Não necessário.

### Respostas

**204 No Content — Atividade deletada**

```text
Atividade deletada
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

# Implementação dos Testes no Postman — API 14 (Excluir tarefa)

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

## 2. Caso de Teste 14 — Deletar tarefa existente

* **Método:** `DELETE`
* **URL:** `http://localhost:3000/api/elderly/{elderlyId}/tasks/{taskId}`

**Body:**

Não aplicável.

**Tests (Scripts):**

```javascript
pm.test("Status code deve ser 200 ou 204", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 204]);
});
```

**Resultado esperado:**

* Status `200` ou `204`
* Tarefa removida com sucesso
* Registro não localizado em consultas posteriores

---

# Relatório

## Ambiente de Testes

* **Endpoint testado:** `DELETE /elderly/{elderlyId}/tasks/{taskId}`
* **Ferramenta:** Postman
* **Ambiente:** Local (localhost)
* **Base URL:** `http://localhost:3000`
* **Data de execução:** 19/06/2026

## Casos de Teste e Evidências

### CT14 — Deletar tarefa existente

* **Resultado esperado:** 200 ou 204 — Tarefa removida com sucesso
* **Resultado obtido:** 204 — Tarefa removida com sucesso
* **Status:** Aprovado

**Evidência:**

```text
No Content
```

---