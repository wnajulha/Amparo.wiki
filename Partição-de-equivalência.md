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

# CT-PE-03 — Login com credenciais corretas e incorretas

| Campo | Valor |
|---|---|
| **ID** | CT-PE-03 |
| **Título** | Login com credenciais corretas e incorretas |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Referência** | R2, T3 |

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|---|---|---|
| CE1 | Válida | Credenciais corretas (email e senha válidos) |
| CE2 | Inválida | Senha incorreta |
| CE3 | Inválida | Email não cadastrado |

---

## Caso de Teste — CE1 (válida)

**Pré-condições:** Usuário previamente cadastrado.

**Entradas:**
- E-mail: "joao@email.com"
- Senha: "Senha@123"

**Passos:**
1. Acessar tela de login
2. Inserir credenciais válidas
3. Confirmar login

**Resultado Esperado:** Usuário autenticado com sucesso e redirecionado para a tela inicial.

**Resultado Obtido:** —

**Status:** P

---

## Caso de Teste — CE2 (inválida)

**Entradas:**
- E-mail: "joao@email.com"
- Senha: "SenhaErrada"

**Resultado Esperado:** Sistema bloqueia acesso e exibe erro de credenciais inválidas.

**Resultado Obtido:** —

**Status:** P

# CT-PE-04 — Exclusão de conta com e sem confirmação de senha

| Campo | Valor |
|---|---|
| **ID** | CT-PE-04 |
| **Título** | Exclusão de conta com e sem confirmação de senha |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Referência** | R3, T5 |

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|---|---|---|
| CE1 | Válida | Senha correta confirmada |
| CE2 | Inválida | Senha incorreta |

---

## Caso de Teste — CE1 (válida)

**Pré-condições:** Usuário autenticado.

**Entradas:**
- Senha: "Senha@123"

**Passos:**
1. Solicitar exclusão de conta
2. Confirmar senha correta

**Resultado Esperado:** Conta excluída com sucesso.

**Resultado Obtido:** —

**Status:** P

---

## Caso de Teste — CE2 (inválida)

**Entradas:**
- Senha: "SenhaErrada"

**Resultado Esperado:** Sistema impede exclusão e exibe erro.

**Resultado Obtido:** —

**Status:** P

# CT-PE-05 — Atualização de e-mail com formato válido e inválido

| Campo | Valor |
|---|---|
| **ID** | CT-PE-05 |
| **Título** | Atualização de e-mail com formato válido e inválido |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Referência** | R4, T7, T8 |

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|---|---|---|
| CE1 | Válida | Novo e-mail com formato correto e não cadastrado |
| CE2 | Inválida | E-mail sem @ |
| CE3 | Inválida | E-mail já cadastrado por outro usuário |

---

## Caso de Teste — CE1 (válida)

**Pré-condições:** Usuário autenticado na tela de perfil.

**Entradas:**
- Novo e-mail: "joao.novo@email.com"

**Passos:**
1. Acessar tela de perfil
2. Alterar campo de e-mail para novo endereço válido
3. Salvar alterações

**Resultado Esperado:** E-mail atualizado com sucesso e alteração persistida.

**Resultado Obtido:** —

**Status:** P

---

## Caso de Teste — CE2 (inválida)

**Entradas:**
- Novo e-mail: "joao.novoemail.com"

**Passos:**
1. Acessar tela de perfil
2. Alterar campo de e-mail para endereço sem @
3. Tentar salvar alterações

**Resultado Esperado:** Sistema bloqueia a atualização e exibe mensagem de formato inválido.

**Resultado Obtido:** —

**Status:** P


# CT-PE-06 — Cadastro de idoso com campos válidos e inválidos

| Campo | Valor |
|---|---|
| **ID** | CT-PE-06 |
| **Título** | Cadastro de idoso com campos válidos e inválidos |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Referência** | R5, T11, T12 |

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|---|---|---|
| CE1 | Válida | Todos os campos obrigatórios preenchidos corretamente |
| CE2 | Inválida | Nome ausente |
| CE3 | Inválida | Data de nascimento ausente |
| CE4 | Inválida | Contato de emergência ausente |

---

## Caso de Teste — CE1 (válida)

**Pré-condições:** Usuário autenticado com acesso à área de dependentes.

