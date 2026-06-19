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
| **Ação** | Acionar edição da tarefa |
| **Resultado Esperado** | Navegação para a tela de edição |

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

* **Resultado esperado:** Navegação para a tela de edição.
* **Resultado obtido:** Navegação realizada com sucesso após clicar no botão Editar.
* **Status:** Aprovado.

---

## Evidências Visuais

<img width="939" height="250" alt="image" src="https://github.com/user-attachments/assets/07c60781-b5b4-4ed2-b57a-3b1938980e18" />

<img width="444" height="939" alt="image" src="https://github.com/user-attachments/assets/852fc2ca-9ddc-4303-9a8b-33a4b23e87f2" />

---