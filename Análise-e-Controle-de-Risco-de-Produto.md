<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Escala de pontuação:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Severidade (S):</strong> 1 (sem impacto) → 10 (catastrófico para o usuário)</li>
<li class="whitespace-normal break-words pl-2"><strong>Ocorrência (O):</strong> 1 (extremamente improvável) → 10 (praticamente certo)</li>
<li class="whitespace-normal break-words pl-2"><strong>Detecção (D):</strong> 1 (falha facilmente detectável) → 10 (impossível de detectar antes de afetar o usuário)</li>
<li class="whitespace-normal break-words pl-2"><strong>RPN = S × O × D</strong> — quanto maior, maior a prioridade de ação</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Tabela FMEA — Sistema Amparo</h2>
<div class="overflow-x-auto w-full px-2 mb-6">
# 📊 Tabela FMEA – Sistema Amparo

| ID | Função do Sistema | Modo de Falha | Efeito da Falha | Causa Potencial | Referência | S | O | D | RPN | Ação de Controle Proposta |
|----|------------------|--------------|----------------|----------------|------------|---|---|---|-----|---------------------------|
| F1 | Registrar tarefa de medicamento para o idoso | Sistema salva a tarefa sem exigir campos obrigatórios: horário, dose e quantidade de doses | Idoso pode deixar de receber o medicamento correto no horário correto, gerando risco grave à saúde | Validação de campos obrigatórios ausente ou incompleta no backend, contrariando a R04 | RF9, R04 | 9 | 4 | 6 | 216 | Teste de validação de campos obrigatórios na criação de tarefa de medicamento |
| F2 | Enviar notificação ao se aproximar o horário de uma tarefa | Notificação não é disparada quando a tarefa se aproxima do horário agendado | Membro responsável não é alertado; tarefa é esquecida; cuidado ao idoso falha | Falha no módulo de alertas proativos ou gatilho não configurado corretamente, violando RNF10 | RF15, R11, RNF10 | 8 | 4 | 6 | 192 | Teste de disparo de notificação push ao se aproximar o horário da tarefa |
| F3 | Exigir autenticação para acesso às funcionalidades restritas | Sistema permite acesso a dados da família e do idoso sem sessão autenticada válida | Dados sensíveis e médicos do idoso expostos a terceiros; violação de privacidade e segurança | Ausência de middleware de autenticação em rotas protegidas, violando RNF01 e RNF02 | RF2, RNF01, RNF02 | 9 | 4 | 5 | 180 | Teste de proteção de rotas — acesso sem token válido deve retornar HTTP 401 ou 403 |
| F4 | Gerar recorrência automática de tarefas diárias, semanais e mensais | Tarefa marcada como recorrente não gera as instâncias futuras nos períodos configurados | Rotina do idoso não é acompanhada nos ciclos seguintes; omissão de medicamentos, consultas ou exames | Bug na lógica de scheduler ou ausência de execução do job de recorrência, contrariando R07 | RF9, R07 | 9 | 5 | 3 | 135 | Teste de recorrência — verificar geração automática das instâncias nos intervalos diário, semanal e mensal |
| F5 | Alterar status da tarefa automaticamente conforme prazo de tolerância | Sistema não altera o status para "Atrasada" ou "Perdida" quando o prazo é ultrapassado | Família não percebe que tarefa foi perdida; falha no cuidado não é registrada sem intervenção manual | Lógica de transição de status automática ausente ou com erro no agendador de verificação, violando R08 | RF14, R08 | 8 | 4 | 4 | 128 | Teste de transição de status — tarefa expirada deve ser marcada como "Atrasada" e depois "Perdida" automaticamente |
| F6 | Salvar tarefa somente com todos os campos obrigatórios preenchidos | Tarefa é persistida sem que o campo "Responsável" esteja associado | Tarefa fica sem dono; nenhum membro se responsabiliza pelo cuidado ao idoso | Campo de responsável não validado como obrigatório, violando R04 e R09 (mínimo de 1 responsável) | RF9, R04, R09 | 7 | 4 | 4 | 112 | Teste de integridade — submissão de tarefa sem responsável deve ser bloqueada |
| F7 | Restringir exclusão de tarefa ao criador ou ao administrador | Membro comum sem permissão de administrador consegue excluir tarefa criada por outro membro | Perda de dados de cuidado; histórico corrompido; violação da hierarquia de permissões definida em R05 | Controle de acesso baseado em perfil (RBAC) não aplicado na rota de exclusão de tarefa | RF17, R05 | 7 | 5 | 3 | 105 | Teste de controle de acesso — membro comum não deve conseguir excluir tarefa de terceiros |
| F8 | Exportar documento médico sem perda ou corrupção de dados | Arquivo exportado apresenta dados corrompidos, incompletos ou diferentes do documento original | Família compartilha informações médicas incorretas com profissionais de saúde; risco direto ao idoso | Processo de exportação sem verificação de integridade antes do download, violando RNF13 | RF19, RNF13 | 7 | 3 | 5 | 105 | Teste de integridade de exportação — arquivo baixado deve ser idêntico ao original armazenado |
| F9 | Garantir imutabilidade do histórico de tarefas após registro | Sistema permite que registros do histórico sejam alterados ou excluídos após sua gravação | Perda de rastreabilidade dos cuidados prestados; log de auditoria comprometido, violando RNF06 | Ausência de restrição de escrita na tabela de histórico; endpoint sem bloqueio de exclusão | R10, RNF06 | 8 | 3 | 4 | 96 | Teste de imutabilidade — tentativa de editar ou excluir registro do histórico deve retornar erro |
| F10 | Importar documentos médicos somente nos formatos suportados (PDF, PNG, CSV) | Sistema aceita upload de arquivo em formato não suportado (ex.: .docx, .mp4) sem exibir erro | Documento inválido é armazenado; impossível visualizar ou exportar corretamente posteriormente | Validação de tipo MIME ausente ou feita apenas no frontend, sem verificação no backend | RF18, R12, RNF12 | 5 | 4 | 4 | 80 | Teste de validação de formato — upload de arquivo em formato não suportado deve ser rejeitado |

</div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Classificação dos modos de falha por zona</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🔴 Alto risco (RPN &gt; 100):</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">F1 — Medicamento sem campos obrigatórios (RPN = 216)</li>
<li class="whitespace-normal break-words pl-2">F2 — Notificação não disparada (RPN = 192)</li>
<li class="whitespace-normal break-words pl-2">F3 — Acesso sem autenticação (RPN = 180)</li>
<li class="whitespace-normal break-words pl-2">F4 — Recorrência não gerada (RPN = 135)</li>
<li class="whitespace-normal break-words pl-2">F5 — Status não atualizado automaticamente (RPN = 128)</li>
<li class="whitespace-normal break-words pl-2">F6 — Tarefa salva sem responsável (RPN = 112)</li>
<li class="whitespace-normal break-words pl-2">F7 — Exclusão indevida por membro comum (RPN = 105)</li>
<li class="whitespace-normal break-words pl-2">F8 — Exportação com dados corrompidos (RPN = 105)</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🟡 Médio risco (RPN 50–100):</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">F9 — Histórico mutável (RPN = 96)</li>
<li class="whitespace-normal break-words pl-2">F10 — Upload de formato inválido aceito (RPN = 80)</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>🟢 Baixo risco (RPN &lt; 50):</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Nenhum modo de falha identificado nesta zona para o escopo atual.</li></ul><!--EndFragment-->
</body>
</html>