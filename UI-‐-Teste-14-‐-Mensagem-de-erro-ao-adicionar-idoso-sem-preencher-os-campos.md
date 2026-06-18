# Modelagem
- **Objetivo do Teste**: Assegurar que a regra de negócios de validação de formulário funcione corretamente na camada de apresentação; o aplicativo deve reter o usuário na tela e disparar uma mensagem de alerta caso ele tente criar o perfil de um idoso sem inserir os dados mínimos.
- **Pré-condições**: Aplicativo iniciado, acesso de visitante ativo e o foco na aba "Família".
- **Passos de Execução**:
  1. Acessar a página da "Família" pela barra de navegação inferior.
  2. Acionar o botão superior de "Adicionar" idoso ("+").
  3. Com a nova modal aberta, clicar diretamente no botão de rodapé "Salvar e Continuar", sem preencher nenhuma informação (deixando todos os campos vazios).
- **Critério de Aceitação (Validação)**: A submissão deve ser barrada pelo cliente, o formulário não se fecha e o texto com a mensagem de validação "Preencha todos os campos obrigatórios" deve ser renderizado e visível na tela.

# Implementação
A simulação foi projetada dentro do `XCTest`, injetando a tag `.accessibilityIdentifier("addElderlyButton")` no arquivo da view da listagem familiar para isolar o evento de toque (`tap()`) em cima desse elemento dinâmico. O `XCUIApplication` localiza a janela resultante e aciona o subcomponente `app.buttons["Salvar e Continuar"]`. A etapa de checagem do teste procura explicitamente um rótulo do tipo `.staticText` que incorpore a mensagem textual de erro, e espera sua aparição na tela num período de tolerância (`waitForExistence(timeout: 5)`).

# Resultados
- **Status Final**: Aprovado (Passou com sucesso).
- **Comportamento Observado**: A tentativa de salto de página com um modelo vazio foi interceptada com sucesso. A validação impediu a chamada final, mantendo o usuário na view de cadastro e emitindo feedback visual na tela conforme esperado, certificando a consistência dos dados que vão para o backend.

<img width="674" height="606" alt="image" src="https://github.com/user-attachments/assets/a16edb36-fd6d-481a-86ee-68e167dc49c2" />
