# CT-TD-01 — Permissões de exclusão de tarefa por perfil

| Campo | Valor |
|---|---|
| **ID** | CT-TD-01 |
| **Título** | Controle de acesso para exclusão de tarefas conforme perfil |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R17, F7, TF13 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| **Usuário é Administrador** | Sim | Não | Não |
| **Usuário é criador da tarefa** | — | Sim | Não |
| → **Exclusão permitida** | ✅ | ✅ | ❌ |

## Casos de Teste

### Regra 1 — Administrador excluindo tarefa de outro membro
**Resultado Esperado:** Tarefa excluída com sucesso.

### Regra 2 — Criador excluindo a própria tarefa
**Resultado Esperado:** Tarefa excluída com sucesso.

### Regra 3 — Membro comum excluindo tarefa de outro
**Resultado Esperado:** Operação bloqueada, erro de permissão exibido.

**Resultado Obtido:** —

**Status:** P

# CT-TD-02 — Transição automática de status da tarefa

| Campo | Valor |
|---|---|
| **ID** | CT-TD-02 |
| **Título** | Transição automática de status conforme prazo e conclusão |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R14, F5, TF9, TF10 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| **Tarefa concluída pelo responsável** | Sim | Não | Não |
| **Dentro do prazo de tolerância** | — | Sim | Não |
| **Prazo expirado** | — | — | Sim |
| → **Status resultante** | Concluída | Atrasada | Perdida |

## Casos de Teste

### Regra 1 — Concluída no prazo
**Resultado Esperado:** Status alterado para "Concluída".

### Regra 2 — Não concluída dentro da tolerância
**Resultado Esperado:** Status alterado automaticamente para "Atrasada".

### Regra 3 — Prazo expirado sem conclusão
**Resultado Esperado:** Status alterado automaticamente para "Perdida".

**Resultado Obtido:** —

**Status:** P

# CT-TD-03 — Acesso a rotas protegidas conforme autenticação

| Campo | Valor |
|---|---|
| **ID** | CT-TD-03 |
| **Título** | Acesso a rotas protegidas conforme autenticação |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Falha |
| **Referência** | R2, F3, TF5, TF6 |

---

## Tabela de Decisão

| Condição | C1: Autenticado | C2: Token válido | Resultado |
|----------|----------------|------------------|-----------|
| Regra 1 | Sim | Sim | Acesso permitido |
| Regra 2 | Não | Não | Acesso negado |
| Regra 3 | Sim | Não | Acesso negado |

---

## Resultados Esperados

- Regra 1: Acesso liberado
- Regra 2: Redirecionamento/login obrigatório
- Regra 3: Retorno HTTP 401

# CT-TD-04 — Permissões de edição de tarefa por perfil

| Campo | Valor |
|---|---|
| **ID** | CT-TD-04 |
| **Título** | Permissões de edição de tarefa por perfil |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Falha |
| **Referência** | R17, F7, TF14 |

---

## Tabela de Decisão

| Condição | C1: É administrador | C2: É criador da tarefa | Resultado |
|----------|--------------------|-------------------------|-----------|
| Regra 1 | Sim | - | Pode editar |
| Regra 2 | Não | Sim | Pode editar |
| Regra 3 | Não | Não | Não pode editar |

---

## Resultados Esperados

- Regra 1: Edição permitida
- Regra 2: Edição permitida
- Regra 3: Edição bloqueada com mensagem de permissão insuficiente