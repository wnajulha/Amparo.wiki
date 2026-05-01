# CT-AVB-01 — Limite mínimo de caracteres na senha

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-01 |
| **Título** | Limite mínimo de caracteres na senha no cadastro |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R1, TF22 |

## Definição dos Limites
> Mínimo exigido: 8 caracteres

| Valor de Borda | Descrição |
|---|---|
| 7 caracteres | Abaixo do limite — deve ser rejeitado |
| 8 caracteres | Exatamente no limite — deve ser aceito |
| 9 caracteres | Acima do limite — deve ser aceito |

## Casos de Teste

### 7 caracteres (inválido)
**Entradas:** Senha: "Abc@123" (7 chars)
**Resultado Esperado:** Sistema bloqueia e exibe mensagem de senha muito curta.

### 8 caracteres (válido)
**Entradas:** Senha: "Abc@1234" (8 chars)
**Resultado Esperado:** Senha aceita com sucesso.

### 9 caracteres (válido)
**Entradas:** Senha: "Abc@12345" (9 chars)
**Resultado Esperado:** Senha aceita com sucesso.

**Resultado Obtido:** —

**Status:** P

# CT-AVB-02 — Limite de tamanho de arquivo no upload

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-02 |
| **Título** | Limite de tamanho de arquivo no upload de documentos |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R18, F10, TF20 |

## Definição dos Limites
> Limite máximo: 10 MB

| Valor de Borda | Descrição |
|---|---|
| 9,99 MB | Abaixo do limite — deve ser aceito |
| 10 MB | Exatamente no limite — deve ser aceito |
| 10,01 MB | Acima do limite — deve ser rejeitado |

## Casos de Teste

### 9,99 MB (válido)
**Entradas:** Arquivo PDF de 9,99 MB
**Resultado Esperado:** Upload realizado com sucesso.

### 10 MB (válido)
**Entradas:** Arquivo PDF de exatamente 10 MB
**Resultado Esperado:** Upload realizado com sucesso.

### 10,01 MB (inválido)
**Entradas:** Arquivo PDF de 10,01 MB
**Resultado Esperado:** Sistema rejeita e exibe mensagem de tamanho excedido.

**Resultado Obtido:** —

**Status:** P

# CT-AVB-03 — Disparo de notificação no limite do horário agendado

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-03 |
| **Título** | Disparo de notificação no limite do horário agendado |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Falha |
| **Referência** | R15, F2, TF3, TF4 |

---

## Valores de Borda

| Caso | Descrição |
|---|---|
| VB1 | Notificação disparada exatamente no horário |
| VB2 | Notificação disparada 1 segundo antes |
| VB3 | Notificação disparada 1 segundo depois |

---

## Caso de Teste — VB1

**Resultado Esperado:** Notificação enviada corretamente no horário exato.

---

## Caso de Teste — VB2

**Resultado Esperado:** Notificação NÃO deve ser disparada antes do horário.

---

## Caso de Teste — VB3

**Resultado Esperado:** Sistema deve garantir disparo mesmo com pequeno atraso tolerado.

# CT-AVB-04 — Limite de tentativas de login antes do bloqueio

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-04 |
| **Título** | Limite de tentativas de login antes do bloqueio |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Referência** | R2, T4 |

---

## Valores de Borda

| Caso | Descrição |
|---|---|
| VB1 | 2 tentativas inválidas |
| VB2 | 3 tentativas inválidas |
| VB3 | 4 tentativas inválidas |

---

## Caso de Teste — VB2

**Resultado Esperado:** Conta bloqueada após 3 tentativas inválidas.

---

## Caso de Teste — VB1

**Resultado Esperado:** Sistema ainda permite novas tentativas.

---

## Caso de Teste — VB3

**Resultado Esperado:** Conta permanece bloqueada.

# CT-AVB-05 — Margem de tolerância de atraso de tarefa

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-05 |
| **Título** | Transição de status no limite da margem de tolerância |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R14, F5, TF9, TF10 |

## Definição dos Limites
> Margem de tolerância: 30 minutos após o horário da tarefa

| Valor de Borda | Descrição |
|---|---|
| T+29min | Dentro da tolerância — status: "Atrasada" |
| T+30min | Exatamente no limite — transição para "Perdida" |
| T+31min | Fora da tolerância — status: "Perdida" |

## Casos de Teste

### T+29min
**Resultado Esperado:** Status exibido como "Atrasada".

