# Modelagem
- **Objetivo do Teste**: Verificar se a modal do gerenciador de arquivos (file picker) é aberta corretamente quando o usuário interage com a funcionalidade de enviar documento.
- **Pré-condições**: O aplicativo deve iniciar sua execução de UI a partir do estado não-logado.
- **Passos de Execução**:
  1. Realizar login clicando no botão "Entrar como visitante".
  2. Selecionar a aba "Docs" na barra de navegação inferior.
  3. Clicar na zona/botão de "Enviar documento".
- **Critério de Aceitação (Validação)**: A modal do sistema deve aparecer sobrepondo a tela inicial. Isso é confirmado testando a existência do botão de "Cancelar" (ou equivalente) que surge junto com a nova tela.

# Implementação
O teste foi construído com a biblioteca `XCTest` em Swift, utilizando `XCUIApplication()` para interagir com a interface. O acesso aos botões se deu pelas APIs de acessibilidade (`app.buttons` e identificadores dedicados, como o `.accessibilityIdentifier("addDocButton")` que inserimos). Para validação, utilizou-se a asserção `XCTAssertTrue` em conjunto com a função de assincronicidade `waitForExistence(timeout:)`, dando o tempo exato para o botão de "Cancelar" da modal se apresentar na árvore visual do aplicativo.

# Resultados
- **Status Final**: Aprovado (Passou com sucesso).
- **Comportamento Observado**: O robô de teste conseguiu navegar fluidamente até a aba de documentos, acionar a subida da tela de modal de envio e validar a exposição dos elementos dessa modal, confirmando que a tela reage adequadamente à intenção do usuário de abrir os documentos.

<img width="668" height="523" alt="image" src="https://github.com/user-attachments/assets/1f23bce9-2656-4d00-89c1-a0ba7e77e1b3" />
