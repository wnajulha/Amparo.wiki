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

# CT-TD-05 — Geração de recorrência conforme tipo de frequência

| Campo | Valor |
|---|---|
| **ID** | CT-TD-05 |
| **Título** | Geração correta de instâncias conforme frequência configurada |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R9, F4, TF7, TF8 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|---|---|---|---|---|
| **Frequência: Diária** | Sim | Não | Não | Não |
| **Frequência: Semanal** | Não | Sim | Não | Não |
| **Frequência: Mensal** | Não | Não | Sim | Não |
| **Tarefa avulsa** | Não | Não | Não | Sim |
| → **Instâncias geradas** | A cada 1 dia | A cada 7 dias | A cada 30 dias | Apenas 1 |

## Casos de Teste

### Regra 1 — Diária
**Resultado Esperado:** Nova instância gerada a cada 1 dia a partir da data de início.

### Regra 2 — Semanal
**Resultado Esperado:** Nova instância gerada a cada 7 dias.

### Regra 3 — Mensal
**Resultado Esperado:** Nova instância gerada a cada 30 dias.

### Regra 4 — Avulsa
**Resultado Esperado:** Apenas 1 instância gerada, sem repetições.

**Resultado Obtido:** —

**Status:** P

# CT-TD-06 — Notificação conforme status da tarefa

| Campo | Valor |
|---|---|
| **ID** | CT-TD-06 |
| **Título** | Disparo de notificação conforme status e configuração da tarefa |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R15, R16, F2, TF3, TF4 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| **Tarefa ativa e no prazo** | Sim | Não | Não |
| **Notificação habilitada pelo usuário** | Sim | Sim | Não |
| **Horário dentro da preferência** | Sim | — | — |
| → **Notificação disparada** | ✅ | ❌ | ❌ |

## Casos de Teste

### Regra 1 — Tarefa ativa, notificação habilitada e no horário
**Resultado Esperado:** Notificação push enviada corretamente.

### Regra 2 — Tarefa concluída, notificação habilitada
**Resultado Esperado:** Nenhuma notificação enviada.

### Regra 3 — Tarefa ativa, notificação desabilitada
**Resultado Esperado:** Nenhuma notificação enviada.

**Resultado Obtido:** —

**Status:** P


# CT-TD-07 — Controle de acesso à edição de dados do idoso

| Campo | Valor |
|---|---|
| **ID** | CT-TD-07 |
| **Título** | Permissões de edição de dados do idoso por perfil |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Referência** | R6, T13 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 |
|---|---|---|
| **Usuário é Administrador ou responsável** | Sim | Não |
| → **Edição permitida** | ✅ | ❌ |

## Casos de Teste

### Regra 1 — Administrador editando dados do idoso
**Resultado Esperado:** Dados atualizados com sucesso.

### Regra 2 — Membro comum sem permissão editando dados do idoso
**Resultado Esperado:** Operação bloqueada, erro de permissão exibido.

**Resultado Obtido:** —

**Status:** P


# CT-TD-08 — Exportação de documento conforme permissão

| Campo | Valor |
|---|---|
| **ID** | CT-TD-08 |
| **Título** | Exportação de documento conforme permissão do usuário |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R19, F8, TF15 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| **Usuário é membro da família** | Sim | Não | Sim |
| **Documento pertence à família** | Sim | — | Não |
| → **Exportação permitida** | ✅ | ❌ | ❌ |

## Casos de Teste

### Regra 1 — Membro exportando documento da própria família
**Resultado Esperado:** Download iniciado com arquivo íntegro.

### Regra 2 — Usuário não membro tentando exportar
**Resultado Esperado:** HTTP 403, acesso negado.

### Regra 3 — Membro tentando exportar documento de outra família
**Resultado Esperado:** HTTP 403, acesso negado.

**Resultado Obtido:** —

**Status:** P

# CT-TD-09 — Criação de tipo de tarefa conforme perfil

| Campo | Valor |
|---|---|
| **ID** | CT-TD-09 |
| **Título** | Permissão de criação de novos tipos de tarefa por perfil |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Referência** | R10, T22 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 |
|---|---|---|
| **Usuário é Administrador** | Sim | Não |
| → **Criação de novo tipo permitida** | ✅ | ❌ |

## Casos de Teste

### Regra 1 — Administrador criando novo tipo de tarefa
**Resultado Esperado:** Novo tipo criado e disponível para seleção.

### Regra 2 — Membro comum tentando criar novo tipo
**Resultado Esperado:** Operação bloqueada, opção não disponível para o perfil.

**Resultado Obtido:** —

**Status:** P

# CT-TD-09 — Imutabilidade do histórico por perfil e operação

