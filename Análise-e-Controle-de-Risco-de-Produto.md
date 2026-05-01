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
| F26 | Garantir acesso seguro via autenticação com token | Sistema permite acesso com token inválido, expirado ou malformado | Acesso não autorizado a dados sensíveis; quebra de segurança e privacidade | Validação de token inexistente ou incorreta no backend | RF2, RNF01, RNF02 | 9 | 4 | 3 | 108 | Teste de autenticação — requisição com token inválido deve retornar HTTP 401 e acesso negado |
| F27 | Gerenciar corretamente tarefas recorrentes (criação e edição) | Sistema não gera tarefas recorrentes corretamente ou não atualiza instâncias futuras após edição | Falha na execução de rotinas de cuidado; tarefas perdidas ou inconsistentes | Lógica de recorrência mal implementada ou ausência de sincronização entre instâncias | RF9, RNF07 | 7 | 5 | 4 | 140 | Teste de recorrência — tarefas devem ser geradas e atualizadas corretamente conforme configuração |
| F28 | Garantir consistência no status de tarefas (manual vs automático) | Sistema não resolve corretamente conflitos entre atualização manual e automática de status | Estado inconsistente da tarefa; confusão para cuidadores; execução incorreta de atividades | Ausência de regra de prioridade ou controle de concorrência | RF14, RNF08 | 6 | 5 | 5 | 150 | Teste de consistência de status — sistema deve definir corretamente o estado final da tarefa em caso de conflito |
| F29 | Permitir alteração manual de status da tarefa com persistência correta | Alteração manual de status não é salva ou não é refletida corretamente no sistema | Usuário perde controle sobre o acompanhamento das tarefas; interface inconsistente | Falha na persistência ou atualização de estado no banco de dados | RF14, RNF08 | 6 | 4 | 4 | 96 | Teste de atualização de status — mudança manual deve ser persistida e refletida corretamente |
| F30 | Validar intervalos e parâmetros de recorrência de tarefas | Sistema aceita configurações inválidas de recorrência (ex.: intervalos negativos ou inconsistentes) | Geração incorreta de tarefas; sobrecarga ou ausência de tarefas importantes | Falta de validação de entrada para parâmetros de recorrência | RF9, RNF07 | 5 | 4 | 4 | 80 | Teste de validação de recorrência — parâmetros inválidos devem ser rejeitados |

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
- F26 — Acesso com token inválido permitido (RPN = 108)  
- F27 — Falha na geração/edição de tarefas recorrentes (RPN = 140)  
- F28 — Conflito não resolvido entre status manual e automático (RPN = 150)    

#### 🟡 **Médio risco (RPN 50–100):**
- F9 — Histórico mutável (RPN = 96)  
- F10 — Upload de formato inválido aceito (RPN = 80)
- F29 — Alteração manual de status não persistida corretamente (RPN = 96)  
- F30 — Parâmetros inválidos de recorrência aceitos (RPN = 80)    

#### 🟢 **Baixo risco (RPN < 50):**
- Nenhum modo de falha identificado nesta zona para o escopo atual.