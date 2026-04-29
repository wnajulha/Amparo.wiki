<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Resumo Priorizado das Ações de Controle</h2>
<div class="overflow-x-auto w-full px-2 mb-6">
Prioridade | Código | Modo de Falha | RPN | Referência | Teste
-- | -- | -- | -- | -- | --
1 | TC-01 | Medicamento sem campos obrigatórios | 216 | RF9, R04 | Validação de campos obrigatórios na criação de tarefa
2 | TC-02 | Notificação não disparada | 192 | RF15, R11, RNF10 | Disparo de notificação push por proximidade de horário
3 | TC-03 | Acesso sem autenticação | 180 | RF2, RNF01, RNF02 | Proteção de rotas e autenticação obrigatória
4 | TC-04 | Recorrência não gerada | 135 | RF9, R07 | Geração automática de instâncias recorrentes
5 | TC-05 | Status não atualizado automaticamente | 128 | RF14, R08 | Transição automática de status: Atrasada e Perdida
6 | TC-06 | Tarefa salva sem responsável | 112 | RF9, R04, R09 | Bloqueio de tarefa sem responsável associado
7 | TC-07 | Exclusão indevida por membro comum | 105 | RF17, R05 | Controle de acesso para exclusão de tarefas
8 | TC-08 | Exportação com dados corrompidos | 105 | RF19, RNF13 | Integridade na exportação de documentos médicos
9 | TC-09 | Histórico mutável | 96 | R10, RNF06 | Imutabilidade do histórico de tarefas
10 | TC-10 | Upload de formato inválido aceito | 80 | RF18, R12, RNF12 | Validação de formato no upload de documentos

</div><!--EndFragment-->
</body>
</html>



<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Resumo Priorizado das Ações de Controle Adicionais (TC-11 a TC-20)</h2>
<div class="overflow-x-auto w-full px-2 mb-6">
Prioridade | Código | Modo de Falha | RPN | Referência | Teste
-- | -- | -- | -- | -- | --
1 | TC-13 | Idoso cadastrado sem campos obrigatórios | 160 | RF5, R02 | Campos obrigatórios no cadastro do idoso
2 | TC-16 | Dados do idoso visíveis para família errada | 135 | RF7, RNF02, RNF03 | Isolamento de dados do idoso por família
3 | TC-17 | Exclusão física no lugar de lógica | 126 | RF3, RNF07 | Exclusão lógica com possibilidade de recuperação
4 | TC-11 | Cadastro com e-mail inválido ou senha fraca | 120 | RF1, R01 | Validação de e-mail e senha no cadastro
5 | TC-14 | Família sem administrador | 120 | RF8, R03 | Integridade administrativa da família
6 | TC-12 | Família criada sem idoso ou responsável | 112 | RF8, R01 | Composição mínima obrigatória da família
7 | TC-20 | Documento não exibido inline | 100 | RF20, R12, RNF08 | Visualização nativa de documentos na interface
8 | TC-18 | Remoção de responsável não persistida | 96 | RF13, R09 | Persistência na remoção de responsável
9 | TC-15 | Membro cria tipo de tarefa indevido | 60 | RF10, R06 | Permissão de criação de novos tipos de tarefa
10 | TC-19 | Filtro do histórico incorreto | 60 | RF12, R10 | Filtragem do histórico por status, frequência e responsável

</div><!--EndFragment-->
</body>
</html>