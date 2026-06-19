# Testes de Interface

Dois endpoints escolhidos: login e tarefas

## Tela de Login

### Técnica Utilizada: Tabela de Decisão

**Tabela de decisão**

| Condição / Regra | UI-01 | UI-02 | UI-03 | UI-04 | UI-05 |
|------------------|-------|-------|-------|-------|-------|
| R1 — Email preenchido | S | N | S | S | S |
| R2 — Email válido | S | S | N | S | S |
| R3 — Senha preenchida | S | S | S | N | S |
| R4 — Credenciais válidas | S | S | S | S | N |
| **Resultado esperado** | Login realizado | Email obrigatório | Email inválido | Senha obrigatória | Credenciais inválidas |

---

### Casos de Teste Derivados

#### UI-03 — Login com email inválido

| Campo | Valor |
|-------|-------|
| Email | usuarioemail.com |
| Senha | 12345678 |

**Resultado esperado:** Mensagem "Email inválido."

---

# Implementação

### Resultados da execução

#### Ambientes de testes

| Item | Valor |
|------|-------|
| Ferramenta | Swift |
| Biblioteca | XCUITest |
| Navegador | Simulador Xcode |
| Ambiente | Xcode |
| Data de execução | 15/06/2026 |

---

# Resultados

<img width="939" height="284" alt="WhatsApp Image 2026-06-19 at 00 49 23" src="https://github.com/user-attachments/assets/cf10af2b-9a96-44e9-9cc0-f35df0467c47" />

<img width="453" height="939" alt="WhatsApp Image 2026-06-19 at 00 49 28" src="https://github.com/user-attachments/assets/89683097-9e7c-4e8c-bebd-674578e0fd4e" />
