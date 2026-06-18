# Modelagem
- **Objetivo do Teste**: Comprovar a estabilidade da navegação base do aplicativo, garantindo que o usuário consegue transitar livremente entre as telas principais através da barra de navegação inferior (Tab Bar).
- **Pré-condições**: Aplicativo iniciado, acesso de visitante ativo e barra de navegação disponível na parte inferior da tela.
- **Passos de Execução**:
  1. Identificar o componente `app.tabBars`.
  2. Sequencialmente, simular o clique (`tap()`) nos ícones representativos de cada aba: "Agenda", "Docs", "Família", "Perfil" e "Início".
- **Critério de Aceitação (Validação)**: Para cada aba clicada, o sistema deve renderizar o conteúdo respectivo sem interrupções e o próprio ícone/botão da aba recém-clicada deve assumir o estado interno de selecionado (`isSelected == true`).

# Implementação
O fluxo percorre os botões através do array local `app.tabBars.buttons["Nome da Aba"]`. A função executa um `tap()` simulado no elemento correspondente. A checagem sistêmica que prova que a transição de visualização (View) ocorreu no SwiftUI é feita utilizando uma asserção (`XCTAssertTrue`) sobre a propriedade `.isSelected` do botão acessado. Como o SwiftUI só delega a propriedade de seleção após consumar o enraizamento da nova tela, isso comprova indiretamente a estabilidade do roteamento.

# Resultados
- **Status Final**: Aprovado (Passou com sucesso).
- **Comportamento Observado**: O robô navegou perfeitamente pelas cinco abas do aplicativo de ponta a ponta sem engasgos ou perda do contexto de navegação, certificando que a arquitetura do menu inferior foi bem construída.

<img width="671" height="856" alt="image" src="https://github.com/user-attachments/assets/e23c6d40-b980-49f8-bf08-488531b65d37" />