| Campo | Valor |
|---|---|
| **ID** | CT-TD-09 |
| **Título** | Bloqueio de edição/exclusão do histórico para qualquer perfil |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R14, F9, TF16, TF17 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| **Perfil: Administrador** | Sim | Não | Não |
| **Perfil: Membro comum** | Não | Sim | Não |
| **Operação: Editar histórico** | — | — | Sim |
| → **Operação permitida** | ❌ | ❌ | ❌ |

## Casos de Teste

### Regra 1 — Administrador tentando editar histórico
**Resultado Esperado:** Operação bloqueada, histórico imutável.

### Regra 2 — Membro comum tentando editar histórico
**Resultado Esperado:** Operação bloqueada, histórico imutável.

### Regra 3 — Qualquer perfil tentando excluir histórico
**Resultado Esperado:** Operação bloqueada, histórico imutável.

**Resultado Obtido:** —

**Status:** P

# CT-TD-11 — Atribuição de responsável conforme perfil

| Campo | Valor |
|---|---|
| **ID** | CT-TD-11 |
| **Título** | Atribuição de responsável a tarefa conforme perfil do usuário |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Referência** | R13, F6, T25 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| **Usuário é Administrador** | Sim | Não | Não |
| **Usuário se auto-atribui** | — | Sim | Não |
| → **Atribuição permitida** | ✅ | ✅ | ❌ |

## Casos de Teste

### Regra 1 — Administrador atribuindo qualquer membro
**Resultado Esperado:** Responsável atribuído com sucesso.

### Regra 2 — Membro se auto-atribuindo
**Resultado Esperado:** Responsável atribuído com sucesso.

### Regra 3 — Membro atribuindo outro membro sem ser admin
**Resultado Esperado:** Operação bloqueada.

**Resultado Obtido:** —

**Status:** P

# CT-TD-12 — Remoção de responsável conforme perfil

| Campo | Valor |
|---|---|
| **ID** | CT-TD-12 |
| **Título** | Remoção de responsável de tarefa conforme perfil |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Referência** | R13, F6 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| **Usuário é Administrador** | Sim | Não | Não |
| **Usuário se remove** | — | Sim | Não |
| → **Remoção permitida** | ✅ | ✅ | ❌ |

## Casos de Teste

### Regra 1 — Administrador removendo qualquer responsável
**Resultado Esperado:** Responsável removido com sucesso.

### Regra 2 — Responsável se removendo
**Resultado Esperado:** Responsável removido com sucesso.

### Regra 3 — Membro removendo responsável de outro sem ser admin
**Resultado Esperado:** Operação bloqueada.

**Resultado Obtido:** —

**Status:** P


# CT-TD-13 — Exclusão de conta conforme autenticação

| Campo | Valor |
|---|---|
| **ID** | CT-TD-13 |
| **Título** | Exclusão de conta própria conforme autenticação e confirmação |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Referência** | R3, T5 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 |
|---|---|---|---|
| **Usuário autenticado** | Sim | Sim | Não |
| **Senha de confirmação correta** | Sim | Não | — |
| → **Exclusão permitida** | ✅ | ❌ | ❌ |

## Casos de Teste

### Regra 1 — Autenticado com senha correta
**Resultado Esperado:** Conta excluída logicamente com sucesso.

### Regra 2 — Autenticado com senha incorreta
**Resultado Esperado:** Exclusão bloqueada, mensagem de senha incorreta.

### Regra 3 — Não autenticado
**Resultado Esperado:** Redirecionado para tela de login.

**Resultado Obtido:** —

**Status:** P

# CT-TD-14 — Validação de campos obrigatórios no cadastro de idoso

| Campo | Valor |
|---|---|
| **ID** | CT-TD-14 |
| **Título** | Validação de combinações de campos obrigatórios no cadastro de idoso |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Referência** | R5, T11, T12 |

## Tabela de Decisão

| Condição / Ação | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|---|---|---|---|---|
| **Nome preenchido** | Sim | Não | Sim | Sim |
| **Data de nascimento preenchida** | Sim | Sim | Não | Sim |
| **Contato de emergência preenchido** | Sim | Sim | Sim | Não |
| → **Cadastro permitido** | ✅ | ❌ | ❌ | ❌ |

## Casos de Teste

### Regra 1 — Todos os campos preenchidos
**Resultado Esperado:** Idoso cadastrado com sucesso.

### Regra 2 — Nome ausente
**Resultado Esperado:** Cadastro bloqueado, campo Nome obrigatório.

### Regra 3 — Data de nascimento ausente
**Resultado Esperado:** Cadastro bloqueado, campo Data de Nascimento obrigatório.

### Regra 4 — Contato de emergência ausente
**Resultado Esperado:** Cadastro bloqueado, campo Contato de Emergência obrigatório.

**Resultado Obtido:** —

**Status:** P


