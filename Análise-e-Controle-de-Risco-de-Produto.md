### **Escala de pontuação:**

- **Severidade (S):** 1 (sem impacto) → 10 (catastrófico para o usuário)  
- **Ocorrência (O):** 1 (extremamente improvável) → 10 (praticamente certo)  
- **Detecção (D):** 1 (falha facilmente detectável) → 10 (impossível de detectar antes de afetar o usuário)  
- **RPN = S × O × D** — quanto maior, maior a prioridade de ação  

---

## **Tabela FMEA — Sistema Amparo**

| ID | Função do Sistema | Modo de Falha | Efeito da Falha | Causa Potencial | Referência | S | O | D | RPN | Ação de Controle Proposta |
|----|------------------|--------------|----------------|----------------|------------|---|---|---|-----|---------------------------|
| F1 | Registrar tarefa de medicamento para o idoso | Sistema salva a tarefa sem exigir campos obrigatórios: horário, dose e quantidade de doses | Idoso pode deixar de receber o medicamento correto no horário correto, gerando risco grave à saúde | Validação de campos obrigatórios ausente ou incompleta no backend | RF9, RNF02 | 9 | 4 | 6 | 216 | Teste de validação de campos obrigatórios na criação de tarefa de medicamento |
| F2 | Enviar notificação ao se aproximar o horário de uma tarefa | Notificação não é disparada quando a tarefa se aproxima do horário agendado | Membro responsável não é alertado; tarefa é esquecida; cuidado ao idoso falha | Falha no módulo de alertas proativos ou gatilho não configurado corretamente | RF15, RNF10 | 8 | 4 | 6 | 192 | Teste de disparo de notificação push ao se aproximar o horário da tarefa |
| F3 | Exigir autenticação para acesso às funcionalidades restritas | Sistema permite acesso a dados da família e do idoso sem sessão autenticada válida | Dados sensíveis e médicos do idoso expostos a terceiros; violação de privacidade e segurança | Ausência de middleware de autenticação em rotas protegidas | RF2, RNF01, RNF02 | 9 | 4 | 5 | 180 | Teste de proteção de rotas — acesso sem token válido deve retornar HTTP 401 ou 403 |
| F4 | Gerar recorrência automática de tarefas diárias, semanais e mensais | Tarefa marcada como recorrente não gera as instâncias futuras nos períodos configurados | Rotina do idoso não é acompanhada nos ciclos seguintes; omissão de medicamentos, consultas ou exames | Bug na lógica de scheduler ou ausência de execução do job de recorrência | RF9, RNF05 | 9 | 5 | 3 | 135 | Teste de recorrência — verificar geração automática das instâncias nos intervalos diário, semanal e mensal |
| F5 | Alterar status da tarefa automaticamente conforme prazo de tolerância | Sistema não altera o status para "Atrasada" ou "Perdida" quando o prazo é ultrapassado | Família não percebe que tarefa foi perdida; falha no cuidado não é registrada sem intervenção manual | Lógica de transição de status automática ausente ou com erro no agendador de verificação | RF14 | 8 | 4 | 4 | 128 | Teste de transição de status — tarefa expirada deve ser marcada como "Atrasada" e depois "Perdida" automaticamente |
| F6 | Salvar tarefa somente com todos os campos obrigatórios preenchidos | Tarefa é persistida sem que o campo "Responsável" esteja associado | Tarefa fica sem dono; nenhum membro se responsabiliza pelo cuidado ao idoso | Campo de responsável não validado como obrigatório | RF9, RF13, RNF02 | 7 | 4 | 4 | 112 | Teste de integridade — submissão de tarefa sem responsável deve ser bloqueada |
| F7 | Restringir exclusão de tarefa ao criador ou ao administrador | Membro comum sem permissão de administrador consegue excluir tarefa criada por outro membro | Perda de dados de cuidado; histórico corrompido; violação da hierarquia de permissões | Controle de acesso baseado em perfil (RBAC) não aplicado | RF17, RNF03 | 7 | 5 | 3 | 105 | Teste de controle de acesso — membro comum não deve conseguir excluir tarefa de terceiros |
| F8 | Exportar documento médico sem perda ou corrupção de dados | Arquivo exportado apresenta dados corrompidos, incompletos ou diferentes do documento original | Família compartilha informações médicas incorretas com profissionais de saúde; risco direto ao idoso | Processo de exportação sem verificação de integridade | RF19, RNF13 | 7 | 3 | 5 | 105 | Teste de integridade de exportação — arquivo baixado deve ser idêntico ao original armazenado |
| F9 | Garantir imutabilidade do histórico de tarefas após registro | Sistema permite que registros do histórico sejam alterados ou excluídos após sua gravação | Perda de rastreabilidade dos cuidados prestados; log de auditoria comprometido | Ausência de restrição de escrita na tabela de histórico | RNF06 | 8 | 3 | 4 | 96 | Teste de imutabilidade — tentativa de editar ou excluir registro do histórico deve retornar erro |
| F10 | Importar documentos médicos somente nos formatos suportados (PDF, PNG, CSV) | Sistema aceita upload de arquivo em formato não suportado (ex.: .docx, .mp4) sem exibir erro | Documento inválido é armazenado; impossível visualizar ou exportar corretamente posteriormente | Validação de tipo MIME ausente ou feita apenas no frontend | RF18, RNF12 | 5 | 4 | 4 | 80 | Teste de validação de formato — upload de arquivo em formato não suportado deve ser rejeitado |
| F11 | Garantir persistência do status da tarefa após atualização | Sistema não persiste o status atualizado da tarefa no banco de dados | Status exibido não reflete a realidade; usuários podem acreditar que tarefa foi concluída quando não foi | Falha na camada de persistência ou ausência de commit da transação | RF14, RNF08 | 6 | 4 | 4 | 96 | Teste de persistência — alteração de status deve ser salva e refletida após recarregamento |
| F12 | Garantir associação correta do responsável à tarefa | Sistema associa responsável incorretamente ou não mantém o vínculo após salvar | Tarefa atribuída à pessoa errada ou sem responsável efetivo | Erro na lógica de associação ou inconsistência na base de dados | RF13 | 7 | 3 | 4 | 84 | Teste de associação — validar vínculo correto entre tarefa e responsável |
| F13 | Permitir exclusão de tarefa por administrador | Administrador não consegue excluir tarefa válida | Impossibilidade de gerenciar tarefas; acúmulo de dados incorretos | Falha na verificação de permissões ou regra de negócio mal aplicada | RF17, RNF03 | 6 | 3 | 4 | 72 | Teste de permissão — garantir que administrador consiga excluir tarefas |
| F14 | Restringir exclusão de tarefa a usuários autorizados | Usuário comum consegue excluir tarefa sem permissão | Perda de dados e quebra de integridade do sistema | Controle de acesso baseado em perfil (RBAC) não implementado corretamente | RF17, RNF03 | 7 | 5 | 3 | 105 | Teste de controle de acesso — bloquear exclusão por usuário sem permissão |
| F15 | Garantir integridade na exportação de documentos | Arquivo exportado não mantém integridade dos dados originais | Informações médicas incorretas podem ser compartilhadas | Falha no processo de exportação ou ausência de verificação de integridade | RF19, RNF13 | 7 | 3 | 5 | 105 | Teste de integridade — validar que exportação mantém dados idênticos ao original |
| F16 | Garantir persistência do status da tarefa após atualização manual | Sistema não salva o novo status após alteração manual pelo usuário | Status exibido não reflete a realidade; cuidadores podem acreditar que tarefa foi concluída quando não foi | Falha na camada de persistência ou ausência de commit da transação ao salvar status | RF14, RNF08 | 6 | 4 | 4 | 96 | Teste de persistência — alteração de status deve ser salva e refletida após recarregamento da tela |
| F17 | Garantir associação correta do responsável à tarefa | Sistema associa responsável incorretamente ou não mantém o vínculo após salvar | Tarefa atribuída à pessoa errada ou sem responsável efetivo; cuidado ao idoso comprometido | Erro na lógica de associação ou inconsistência na base de dados ao vincular responsável | RF13 | 7 | 3 | 4 | 84 | Teste de associação — validar vínculo correto entre tarefa e responsável após salvamento |
| F18 | Permitir exclusão de tarefa somente pelo administrador | Administrador não consegue excluir tarefa válida do sistema | Impossibilidade de gerenciar tarefas; acúmulo de dados incorretos e desorganização da agenda | Falha na verificação de permissões ou regra de negócio mal aplicada na rota de exclusão | RF17, RNF03 | 6 | 3 | 4 | 72 | Teste de permissão — garantir que administrador consiga excluir tarefas sem erro |
| F19 | Restringir exclusão de tarefa a usuários autorizados | Usuário comum consegue excluir tarefa criada por outro membro sem permissão | Perda de dados de cuidado; quebra de integridade e hierarquia do sistema | Controle de acesso baseado em perfil (RBAC) não implementado corretamente na rota de exclusão | RF17, RNF03 | 7 | 5 | 3 | 105 | Teste de controle de acesso — bloquear exclusão por usuário sem permissão com retorno de erro 403 |
| F20 | Garantir integridade na exportação de documentos médicos | Arquivo exportado não mantém integridade dos dados originais após o download | Informações médicas incorretas podem ser compartilhadas com profissionais de saúde | Falha no processo de exportação ou ausência de verificação de integridade antes do download | RF19, RNF13 | 7 | 3 | 5 | 105 | Teste de integridade — validar que arquivo exportado é idêntico ao documento original armazenado |
| F21 | Garantir autenticação segura via token | Sistema permite acesso com token inválido ou expirado | Acesso não autorizado a dados sensíveis; violação de segurança | Validação inadequada ou ausência de verificação de expiração do token | RF2, RNF01, RNF02 | 9 | 4 | 3 | 108 | Teste de autenticação — requisição com token inválido deve retornar HTTP 401 e acesso negado | |
| F22 | Gerar automaticamente tarefas recorrentes | Tarefas recorrentes não são criadas nos intervalos configurados (diário, semanal, mensal) | Falha no acompanhamento de cuidados; tarefas importantes não executadas | Erro na lógica de agendamento ou falha no job automático | RF9, R07 | 7 | 5 | 4 | 140 | Teste de recorrência — tarefas devem ser geradas automaticamente conforme configuração | |
| F23 | Atualizar instâncias futuras de tarefas recorrentes | Edição de tarefa recorrente não reflete nas próximas ocorrências | Inconsistência entre planejamento e execução; confusão para usuários | Falta de propagação de alterações para instâncias futuras | RF9, R07 | 6 | 4 | 5 | 120 | Teste de edição de recorrência — alterações devem atualizar apenas instâncias futuras corretamente | |
| F24 | Permitir alteração manual de status de tarefa | Alteração manual de status não é salva ou não reflete corretamente | Usuário perde controle sobre progresso das tarefas; inconsistência de dados | Falha na persistência ou sincronização de estado | RF14, R08 | 6 | 4 | 4 | 96 | Teste de status — mudança manual deve ser persistida e refletida imediatamente | |
| F25 | Resolver conflitos entre status automático e manual | Sistema sobrescreve incorretamente status manual ou automático sem regra definida | Estados inconsistentes; perda de confiabilidade no sistema | Ausência de regra de precedência entre atualizações automáticas e manuais | RF14, R08 | 8 | 3 | 5 | 120 | Teste de conflito — sistema deve aplicar regra clara (ex.: manual tem prioridade) | |
| F26 | Garantir acesso seguro via autenticação com token | Sistema permite acesso com token inválido, expirado ou malformado | Acesso não autorizado a dados sensíveis; quebra de segurança e privacidade | Validação de token inexistente ou incorreta no backend | RF2, RNF01, RNF02 | 9 | 4 | 3 | 108 | Teste de autenticação — requisição com token inválido deve retornar HTTP 401 e acesso negado |
| F27 | Gerenciar corretamente tarefas recorrentes (criação e edição) | Sistema não gera tarefas recorrentes corretamente ou não atualiza instâncias futuras após edição | Falha na execução de rotinas de cuidado; tarefas perdidas ou inconsistentes | Lógica de recorrência mal implementada ou ausência de sincronização entre instâncias | RF9, RNF07 | 7 | 5 | 4 | 140 | Teste de recorrência — tarefas devem ser geradas e atualizadas corretamente conforme configuração |
| F28 | Garantir consistência no status de tarefas (manual vs automático) | Sistema não resolve corretamente conflitos entre atualização manual e automática de status | Estado inconsistente da tarefa; confusão para cuidadores; execução incorreta de atividades | Ausência de regra de prioridade ou controle de concorrência | RF14, RNF08 | 6 | 5 | 5 | 150 | Teste de consistência de status — sistema deve definir corretamente o estado final da tarefa em caso de conflito |
| F29 | Permitir alteração manual de status da tarefa com persistência correta | Alteração manual de status não é salva ou não é refletida corretamente no sistema | Usuário perde controle sobre o acompanhamento das tarefas; interface inconsistente | Falha na persistência ou atualização de estado no banco de dados | RF14, RNF08 | 6 | 4 | 4 | 96 | Teste de atualização de status — mudança manual deve ser persistida e refletida corretamente |
| F30 | Validar intervalos e parâmetros de recorrência de tarefas | Sistema aceita configurações inválidas de recorrência (ex.: intervalos negativos ou inconsistentes) | Geração incorreta de tarefas; sobrecarga ou ausência de tarefas importantes | Falta de validação de entrada para parâmetros de recorrência | RF9, RNF07 | 5 | 4 | 4 | 80 | Teste de validação de recorrência — parâmetros inválidos devem ser rejeitados |
| F31 | Manter sessão autenticada válida durante uso do sistema | Sistema permite continuidade de uso com token expirado | Acesso indevido a dados sensíveis; risco de segurança e privacidade | Falha na verificação de expiração do token a cada requisição | RF2, RNF01, RNF02 | 9 | 4 | 4 | 144 | Teste de autenticação — expiração de token deve invalidar sessão e exigir novo login |
| F32 | Evitar duplicidade na criação de tarefas | Sistema permite criação simultânea de tarefas idênticas | Duplicidade de tarefas; confusão para cuidadores; execução redundante de atividades | Ausência de controle de idempotência ou validação de duplicidade | RF9, RNF05 | 6 | 5 | 5 | 150 | Teste de concorrência — múltiplas requisições simultâneas não devem gerar tarefas duplicadas |
| F33 | Garantir consistência em operações de edição de tarefas | Sistema persiste parcialmente alterações após falha durante edição | Dados inconsistentes; perda de integridade da tarefa | Ausência de controle transacional (rollback) | RF9, RNF06 | 7 | 4 | 4 | 112 | Teste de transação — falha durante edição deve acionar rollback e manter estado anterior |
| F34 | Controlar concorrência em acesso e edição de tarefas | Sistema não gerencia acessos simultâneos à mesma tarefa | Sobrescrita de dados; perda de informações; inconsistência entre usuários | Ausência de controle de concorrência (lock otimista/pessimista) | RF13, RNF06 | 7 | 5 | 5 | 175 | Teste de concorrência — sistema deve tratar conflitos de edição simultânea corretamente |
| F35 | Validar tamanho máximo de arquivos no upload | Sistema aceita arquivos acima do limite permitido | Sobrecarga de armazenamento; falhas de desempenho; possível indisponibilidade | Validação de tamanho ausente no backend | RF18, RNF12 | 5 | 4 | 4 | 80 | Teste de validação — upload de arquivos acima do limite deve ser rejeitado |
---

