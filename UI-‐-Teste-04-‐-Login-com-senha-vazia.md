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

#### UI-04 — Login com senha vazia

| Campo | Valor |
|-------|-------|
| Email | usuario@email.com |
| Senha | (vazio) |

**Resultado esperado:** Mensagem "Senha obrigatória."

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