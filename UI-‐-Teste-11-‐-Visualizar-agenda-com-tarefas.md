# Modelagem

## Tabela de Condições e Regras

| Condição / Regra | UI-11 | UI-12 |
| :--- | :--- | :--- |
| **R1 — Existem tarefas cadastradas** | S | N |
| **Resultado esperado** | Lista exibida | Agenda sem tarefas |

### UI-11 — Visualizar agenda com tarefas

| Item | Valor |
| :--- | :--- |
| **Condição** | Existem tarefas cadastradas |
| **Resultado Esperado** | Lista de tarefas exibida |

### UI-12 — Visualizar agenda sem tarefas

| Item | Valor |
| :--- | :--- |
| **Condição** | Não existem tarefas cadastradas |
| **Resultado Esperado** | Agenda sem tarefas |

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
| **UI-12 — Visualizar agenda sem tarefas** | Agenda sem tarefas | Agenda com tarefas | Reprovado |

---

# Resultados

## Resumo da Execução

### UI-11 — Visualizar agenda com tarefas

* **Resultado esperado:** Lista de tarefas exibida.
* **Resultado obtido:** Lista de tarefas exibida.
* **Status:** Aprovado.

### UI-12 — Visualizar agenda sem tarefas

* **Resultado esperado:** Agenda sem tarefas.
* **Resultado obtido:** Agenda com tarefas.
* **Status:** Reprovado.

---

## Evidências Visuais
<img width="939" height="180" alt="image" src="https://github.com/user-attachments/assets/351851e4-a8d7-49fa-a4b3-63a7ce7106c8" />
<img width="456" height="939" alt="image" src="https://github.com/user-attachments/assets/dbbd7dc0-aaff-4881-b0ce-f899d605789d" />

