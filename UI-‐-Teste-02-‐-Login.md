# Modelagem

**Objetivo do Teste:** Validar a capacidade do usuário de se autenticar no aplicativo e ser redirecionado para a área logada.

**Pré-condições:** Aplicativo iniciado na tela de Login e possuir credenciais válidas prontas para uso.

**Passos de Execução:** 
1. Preencher e-mail e senha de um usuário existente.
2. Acionar o botão "Entrar".
3. Aguardar o carregamento da próxima tela.

**Critério de Aceitação (Validação):** Após submeter as credenciais, o aplicativo deve sair da tela de login e apresentar a interface principal, confirmada pela presença da aba de família.

# Implementação

A inserção de dados foi extraída para uma função modular (performLogin), reaproveitando o código para outros testes. O teste valida o sucesso do roteamento após o login aguardando (via XCTAssertTrue) o aparecimento do ícone do menu inferior representado pela imagem de sistema person.3.fill.

<img width="1094" height="299" alt="image" src="https://github.com/user-attachments/assets/2547567b-70ac-40b0-bb17-75a1dd4b3656" />
<img width="1186" height="233" alt="image" src="https://github.com/user-attachments/assets/04bb9861-8a44-4020-9d5e-af1e9d43516b" />

# Resultados

Status Final: Aprovado (Passou com sucesso).

Comportamento Observado: O login ocorreu de forma fluida, e o tempo de resposta da rede/autenticação foi coberto pelo timeout, revelando a tela interna do app com sucesso.

<img width="1190" height="238" alt="image" src="https://github.com/user-attachments/assets/fc7b02a5-3056-4d90-ac70-5524ae08a8ef" />
