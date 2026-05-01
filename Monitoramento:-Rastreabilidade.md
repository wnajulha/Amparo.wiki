# Monitoramento: Rastreabilidade

Esta página documenta a Matriz de Rastreabilidade do projeto Amparo, correlacionando os requisitos de negócio e os modos de falha aos seus respectivos testes de aceite e de controle.

---

## 1. Legenda de Estados

- **P**: Pendente  
- **C**: Em construção  
- **I**: Implementado  
- **A**: Aprovado  
- **R**: Reprovado  
- **-**: Não se aplica  

---

## 2. Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 | R12 | R13 | R14 | R15 | R16 | R17 | R18 | R19 | R20 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 |
|------|----|----|----|----|----|----|----|----|----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|----|----|----|----|----|----|----|----|----|-----|
| T1   | P  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T2   | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T3   | -  | -  | P  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T4   | -  | -  | -  | P  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T5   | -  | -  | -  | -  | P  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T16  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T17  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T18  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T19  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T20  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -   | -  | -  | -  | -  | -  | -  | P  | -  | -  | -   |
| T21 | P  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T22 | -  | -  | -  | -  | P  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T23 | -  | -  | P  | -  | P  | -  | -  | P  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T24 | -  | -  | -  | -  | P  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | P   |
| T25 | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T26  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T27  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | P   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T28  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | P   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T29  | -  | -  | -  | -  | -  | -  | P  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T30  | -  | -  | P  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF1  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | P  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF2  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF3  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | P  | -  | -  | -  | -  | -  | -  | -   |
| TF4  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | P  | -  | -  | -  | -  | -  | -   |
| TF5  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | P  | -  | -  | -  | -  | -   |
| TF16 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | P  | -   |
| TF17 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | P  | -   |
| TF18 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | P   |
| TF19 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | P   |
| TF20 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | P   |
| TF21 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | P  | -   |
| TF22 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | P  | -   |
| TF23 | -  | -  | P  | -  | -  | -  | -  | P  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF24 | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | P   |
| TF25 | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF26 | -  | -  | -  | -  | P  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF27 | -  | -  | -  | -  | -  | -  | -  | -  | P  | -   | -   | -   | -   | -   | -   | -   | -   | -  | -   | -   | -  | -  |   | -  | -  | -  | -  | -  | -  | -   |
| TF28 | -  |   | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | P   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF29 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF30 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | P   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF31 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -  | P   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF32 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | P   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF33 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | P   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF34 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | P   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF35 | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | P   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |

---

## 3. Definição dos Índices

### Requisitos (R#)

- R1: Cadastrar Usuário  
- R2: Realizar Login  
- R3: Excluir Conta  
- R4: Atualizar Dados do Perfil  
- R5: Cadastrar idoso  
- R6: Editar os dados do idoso  
- R7: Visualizar dados do idoso  
- R8: Criar uma Família  
- R9: Criar Tarefas  
- R10: Definir Tipos de Tarefas  
- R11: Visualizar Tarefas  
- R12: Filtrar Visualização por Tarefa  
- R13: Definir Responsável pela Tarefa  
- R14: Alterar Status de uma Tarefa  
- R15: Notificar Tarefa  
- R16: Configurar Notificações  
- R17: Excluir Tarefa  
- R18: Importar documentos  
- R19: Exportar documentos  
- R20: Visualizar documentos  

---

### Modos de Falha (F#)

**🔴 Alto risco:**
- F1: Medicamento sem campos obrigatórios (RPN = 216)  
- F2: Notificação não disparada (RPN = 192)  
- F3: Acesso sem autenticação (RPN = 180)  
- F4: Recorrência não gerada (RPN = 135)  
- F5: Status não atualizado automaticamente (RPN = 128)  
- F6: Tarefa salva sem responsável (RPN = 112)  
- F7: Exclusão indevida por membro comum (RPN = 105)  
- F8: Exportação com dados corrompidos (RPN = 105)
- F11 — Status atualizado não persistido (RPN = 120)
- F12 — Tarefa criada sem responsável válido (RPN = 110)
- F13 — Responsável incorreto atribuído à tarefa (RPN = 108)
- F14 — Administrador não consegue excluir tarefa (RPN = 115)
- F15 — Membro comum consegue excluir tarefa indevidamente (RPN = 112)
- F16 — Criação de tarefa com campos obrigatórios faltando
- F17 — Inserção de valores inválidos
- F18 — Envio de notificação no horário correto
- F19 — Notificação com dispositivo offline
- F20 — Acesso com sessão expirada
- F26: Acesso com token inválido permitido (RPN = 108)  
- F27: Falha na geração/edição de tarefas recorrentes (RPN = 140)  
- F28: Conflito não resolvido entre status manual e automático (RPN = 150)  
- F31: Token expirado ainda aceito (RPN = 144)  
- F32: Criação duplicada de tarefas (RPN = 150)  
- F33: Falha sem rollback em edição (RPN = 112)  
- F34: Concorrência não tratada (RPN = 175)  

