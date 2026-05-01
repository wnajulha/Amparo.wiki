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

## Teste 16 - Criação de tarefa com campos obrigatórios faltando
- **Descrição:** Verificar criação de tarefa com campos obrigatórios faltando, garantindo que o sistema bloqueia e exibe mensagem de erro.
- **Modo de falha relacionado:** F8
- **Referência:** RF9, RNF04

## Teste 17 - Inserção de valores inválidos
- **Descrição:** Testar inserção de valores inválidos como dose negativa, verificando que o sistema rejeita e exibe mensagem de erro.
- **Modo de falha relacionado:** F9
- **Referência:** R9, RNF04

## Teste 18 - Envio de notificação no horário correto
- **Descrição:** Validar envio de notificação no horário correto, verificando que o disparo ocorre no momento configurado da tarefa.
- **Modo de falha relacionado:** F9
- **Referência:** RF15, R11, RNF10

## Teste 19 - Notificação com dispositivo offline
- **Descrição:** Testar notificação com dispositivo offline, verificando que o sistema enfileira e envia ao reconectar.
- **Modo de falha relacionado:** F10
- **Referência:** RF15, RNF10

## Teste 20 - Acesso com sessão expirada
- **Descrição:** Testar acesso com sessão expirada, verificando que o sistema bloqueia e redireciona para a tela de login.
- **Modo de falha relacionado:** F10
- **Referência:** RF2, RNF01, RNF02


## Teste 21 – Acesso com token inválido
- *Descrição:* Validar acesso com token inválido, verificando que o sistema retorna HTTP 401 e nega o acesso.
- *Modo de falha relacionado:* F11
- *Referência:* RF2, RNF01, RNF02

## Teste 22 – Geração automática de tarefas recorrentes
- *Descrição:* Verificar geração automática de tarefas recorrentes nos intervalos diário, semanal e mensal configurados.
- *Modo de falha relacionado:* F11
- *Referência:* RF9, R07

## Teste 23 – Edição de tarefa recorrente já criada
- *Descrição:* Testar edição de tarefa recorrente já criada, verificando que as instâncias futuras são atualizadas corretamente.
- *Modo de falha relacionado:* F12
- *Referência:* RF9, R07

## Teste 24 – Alteração manual de status da tarefa
- *Descrição:* Testar alteração manual de status da tarefa, verificando que a mudança é salva e refletida corretamente.
- *Modo de falha relacionado:* F12
- *Referência:* RF14, R08

## Teste 25 – Conflito entre status automático e manual
- *Descrição:* Validar conflito entre status automático e manual, verificando que o sistema resolve corretamente a situação.
- *Modo de falha relacionado:* F13
- *Referência:* RF14, R08

## Teste 26 – Criação de tarefa sem responsável
- *Descrição:* Testar criação de tarefa sem responsável, verificando que o sistema bloqueia o salvamento e exibe mensagem de erro.
- *Modo de falha relacionado:* F13
- *Referência:* RF9, R04, R09

## Teste 27 – Alteração e remoção de responsável
- *Descrição:* Verificar alteração e remoção de responsável da tarefa, garantindo que as mudanças são persistidas corretamente.
- *Modo de falha relacionado:* F14
- *Referência:* RF13, R09

## Teste 28 – Exclusão de tarefa por usuário sem permissão
- *Descrição:* Testar exclusão de tarefa por usuário sem permissão, verificando que o sistema retorna erro 403 e bloqueia a ação.
- *Modo de falha relacionado:* F14
- *Referência:* RF17, R05

## Teste 29 – Exportação de documento com muitos dados
- *Descrição:* Validar exportação de documento com muitos dados, verificando que o arquivo gerado mantém integridade e completude.
- *Modo de falha relacionado:* F15
- *Referência:* RF19, RNF13

## Teste 30 – Upload de arquivo com conteúdo corrompido
- *Descrição:* Testar upload de arquivo com conteúdo corrompido, verificando que o sistema rejeita ou sinaliza o erro adequadamente.
- *Modo de falha relacionado:* F15
- *Referência:* RF18, R12, RNF12

## Teste 31 -- Expiração de token durante uso

-   **Descrição:** Validar comportamento do sistema quando o token
    expira durante uma operação ativa, verificando que o usuário é
    deslogado ou solicitado a reautenticar.
-   **Modo de falha relacionado:** F11
-   **Referência:** RF2, RNF01, RNF02

## Teste 32 -- Criação simultânea de tarefas duplicadas

-   **Descrição:** Testar criação simultânea de tarefas idênticas por
    múltiplas requisições, verificando se o sistema evita duplicidade
    indevida.
-   **Modo de falha relacionado:** F12
-   **Referência:** RF9, RNF05

## Teste 33 -- Consistência após falha em operação de edição

-   **Descrição:** Validar que, ao ocorrer falha durante edição de
    tarefa, o sistema mantém os dados consistentes (rollback adequado).
-   **Modo de falha relacionado:** F12
-   **Referência:** RF9, RNF06

## Teste 34 -- Acesso concorrente à mesma tarefa

-   **Descrição:** Testar acesso e edição simultânea da mesma tarefa por
    usuários diferentes, verificando como o sistema lida com
    concorrência.
-   **Modo de falha relacionado:** F13
-   **Referência:** RF13, RNF06

## Teste 35 -- Limite de tamanho em upload de arquivos

-   **Descrição:** Validar upload de arquivos que excedem o tamanho
    máximo permitido, verificando que o sistema bloqueia e retorna erro
    apropriado.
-   **Modo de falha relacionado:** F15
-   **Referência:** RF18, RNF12