### **Classificação dos modos de falha por zona**

#### 🔴 **Alto risco (RPN > 100):**
- F1 — Medicamento sem campos obrigatórios (RPN = 216)  
- F2 — Notificação não disparada (RPN = 192)  
- F3 — Acesso sem autenticação (RPN = 180)  
- F4 — Recorrência não gerada (RPN = 135)  
- F5 — Status não atualizado automaticamente (RPN = 128)  
- F6 — Tarefa salva sem responsável (RPN = 112)  
- F7 — Exclusão indevida por membro comum (RPN = 105)  
- F8 — Exportação com dados corrompidos (RPN = 105)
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

- F26 — Acesso com token inválido permitido (RPN = 108)  
- F27 — Falha na geração/edição de tarefas recorrentes (RPN = 140)  
- F28 — Conflito não resolvido entre status manual e automático (RPN = 150)
- F31 — Token expirado ainda aceito (RPN = 144)  
- F32 — Criação duplicada de tarefas (RPN = 150)  
- F33 — Falha sem rollback em edição (RPN = 112)  
- F34 — Concorrência não tratada (RPN = 175)      

#### 🟡 **Médio risco (RPN 50–100):**
- F9 — Histórico mutável (RPN = 96)  
- F10 — Upload de formato inválido aceito (RPN = 80)
- F29 — Alteração manual de status não persistida corretamente (RPN = 96)  
- F21 — Acesso com token inválido (RPN = 108) — Médio risco  
- F22 — Falha na geração de tarefas recorrentes (RPN = 140) — Médio risco  
- F23 — Edição não refletida em tarefas recorrentes futuras (RPN = 120) — Médio risco  
- F25 — Conflito entre status automático e manual (RPN = 120) — Médio risco  
- F30 — Parâmetros inválidos de recorrência aceitos (RPN = 80)    
- F35 — Upload acima do limite permitido (RPN = 80)  

#### 🟢 **Baixo risco (RPN < 50):**
- F24 — Falha na alteração manual de status da tarefa (RPN = 36) — Baixo risco  