**🟡 Médio risco:**
- F9: Histórico mutável (RPN = 96)  
- F10: Upload de formato inválido aceito (RPN = 80)  
- F29: Alteração manual de status não persistida corretamente (RPN = 96)  
- F30: Parâmetros inválidos de recorrência aceitos (RPN = 80)  
- F35: Upload acima do limite permitido (RPN = 80)  

---

## 4. Detalhamento dos Testes

### Testes de Aceite (T1 - T35)

. Usuário / Autenticação

- **T1:** Cadastrar usuário com nome, email válido e senha ≥ 8 caracteres  
- **T2:** Impedir cadastro com email já existente 
- **T3:** Realizar login com email e senha corretos
- **T4:** Bloquear login com senha incorreta após 3 tentativas 
- **T5:** Excluir conta autenticada com confirmação por senha  

. Perfil

- **T6:** Atualizar nome do usuário e persistir alteração
- **T7:** Atualizar email com formato válido
- **T8:** Impedir atualização com email inválido
- **T9:** Alterar senha informando senha atual correta
- **T10:** Impedir alteração de senha com senha atual incorreta

. Idoso

- **T11:** Cadastrar idoso com nome, data de nascimento e contato
- **T12:** Impedir cadastro de idoso com campos obrigatórios vazios
- **T13:** Editar dados do idoso (nome e telefone)
- **T14:** Visualizar lista de idosos cadastrados
- **T15:** Visualizar detalhes completos de um idoso

. Família

- **T16:** Criar família com nome válido
- **T17:** Adicionar membro à família por convite
- **T18:** Impedir criação de família sem nome
- **T19:** Listar membros da família
- **T20:** Remover membro com permissão adequada

. Tarefas


- **T21**: Criar tarefa com título, data e tipo
- **T22**: Definir tipo de tarefa (medicação, consulta, etc.)
- **T23**: Visualizar lista de tarefas
- **T24**: Filtrar tarefas por status (pendente/concluída)
- **T25**: Atribuir responsável à tarefa

. Status e Notificação
- **T26**: Alterar status da tarefa para concluída
- **T27**: Notificar responsável ao criar tarefa
- **T28**: Configurar preferência de notificação
- **T29**: Excluir tarefa existente
- **T30**: Impedir exclusão de tarefa inexistente

. Documentos

- **T31**: Importar documento PDF válido
- **T32**: Impedir upload de arquivo não suportado
- **T33**: Exportar documento sem perda de dados
- **T34**: Visualizar documento importado
- **T35**: Listar documentos associados ao idoso

---

### Testes de Controle de Falha (TF1 - TF35)

🔴 Alto risco

- **TF1:** Tentar salvar medicamento sem nome → sistema deve bloquear  
- **TF2:** Tentar salvar medicamento sem horário → erro exibido
- **TF3:** Criar tarefa com notificação ativa e verificar se não dispara  
- **TF4:** Simular falha no serviço de notificação 
- **TF5:** Acessar sistema sem login → redirecionamento obrigatório
- **TF6:** Acessar endpoint protegido sem token
- **TF7:** Criar tarefa recorrente e verificar ausência de repetições
- **TF8:** Validar geração automática de recorrência diária
- **TF9:** Concluir tarefa e verificar se status não atualiza
- **TF10:** Atualizar status sem persistência no banco
- **TF11:** Criar tarefa sem responsável → deve falhar
- **TF12:** Remover responsável e salvar tarefa
- **TF13:** Usuário comum tentar excluir tarefa de outro
- **TF21:** Login com campo vazio
- **TF22:** Cadastro com senha menor que 8 caracteres
- **TF23:** Cadastro com email inválido
- **TF24:** Timeout durante login
- **TF25:** Falha de conexão ao salvar tarefa


🟡 Médio risco
- **TF14:** Usuário sem permissão tentar excluir conta alheia
- **TF15:** Exportar documento e verificar corrupção do arquivo
- **TF16:** Alterar histórico de tarefa concluída
- **TF17:** Verificar se logs podem ser modificados manualmente
- **TF18:** Upload de arquivo .exe aceito indevidamente
- **TF19:** Upload de arquivo com extensão mascarada (.pdf.exe)
- **TF20:** Upload acima do tamanho permitido

- **TF26:** Duplo clique criando tarefa duplicada
- **TF27:** Exclusão concorrente da mesma tarefa
- **TF28:** Falha ao carregar lista de tarefas
- **TF29:** API retornando erro 500 em consulta
- **TF30:** Perda de sessão após login
- ⁠**TF31**: Falha ao atualizar perfil
- ⁠**TF32**: Conflito de edição simultânea de dados
- ⁠**TF33**: Notificação duplicada enviada
- ⁠**TF34**:Falha ao sincronizar dados offline
- ⁠**TF35**: Dados inconsistentes após atualização


---