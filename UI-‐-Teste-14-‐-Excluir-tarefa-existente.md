# Modelagem

## Tabela de Condições e Regras

| Condição / Regra | UI-14 |
| :--- | :--- |
| **R1 — Tarefa existente** | S |
| **R2 — Usuário possui permissão para excluir** | S |
| **Resultado esperado** | Tarefa excluída com sucesso |

### UI-14 — Deletar tarefa existente

| Campo | Valor |
| :--- | :--- |
| **Método** | DELETE |
| **Endpoint** | /elderly/{elderlyId}/tasks/{taskId} |
| **Tarefa existente** | Sim |
| **Permissão de exclusão** | Sim |

---

# Implementação

## Ambiente de Teste

* **Ferramenta:** Postman
* **Biblioteca:** Newman
* **Ambiente:** Localhost
* **Base URL:** `http://localhost:3000/api`
* **Data de execução:** 19/06/2026

### Evidências dos casos de teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **UI-14 — Deletar tarefa existente** | Tarefa removida com sucesso (Status 200 ou 204) | Tarefa removida com sucesso (Status 204) | Aprovado |

---

# Resultados

## Evidências Visuais

### UI-14 — Deletar tarefa existente

* **Resultado esperado:** Tarefa removida com sucesso.
* **Resultado obtido:** Tarefa removida com sucesso.
* **Status:** Aprovado.

### Evidência da Resposta

```text
HTTP/1.1 204 No Content
```

### Evidência da Validação

```javascript
pm.test("Status code deve ser 200 ou 204", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 204]);
});
```

### Evidências Visuais

<img width="939" height="250" alt="image" src="https://github.com/user-attachments/assets/992634ea-a411-40f5-8359-babf5953757f" />

<img width="444" height="939" alt="image" src="https://github.com/user-attachments/assets/1ef6ec63-c8f4-4b8f-bd51-787281b93536" />

<img width="447" height="938" alt="image" src="https://github.com/user-attachments/assets/0871d351-16ef-4f30-93c7-e1466b13b2b8" />


---