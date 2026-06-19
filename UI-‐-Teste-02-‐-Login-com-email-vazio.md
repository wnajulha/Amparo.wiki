# Documentação de Testes UI - Amparo

---

## 1. Modelagem

### Tabela de Condições e Regras

| Condição / Regra | UI-01 | UI-02 | UI-03 | UI-04 | UI-05 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 — Email preenchido** | S | N | S | S | S |
| **R2 — Email válido** | S | S | N | S | S |
| **R3 — Senha preenchida** | S | S | S | N | S |
| **R4 — Credenciais válidas** | S | S | S | S | N |
| **Resultado esperado** | Login realizado | Email obrigatório | Email inválido | Senha obrigatória | Credenciais inválidas |

### Caso de Teste em Destaque

**UI-02 — Login com email vazio**

| Campo | Valor |
| :--- | :--- |
| **Email** | *(vazio)* |
| **Senha** | `12345678` |

* **Resultado esperado:** Mensagem "Email obrigatório".

---

## 2. Implementação

### Ambiente de Teste

* **Ferramenta:** Swift
* **Biblioteca:** XCUITest
* **Navegador:** Simulador Xcode
* **Ambiente:** Xcode
* **Data de execução:** 15/06/2026

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **UI-01 — Login com credenciais válidas** | Login realizado com sucesso | Login realizado com sucesso | ✅ Aprovado |
| **UI-02 — Login com email vazio** | Email obrigatório | Email obrigatório | ✅ Aprovado |
| **UI-03 — Login com email inválido** | Email inválido | Email inválido | ✅ Aprovado |
| **UI-04 — Login com senha vazia** | Senha obrigatória | Senha obrigatória | ✅ Aprovado |
| **UI-05 — Login com credenciais inválidas** | Credenciais inválidas | Credenciais inválidas | ✅ Aprovado |

---

## 3. Resultados

### Evidências Visuais

<img width="939" height="219" alt="Resultado de Teste 1" src="https://github.com/user-attachments/assets/f41105be-b8b0-4099-b861-2bed94983163" />
<br><br>
<img width="446" height="939" alt="Resultado de Teste 2" src="https://github.com/user-attachments/assets/afca9535-8f88-42ad-ae1d-d140169e8ad4" />