### T+30min
**Resultado Esperado:** Status transiciona para "Perdida".

### T+31min
**Resultado Esperado:** Status exibido como "Perdida".

**Resultado Obtido:** —

**Status:** P

# CT-AVB-06 — Limite de antecedência configurável para notificação

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-06 |
| **Título** | Limite de antecedência configurável para notificação |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Referência** | R16, T28 |

## Definição dos Limites
> Mínimo: 5 minutos / Máximo: 72 horas

| Valor de Borda | Descrição |
|---|---|
| 4 minutos | Abaixo do mínimo — deve ser rejeitado |
| 5 minutos | Mínimo permitido — deve ser aceito |
| 72 horas | Máximo permitido — deve ser aceito |
| 73 horas | Acima do máximo — deve ser rejeitado |

## Casos de Teste

### 4 minutos
**Resultado Esperado:** Sistema bloqueia e exibe mensagem de valor mínimo.

### 5 minutos
**Resultado Esperado:** Configuração salva com sucesso.

### 72 horas
**Resultado Esperado:** Configuração salva com sucesso.

### 73 horas
**Resultado Esperado:** Sistema bloqueia e exibe mensagem de valor máximo.

**Resultado Obtido:** —

**Status:** P

# CT-AVB-07 — Limite de caracteres no nome da tarefa

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-07 |
| **Título** | Limite de caracteres no nome da tarefa |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Referência** | R9, T21 |

## Definição dos Limites
> Máximo: 100 caracteres

| Valor de Borda | Descrição |
|---|---|
| 99 caracteres | Abaixo do limite — deve ser aceito |
| 100 caracteres | Exatamente no limite — deve ser aceito |
| 101 caracteres | Acima do limite — deve ser rejeitado |

## Casos de Teste

### 99 caracteres
**Resultado Esperado:** Tarefa criada com sucesso.

### 100 caracteres
**Resultado Esperado:** Tarefa criada com sucesso.

### 101 caracteres
**Resultado Esperado:** Sistema bloqueia e exibe mensagem de limite de caracteres excedido.

**Resultado Obtido:** —

**Status:** P

# CT-AVB-08 — Limite de frequência de recorrência de tarefa

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-08 |
| **Título** | Geração de recorrência nos limites de frequência |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R9, F4, TF7, TF8 |

## Definição dos Limites
> Frequências válidas: Diária, Semanal, Mensal

| Valor de Borda | Descrição |
|---|---|
| Diária (menor intervalo) | Deve gerar instância a cada 1 dia |
| Mensal (maior intervalo) | Deve gerar instância a cada 30 dias |

## Casos de Teste

### Frequência diária
**Pré-condições:** Tarefa recorrente criada com frequência diária, data início: 01/06/2025.
**Resultado Esperado:** Instâncias geradas em 01/06, 02/06, 03/06...

### Frequência mensal
**Pré-condições:** Tarefa recorrente criada com frequência mensal, data início: 01/06/2025.
**Resultado Esperado:** Instâncias geradas em 01/06, 01/07, 01/08...

**Resultado Obtido:** —

**Status:** P



# CT-AVB-09 — Limite de dose no cadastro de medicamento

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-09 |
| **Título** | Limite de dose no cadastro de medicamento |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R9, F1, TF2 |

## Definição dos Limites
> Dose mínima: 0,1mg / Dose máxima: 9999mg

| Valor de Borda | Descrição |
|---|---|
| 0mg | Abaixo do mínimo — deve ser rejeitado |
| 0,1mg | Mínimo permitido — deve ser aceito |
| 9999mg | Máximo permitido — deve ser aceito |
| 10000mg | Acima do máximo — deve ser rejeitado |

## Casos de Teste

### 0mg
**Resultado Esperado:** Sistema bloqueia e exibe mensagem de valor inválido.

### 0,1mg
**Resultado Esperado:** Dose aceita e tarefa criada com sucesso.

### 9999mg
**Resultado Esperado:** Dose aceita e tarefa criada com sucesso.

### 10000mg
**Resultado Esperado:** Sistema bloqueia e exibe mensagem de valor máximo excedido.

**Resultado Obtido:** —

**Status:** P

# CT-AVB-10 — Limite de quantidade de doses diárias

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-10 |
| **Título** | Limite de quantidade de doses diárias no cadastro de medicamento |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R9, F1, TF1 |

## Definição dos Limites
> Mínimo: 1 dose / Máximo: 24 doses por dia