**Entradas:**
- Nome: "Maria Silva"
- Data de nascimento: "15/03/1945"
- Condições médicas: "Diabetes"
- Alergias: "Penicilina"
- Contato de emergência: "(61) 99999-0000"

**Passos:**
1. Acessar área de dependentes
2. Selecionar opção de cadastrar idoso
3. Preencher todos os campos
4. Confirmar cadastro

**Resultado Esperado:** Idoso cadastrado com sucesso e vinculado ao usuário responsável.

**Resultado Obtido:** —

**Status:** P

---

## Caso de Teste — CE2 (inválida)

**Entradas:**
- Nome: (vazio)
- Data de nascimento: "15/03/1945"
- Contato de emergência: "(61) 99999-0000"

**Passos:**
1. Acessar área de dependentes
2. Selecionar opção de cadastrar idoso
3. Deixar o campo Nome vazio
4. Tentar confirmar cadastro

**Resultado Esperado:** Sistema bloqueia o cadastro e exibe mensagem indicando que o campo Nome é obrigatório.

**Resultado Obtido:** —

**Status:** P

# CT-PE-09 — Criação de tarefa com e sem responsável

| Campo | Valor |
|---|---|
| **ID** | CT-PE-09 |
| **Título** | Criação de tarefa com e sem responsável |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R9, R13, F6, TF11 |

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|---|---|---|
| CE1 | Válida | Tarefa com pelo menos um responsável atribuído |
| CE2 | Inválida | Tarefa sem responsável |

---

## Caso de Teste — CE1 (válida)

**Pré-condições:** Usuário autenticado, membro de família com idoso cadastrado.

**Entradas:**
- Nome da tarefa: "Consulta cardiologista"
- Tipo: Consultas Médicas
- Frequência: Avulsa
- Data de início: 2025-06-10
- Responsável: [membro selecionado]

**Passos:**
1. Acessar tela de criação de tarefa
2. Preencher todos os campos incluindo responsável
3. Confirmar criação

**Resultado Esperado:** Tarefa criada com sucesso com responsável vinculado.

**Resultado Obtido:** —

**Status:** P

---

## Caso de Teste — CE2 (inválida)

**Entradas:**
- Nome da tarefa: "Consulta cardiologista"
- Tipo: Consultas Médicas
- Responsável: (nenhum selecionado)

**Passos:**
1. Acessar tela de criação de tarefa
2. Preencher todos os campos exceto responsável
3. Tentar confirmar criação

**Resultado Esperado:** Sistema bloqueia o salvamento e exibe mensagem indicando que ao menos um responsável é obrigatório.

**Resultado Obtido:** —

**Status:** P

# CT-PE-10 — Upload de documento em formato válido e inválido

| Campo | Valor |
|---|---|
| **ID** | CT-PE-10 |
| **Título** | Upload de documento em formato válido e inválido |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R18, F10, TF18, TF19 |

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|---|---|---|
| CE1 | Válida | Arquivo PDF |
| CE2 | Válida | Arquivo PNG |
| CE3 | Válida | Arquivo CSV |
| CE4 | Inválida | Arquivo .docx |
| CE5 | Inválida | Arquivo .exe |
| CE6 | Inválida | Arquivo com extensão mascarada (.pdf.exe) |

---

## Caso de Teste — CE1 (válida)

**Pré-condições:** Usuário autenticado com permissão para importar documentos.

**Entradas:**
- Arquivo: "exame_sangue.pdf" (formato válido)

**Passos:**
1. Acessar módulo de documentos da família
2. Selecionar opção de importar documento
3. Selecionar arquivo PDF
4. Confirmar upload

**Resultado Esperado:** Upload realizado com sucesso e documento disponível para visualização.

**Resultado Obtido:** —

**Status:** P

---

## Caso de Teste — CE4 (inválida)

**Entradas:**
- Arquivo: "receita.docx"

**Passos:**
1. Acessar módulo de documentos da família
2. Selecionar opção de importar documento
3. Selecionar arquivo .docx
4. Tentar confirmar upload

**Resultado Esperado:** Sistema rejeita o arquivo e exibe mensagem informando que apenas PDF, PNG e CSV são aceitos.

**Resultado Obtido:** —

**Status:** P

