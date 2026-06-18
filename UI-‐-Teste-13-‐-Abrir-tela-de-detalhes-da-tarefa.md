# Modelagem
- **Objetivo do Teste**: Certificar-se de que o card de um remédio ou atividade roteia o aplicativo para uma página dedicada aos detalhes, exibindo os dados completos.
- **Pré-condições**: Usuário logado na "Agenda" que tenha visualização sobre tarefas na lista (neste caso, "Losartana 50mg").
- **Passos de Execução**:
  1. Interagir com a lista e identificar o card da tarefa pelo título.
  2. Tocar na célula do remédio.
- **Critério de Aceitação (Validação)**: O aplicativo deve sofrer transição (`NavigationLink`) para a próxima página e a nova barra de navegação (`NavigationBar`) tem que apresentar o nome da medicação no topo.

# Implementação
A interação não ocorre diretamente num objeto de Botão, mas num bloco de texto `app.staticTexts["Losartana 50mg"]` que encontra o card. Como o Swift converte `NavigationLink` em superfícies clicáveis, simular o `tap()` sobre o texto é suficiente. Depois, a `assertiva` avalia se a barra de navegação (`app.navigationBars["Losartana 50mg"]`) foi carregada com aquele mesmo título dinâmico, garantindo que saímos da tela principal.

# Resultados
- **Status Final**: Aprovado (Passou com sucesso).
- **Comportamento Observado**: A rota foi invocada e o usuário foi direcionado para a `TaskDetailView` corretamente. A navegação preserva as propriedades e não houve quebras de layout na chamada.

<img width="678" height="509" alt="image" src="https://github.com/user-attachments/assets/79b52ce3-d40b-4e36-8dec-fefac6f3f921" />
