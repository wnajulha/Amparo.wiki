# Modelagem

**Objetivo do Teste:** Comprovar que o fluxo de cadastro de um novo usuário está funcionando corretamente, desde a navegação inicial até o preenchimento do formulário.

**Pré-condições:** Aplicativo recém-lançado (estado limpo) exibindo a tela inicial de Login.

**Passos de Execução:** 
1. Clicar no botão para ir para a tela de cadastro.
2. Preencher os campos "Nome", "E-mail" e "Senha".
3. Clicar no botão de criar conta.

**Critério de Aceitação (Validação):** O aplicativo deve permitir o preenchimento fluido de todos os campos de texto nativos e seguros (senha), culminando no acionamento do botão final de criação de conta sem travamentos.

# Implementação

O fluxo localiza os elementos em tela através de seus Accessibility Identifiers (app.buttons["registerButton"], app.textFields["nameField"]). A checagem de prontidão da tela é feita via XCTAssertTrue com waitForExistence antes de iniciar a digitação (typeText()). O campo de senha é acessado de forma dedicada através da coleção secureTextFields do XCUITest para lidar com a ofuscação de texto.

<img width="1083" height="580" alt="image" src="https://github.com/user-attachments/assets/bc3ce1e3-4e44-41db-a311-b48a09f36407" />

# Resultados

Status Final: Aprovado (Passou com sucesso).

Comportamento Observado: O robô navegou perfeitamente para o sheet de registro, preencheu todos os dados simulando o teclado do usuário e acionou o botão de envio sem erros.

<img width="1184" height="578" alt="image" src="https://github.com/user-attachments/assets/3db64648-8469-4a79-aab0-b364289898b8" />
