# CT-PE-01 — Cadastro de usuário com e-mail válido

| Campo | Valor |
|---|---|
| **ID** | CT-PE-01 |
| **Título** | Cadastro de usuário com e-mail válido |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Referência** | R1, T1 |

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|---|---|---|
| CE1 | Válida | E-mail com formato correto (ex: usuario@email.com) |
| CE2 | Inválida | E-mail sem @ (ex: usuarioemail.com) |
| CE3 | Inválida | E-mail sem domínio (ex: usuario@) |

---

## Caso de Teste — CE1 (válida)

**Pré-condições:** Usuário na tela de cadastro, sem conta prévia com o e-mail informado.

**Entradas:**
- Nome: "João Silva"
- E-mail: "joao@email.com"
- Senha: "Senha@123"

**Passos:**
1. Acessar a tela de cadastro
2. Preencher nome, e-mail válido e senha
3. Confirmar cadastro

**Resultado Esperado:** Conta criada com sucesso e usuário redirecionado para a tela inicial.

**Resultado Obtido:** —

**Status:** P

---

## Caso de Teste — CE2 (inválida)

**Pré-condições:** Usuário na tela de cadastro.

**Entradas:**
- Nome: "João Silva"
- E-mail: "joaoemail.com"
- Senha: "Senha@123"

**Passos:**
1. Acessar a tela de cadastro
2. Preencher e-mail sem @
3. Tentar confirmar cadastro

**Resultado Esperado:** Sistema bloqueia o cadastro e exibe mensagem de erro indicando formato de e-mail inválido.

**Resultado Obtido:** —

**Status:** P

# CT-PE-02 — Cadastro de usuário com e-mail já existente

| Campo | Valor |
|---|---|
| **ID** | CT-PE-02 |
| **Título** | Cadastro de usuário com e-mail já existente |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Referência** | R1, T2 |

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|---|---|---|
| CE1 | Válida | E-mail ainda não cadastrado no sistema |
| CE2 | Inválida | E-mail já existente no sistema |

---

## Caso de Teste — CE2 (inválida)

**Pré-condições:** Já existe uma conta cadastrada com o e-mail "joao@email.com".

**Entradas:**
- Nome: "João Silva"
- E-mail: "joao@email.com"
- Senha: "Senha@123"

**Passos:**
1. Acessar a tela de cadastro
2. Preencher todos os campos com o e-mail já existente
3. Confirmar cadastro

**Resultado Esperado:** Sistema bloqueia o cadastro e exibe mensagem informando que o e-mail já está em uso.

**Resultado Obtido:** —

**Status:** P
