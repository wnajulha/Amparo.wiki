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
