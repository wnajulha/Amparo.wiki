# Modelagem
- **Objetivo do Teste**: Avaliar se o usuário consegue descartar (cancelar) a operação de adicionar tarefa utilizando o botão de fechar "X".
- **Pré-condições**: Modal de "Nova Tarefa" deve estar visível acima da "Agenda".
- **Passos de Execução**:
  1. Realizar todo o fluxo de abertura da modal de tarefa.
  2. Acionar o toque no botão "X" (fechar).
  3. Aguardar a animação nativa do iOS (dismiss sheet).
- **Critério de Aceitação (Validação)**: A listagem da Agenda precisa voltar ao foco primário e o botão de "Adicionar" original precisar estar disponível (`isHittable`) novamente.

# Implementação
A tag de acessibilidade `"closeCreateTaskButton"` foi adicionada na imagem do `xmark` dentro de `CreateTaskView.swift`. O script aguarda esse botão existir, o aciona e entra num estado de pausa de 2 segundos (`sleep(2)`) para não antecipar a leitura da tela anterior durante o frame da animação. Ao fim do período, testa a propriedade `.isHittable` do fundo.

# Resultados
- **Status Final**: Aprovado (Passou com sucesso).
- **Comportamento Observado**: O fluxo de fechar é contínuo e obedece corretamente o ciclo de vida do SwiftUI sem deixar "views fantasmas" obstruindo a interação com a lista original.

<img width="671" height="568" alt="image" src="https://github.com/user-attachments/assets/70d16da6-9cef-4c6f-94b2-c011d90b5b13" />
