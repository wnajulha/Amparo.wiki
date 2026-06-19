# Modelagem

## Tabela de Condições e Regras

| Condição / Regra | UI-13 | UI-14 |
| :--- | :--- | :--- |
| **R1 — Acionar edição** | S | N |
| **R2 — Confirmar exclusão** | N | S |
| **Resultado esperado** | Tela de edição exibida | Tarefa removida |

### UI-13 — Editar tarefa existente

| Campo | Valor |
| :--- | :--- |
| **Ação** | Clicar no botão Editar |
| **Resultado Esperado** | Tela de edição exibida |

### UI-14 — Excluir tarefa existente

| Campo | Valor |
| :--- | :--- |
| **Ação** | Confirmar exclusão da tarefa |
| **Resultado Esperado** | Tarefa removida da agenda |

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
| **UI-13 — Editar tarefa existente** | Clicar no botão editar tarefa | Clicar no botão editar tarefa | Aprovado |
| **UI-14 — Excluir tarefa existente** | Excluir tarefa | Excluir tarefa | Aprovado |

---

# Resultados

## Resumo da Execução

### UI-13 — Editar tarefa existente

* **Resultado esperado:** Tela de edição exibida após clicar em Editar.
* **Resultado obtido:** Tela de edição exibida corretamente.
* **Status:** Aprovado.

### UI-14 — Excluir tarefa existente

* **Resultado esperado:** Tarefa removida da agenda.
* **Resultado obtido:** Tarefa removida da agenda.
* **Status:** Aprovado.

---

## Evidências Visuais

<img width="939" height="341" alt="image" src="https://github.com/user-attachments/assets/72f5fb10-1003-44f7-9f89-6a206d6cab57" />

<img width="447" height="938" alt="image" src="https://github.com/user-attachments/assets/cb07b803-f105-4637-a212-4018ff591f67" />

<img width="464" height="938" alt="image" src="https://github.com/user-attachments/assets/d779d29b-8ab1-4dae-a0f8-a85c89426183" />

---