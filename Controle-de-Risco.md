# Controle de Risco – Sistema Amparo

## Teste 1 – Validação de campos obrigatórios
- **Descrição:** Verificar se o sistema impede criação de tarefa de medicamento sem campos obrigatórios.
- **Modo de falha relacionado:** F1
- **Referência:** RF9, RNF02

## Teste 2 – Validação de formato dos campos
- **Descrição:** Garantir que dose e horário estejam em formato válido.
- **Modo de falha relacionado:** F1
- **Referência:** RF9, RNF02

## Teste 3 – Disparo de notificação
- **Descrição:** Validar envio de notificação próximo ao horário da tarefa.
- **Modo de falha relacionado:** F2
- **Referência:** RF15, RNF10

## Teste 4 – Persistência da notificação
- **Descrição:** Verificar se notificações não são perdidas mesmo após reinício do sistema.
- **Modo de falha relacionado:** F2
- **Referência:** RF15, RNF10

## Teste 5 – Acesso sem autenticação
- **Descrição:** Garantir que rotas protegidas não sejam acessadas sem login.
- **Modo de falha relacionado:** F3
- **Referência:** RF2, RNF01

## Teste 6 – Acesso com autenticação válida
* **Descrição:** Validar que usuário autenticado acessa corretamente o sistema.
* **Modo de falha relacionado:** F3
* **Referência:** RF2, RNF01

## Teste 7 – Geração de recorrência
* **Descrição:** Verificar criação automática de tarefas recorrentes.
* **Modo de falha relacionado:** F4
* **Referência:** RF9, RNF05

## Teste 8 – Frequência da recorrência
* **Descrição:** Validar se periodicidade (diária/semanal) está correta.
* **Modo de falha relacionado:** F4
* **Referência:** RF9

## Teste 9 – Atualização automática de status
* **Descrição:** Verificar mudança automática para "Atrasada" ou "Perdida".
* **Modo de falha relacionado:** F5
* **Referência:** RF14

## Teste 10 – Persistência do status
* **Descrição:** Validar se status atualizado permanece salvo.
* **Modo de falha relacionado:** F5
* **Referência:** RF14

## Teste 11 – Validação de responsável
- **Descrição:** Garantir que tarefas não sejam criadas sem responsável.
- **Modo de falha relacionado:** F6
- **Referência:** RF9, RF13

## Teste 12 – Atribuição correta de responsável
- **Descrição:** Validar associação correta do responsável à tarefa.
- **Modo de falha relacionado:** F6
- **Referência:** RF13

## Teste 13 – Exclusão por administrador
- **Descrição:** Verificar que admin consegue excluir tarefas.
- **Modo de falha relacionado:** F7
- **Referência:** RF17, RNF03

## Teste 14 – Bloqueio de exclusão indevida
- **Descrição:** Garantir que membro comum não exclua tarefas.
- **Modo de falha relacionado:** F7
- **Referência:** RF17, RNF03

## Teste 15 – Exportação de documentos
- **Descrição:** Validar que arquivo exportado mantém integridade.
- **Modo de falha relacionado:** F8
- **Referência:** RF19, RNF13

## Teste 16 - Verificação de formato no download
- **Descrição:** Validar que o arquivo exportado é gerado no formato correto e sem perda de dados.
- **Modo de falha relacionado: ** F8
- **Referência:** RF19, RNF 13

## Teste 17 - Imutabilidade do histórico
- **Descrição:** Verificar que registros do histórico de tarefas não podem ser editados ou excluídos após gravação.
- **Modo de falha relacionado: ** F9
- **Referência:** R10, RNF06

## Teste 18 - Integridade do histórico
- **Descrição:** Validar que todas as alterações de tarefas são registradas corretamente no histórico.
- **Modo de falha relacionado: ** F9
- **Referência:** R10, RNF06

## Teste 19 - Validação de formato no upload
- **Descrição:** Verificar que o sistema rejeita arquivos em formatos não suportados como .docx e .mp4.
- **Modo de falha relacionado: ** F10
- **Referência:** RF18, R12, RNF12

## Teste 20 - Validação de tipo MIME no backend
- **Descrição:** Validar que a verificação de formato do arquivo é feita no backend e não apenas no frontend.
- **Modo de falha relacionado: ** F10
- **Referência:** RF18, R12, RNF12