# Modelagem
- **Objetivo do Teste**: Garantir que o botão no canto superior direito ("+") da tela "Agenda" abre o formulário de "Nova Tarefa".
- **Pré-condições**: O usuário deve estar na aba "Agenda".
- **Passos de Execução**:
  1. Localizar o botão de "Adicionar" (ícone plus) posicionado no cabeçalho.
  2. Clicar no botão.
- **Critério de Aceitação (Validação)**: A tela sobreposta de criação da tarefa deve aparecer. Isso é testado verificando se o botão com ícone de "X" da nova modal passa a existir na árvore de elementos.

# Implementação
No arquivo de design system (`HeaderNavigationComponent.swift`), injetamos o metadado `.accessibilityIdentifier("headerTrailingButton")` no botão para ser rastreável. O `XCTest` busca por esse identificador explícito e simula o `tap()`. A validação é feita checando se um outro botão (`closeCreateTaskButton`) surgiu, provando o aparecimento do novo formulário.

# Resultados
- **Status Final**: Aprovado (Passou com sucesso).
- **Comportamento Observado**: A view sobreposta de "Nova Tarefa" desliza corretamente de baixo para cima quando a ação é disparada na Agenda.

<img width="676" height="467" alt="image" src="https://github.com/user-attachments/assets/27483efc-42fc-46eb-aac5-b471f11a1e67" />
