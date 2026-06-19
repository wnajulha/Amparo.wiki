# Modelagem

## Tabela de Condições e Regras

| Condição / Regra | UI-01 | UI-02 | UI-03 | UI-04 | UI-05 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 — Email preenchido** | S | N | S | S | S |
| **R2 — Email válido** | S | S | N | S | S |
| **R3 — Senha preenchida** | S | S | S | N | S |
| **R4 — Credenciais válidas** | S | S | S | S | N |
| **Resultado esperado** | Login realizado | Email obrigatório | Email inválido | Senha obrigatória | Credenciais inválidas |

### UI-01 — Login com credenciais válidas

| Campo | Valor |
| :--- | :--- |
| **Email** | usuario@email.com |
| **Senha** | 12345678 |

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
| **UI-01 — Login com credenciais válidas** | Login realizado com sucesso | Login realizado com sucesso | Aprovado |
| **UI-02 — Login com email vazio** | Email obrigatório | Email obrigatório | Aprovado |
| **UI-03 — Login com email inválido** | Email inválido | Email inválido | Aprovado |
| **UI-04 — Login com senha vazia** | Senha obrigatória | Senha obrigatória | Aprovado |
| **UI-05 — Login com credenciais inválidas** | Credenciais inválidas | Credenciais inválidas | Aprovado |

---

# Resultados

## Evidências Visuais

![Evidência 1](https://github.com/user-attachments/assets/47fef326-fae8-4cba-bf57-cd43b99b8f9e)

![Evidência 2](https://github.com/user-attachments/assets/bf765067-4b8c-4a1d-9b6e-cc9a79e0ccde)

![Evidência 3](https://github.com/user-attachments/assets/776213df-5892-4d32-8516-b5f73b8714b2)