| Valor de Borda | Descrição |
|---|---|
| 0 doses | Abaixo do mínimo — deve ser rejeitado |
| 1 dose | Mínimo permitido — deve ser aceito |
| 24 doses | Máximo permitido — deve ser aceito |
| 25 doses | Acima do máximo — deve ser rejeitado |

## Casos de Teste

### 0 doses
**Resultado Esperado:** Sistema bloqueia e exibe mensagem de quantidade inválida.

### 1 dose
**Resultado Esperado:** Tarefa criada com sucesso.

### 24 doses
**Resultado Esperado:** Tarefa criada com sucesso.

### 25 doses
**Resultado Esperado:** Sistema bloqueia e exibe mensagem de quantidade máxima excedida.

**Resultado Obtido:** —

**Status:** P

# CT-AVB-11 — Limite de imutabilidade do histórico

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-11 |
| **Título** | Tentativa de edição do histórico em diferentes momentos |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R14, F9, TF16, TF17 |

## Definição dos Limites
> Histórico é imutável após registro (t=0 até ∞)

| Valor de Borda | Descrição |
|---|---|
| Imediatamente após registro | Deve bloquear edição |
| 1 hora após registro | Deve bloquear edição |
| 30 dias após registro | Deve bloquear edição |

## Casos de Teste

### Imediatamente após registro
**Resultado Esperado:** Tentativa de edição retorna erro — registro imutável.

### 1 hora após registro
**Resultado Esperado:** Tentativa de edição retorna erro — registro imutável.

### 30 dias após registro
**Resultado Esperado:** Tentativa de edição retorna erro — registro imutável.

**Resultado Obtido:** —

**Status:** P

# CT-AVB-12 — Timeout de sessão após inatividade

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-12 |
| **Título** | Expiração de sessão após período de inatividade |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Controle de Falha |
| **Referência** | R2, F3, TF30 |

## Definição dos Limites
> Timeout de sessão: 30 minutos de inatividade

| Valor de Borda | Descrição |
|---|---|
| 29 minutos | Sessão ainda válida |
| 30 minutos | Sessão expira |
| 31 minutos | Sessão definitivamente expirada |

## Casos de Teste

### 29 minutos de inatividade
**Resultado Esperado:** Usuário ainda autenticado, acesso permitido.

### 30 minutos de inatividade
**Resultado Esperado:** Sessão expirada, usuário redirecionado para login.

### 31 minutos de inatividade
**Resultado Esperado:** Sessão expirada, acesso negado sem novo login.

**Resultado Obtido:** —

**Status:** P

# CT-AVB-13 — Limite de membros por família

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-13 |
| **Título** | Limite de membros por família |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Referência** | R8, T17, T19 |

## Definição dos Limites
> Máximo: 20 membros por família

| Valor de Borda | Descrição |
|---|---|
| 19 membros | Abaixo do limite — convite deve ser permitido |
| 20 membros | Exatamente no limite — convite deve ser bloqueado |
| 21 membros | Acima do limite — convite deve ser bloqueado |

## Casos de Teste

### 19 membros
**Resultado Esperado:** Convite enviado e novo membro adicionado com sucesso.

### 20 membros
**Resultado Esperado:** Sistema bloqueia novo convite e exibe mensagem de limite atingido.

### 21 membros
**Resultado Esperado:** Sistema bloqueia novo convite e exibe mensagem de limite atingido.

**Resultado Obtido:** —

**Status:** P


# CT-AVB-14 — Limite de documentos armazenados por família

| Campo | Valor |
|---|---|
| **ID** | CT-AVB-14 |
| **Título** | Limite de documentos armazenados por família |
| **Técnica** | Análise de Valor de Borda |
| **Tipo** | Teste de Aceite |
| **Referência** | R18, T31 |

## Definição dos Limites
> Máximo: 100 documentos por família

| Valor de Borda | Descrição |
|---|---|
| 99 documentos | Abaixo do limite — upload deve ser permitido |
| 100 documentos | Exatamente no limite — upload deve ser bloqueado |
| 101 documentos | Acima do limite — upload deve ser bloqueado |

## Casos de Teste

### 99 documentos
**Resultado Esperado:** Upload realizado com sucesso.

### 100 documentos
**Resultado Esperado:** Sistema bloqueia novo upload e exibe mensagem de limite atingido.

### 101 documentos
**Resultado Esperado:** Sistema bloqueia novo upload e exibe mensagem de limite atingido.

**Resultado Obtido:** —

**Status:** P
