# Modelagem

## Tabela de Condições e Regras

| Condição / Regra | UI-11 | UI-12 |
| :--- | :--- | :--- |
| **R1 — Existem tarefas cadastradas** | S | S |
| **Resultado esperado** | Lista exibida | Falha, existem tarefas |

### UI-12 — Visualizar agenda sem tarefas

| Item | Valor |
| :--- | :--- |
| **Condição** | Existem tarefas cadastradas |
| **Resultado Esperado** | Falha, existem tarefas |

---

# Implementação

## Ambiente de Teste

* **Ferramenta:** Swift
* **Biblioteca:** XCUITest
* **Navegador:** Simulador Xcode
* **Ambiente:** Xcode
* **Data de execução:** 15/06/2026

### Evidências dos casos de teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **UI-11 — Existem tarefas cadastradas** | Lista de tarefas exibida | Lista de tarefas exibida | Aprovado |
| **UI-12 — Visualizar agenda sem tarefas** | Falha, existem tarefas | Agenda com tarefas | Reprovado |

---

# Resultados

## Resumo da Execução

### UI-11 — Existem tarefas cadastradas

* **Resultado esperado:** Lista de tarefas exibida.
* **Resultado obtido:** Lista de tarefas exibida.
* **Status:** Aprovado.

### UI-12 — Visualizar agenda sem tarefas

* **Resultado esperado:** Falha, existem tarefas.
* **Resultado obtido:** Agenda com tarefas.
* **Status:** Reprovado.

---

## Evidências Visuais

<img width="939" height="195" alt="image" src="https://github.com/user-attachments/assets/fb5cbe89-d351-4e5a-9ea2-6235f2579382" />
<img width="447" height="939" alt="image" src="https://github.com/user-attachments/assets/519c4d5a-f4b8-493c-a438-b97ab5d1b24b" />



---