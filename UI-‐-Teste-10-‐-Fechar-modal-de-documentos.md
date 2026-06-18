# Modelagem
- **Objetivo do Teste**: Certificar-se de que a modal de envio de documentos permite cancelamento e que, ao ser fechada, o sistema devolve o foco e controle total para a tela principal de documentos.
- **Pré-condições**: O aplicativo deve estar executando, autenticado como visitante, e atingir o estado de exibir a modal de arquivos em tela (replicando a abertura do teste anterior).
- **Passos de Execução**:
  1. Logar no app, navegar para a aba "Docs" e clicar em "Enviar documento" para a modal subir.
  2. Localizar e tocar no botão de "Cancelar" nativo que compõe essa modal do sistema.
  3. Aguardar a execução da animação de saída da view do iOS.
- **Critério de Aceitação (Validação)**: O botão "Enviar documento", pertencente à tela anterior (fundo), deve voltar a ficar completamente desobstruído e clicável (`isHittable`).

# Implementação
No mesmo escopo do `XCTest`, o fluxo simulou adicionalmente o `tap()` (clique) no botão de cancelamento encontrado nas instâncias da interface do iOS. Foi inserido um recuo temporal (`sleep(2)`) deliberado logo após acionar a ação de fechar; este serve para acomodar o período em que o sistema operacional finaliza a animação da folha (sheet dismiss). Em seguida, utilizou-se novamente `XCTAssertTrue`, mas desta vez verificando a propriedade de estado visual `.isHittable` do botão da base (UploadZone), garantindo que nada mais estivesse o bloqueando.

# Resultados
- **Status Final**: Aprovado (Passou com sucesso).
- **Comportamento Observado**: A modal foi dispensada com sucesso ao simular o clique e o atraso implementado respeitou a animação de saída perfeitamente. O teste foi encerrado provando que o usuário consegue abortar a tentativa de envio de documento e interagir livremente com a tela que estava embaixo sem que ocorram travamentos.

<img width="651" height="703" alt="image" src="https://github.com/user-attachments/assets/be12c30b-af9e-41f7-a208-6b3352a660ae" />
