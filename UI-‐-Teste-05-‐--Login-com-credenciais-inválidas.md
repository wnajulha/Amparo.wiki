# Testes de Interface

Dois endpoints escolhidos: login e tarefas

---

## Tela de Login

### Técnica Utilizada: Tabela de Decisão

#### Tabela de Decisão

| Condição / Regra | UI-01 | UI-02 | UI-03 | UI-04 | UI-05 |
|------------------|-------|-------|-------|-------|-------|
| R1 — Email preenchido | S | N | S | S | S |
| R2 — Email válido | S | S | N | S | S |
| R3 — Senha preenchida | S | S | S | N | S |
| R4 — Credenciais válidas | S | S | S | S | N |
| **Resultado esperado** | Login realizado | Email obrigatório | Email inválido | Senha obrigatória | Credenciais inválidas |

---

### Casos de Teste Derivados

#### UI-05 — Login com credenciais inválidas

| Campo | Valor |
|-------|-------|
| Email | usuario@email.com |
| Senha | senhaerrada |

**Resultado esperado:** Mensagem `"Credenciais inválidas."`

---

## Implementação

### Resultados da Execução

#### Ambientes de Teste

| Item | Valor |
|------|-------|
| Ferramenta | Swift |
| Biblioteca | XCUITest |
| Navegador | Simulador Xcode |
| Ambiente | Xcode |
| Data de execução | 15/06/2026 |

<img width="939" height="283" alt="image" src="https://github.com/user-attachments/assets/6c4a8c60-ecce-4bff-8fef-f23b5a48a05c" />
<img width="444" height="939" alt="image" src="https://github.com/user-attachments/assets/a10461b1-117b-4d90-b156-413554fb2daa" />
