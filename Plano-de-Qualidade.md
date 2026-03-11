
# Adequação funcional
 ---

# Eficiencia de desempenho 
 ---


# Compatibilidade
Índice: Coexistência 
A coexistência refere-se à capacidade do sistema de funcionar adequadamente em um ambiente compartilhado com outros aplicativos ou sistemas sem causar interferências.

Justificativa:
No sistema de gerenciamento familiar do idoso é importante que o sistema funcione adequadamente em dispositivos que já utilizam outros aplicativos. Como aplicativos de mensagens, de agenda, etc.

Metas quantitativas:
- O sistema deve funcionar corretamente mesmo com outros aplicativos em execução no dispositivo. 
- Não deve ocultar ou atrasar notificações enquanto outros aplicativos estiverem em execução.
- Uso de memória do aplicativo em segundo plano deve estar dentro dos limites.

Métricas utilizadas:
- Quantidade de falhas ou travamentos ao executar o sistema junto com outros aplicativos.
- Sistema ocupando muita memória do dispositivo. 
- Taxa de sucesso no envio de notificações enquanto o aplicativo estiver em segundo plano.
- Taxa de sucesso no envio de notificações enquanto o aplicativo estiver sendo executado com outros aplicativos.

Ferramentas/Procedimentos: 
- Testes executando o sistema simultaneamente com outros aplicativos comuns do dispositivo.
- Monitoramento do consumo de memória e processamento durante o uso.
- Simulação de uso multitarefa para verificar o funcionamento das notificações.

---
Índice: Interoperabilidade
A interoperabilidade refere-se à capacidade do sistema de interagir e trocar informações com outros sistemas ou serviços.

Justificativa: No sistema de acompanhamento de idosos, essa característica é importante para permitir integração com ferramentas externas, como calendários ou serviços de notificação, que podem auxiliar no gerenciamento de consultas médicas e lembretes de medicamentos.

Metas quantitativas ou critérios mensuráveis:
- O sistema deve ser capaz de enviar notificações corretamente aos usuários.
- Integrações com serviços externos (como calendários ou sistemas de notificação) devem funcionar sem erros, para não prejudicar horários específicos de remédios dos idosos.

Métricas utilizadas:
- Taxa de sucesso na comunicação com serviços externos.
- Número de falhas nas integrações com outros serviços.

Ferramentas/procedimentos
- Testes de integração com APIs ou serviços externos do dispositivo móvel do idoso.
- Monitoramento do envio de notificações.

---


# Capacidade de Interação

 ---
# Confiabilidade







 # Segurança
 --- 
Segurança na aplicação é seguir os pilares como seu foco, integridade, disponibilidade e confidenciabilidade.   
Nosso sistema busca seguir esses pilares, garantindo que o acesso seja sempre íntegro e confidencial para cada usuário logado, tendo acesso somente as suas informações.    
Disponibilidade para que as informações estejam sempre disponíveis para os integrantes do grupo familiar acessarem, e venham a inserir novas informações.   
Garantir a integridade dos dados que serão inseridos e exportados, com limitações por usuários, o que cada usuário tem acesso para inserir e exportar, desde relatórios médicos a receitas de remédio.   

# Manutenibilidade

## Índice pretendido para os atributos de qualidade

Para o nosso projeto **Amparo**, foram definidos índices de manutenibilidade para garantir que o sistema possa ser facilmente compreendido, corrigido e evoluído ao longo do tempo.

| Atributo | Índice pretendido |
|---|---|
| Modularidade | Sistema organizado em módulos independentes |
| Analisabilidade | Identificar erros em até 2 horas |
| Modificabilidade | Implementar pequenas alterações em até 1 dia |
| Testabilidade | Cobertura de testes de no mínimo 70% das funcionalidades principais |

Esses índices foram definidos considerando o contexto do projeto e a necessidade de facilitar futuras evoluções do sistema.

---

## Atributos relevantes e justificativa

### Modularidade

A modularidade é fundamental para o projeto, pois o sistema possui diferentes funcionalidades, como a gestão de famílias, adição e remoção de tarefas do idoso e o gerenciamento delas. A divisão em módulos permite que alterações em uma funcionalidade não afetem diretamente outras partes do sistema, facilitando a manutenção e evolução da aplicação.

### Analisabilidade

A analisabilidade refere-se à facilidade de identificar falhas ou problemas no sistema. No contexto do **Amparo**, é importante que erros sejam detectados rapidamente, já que o sistema gerencia informações relacionadas à saúde e rotina do idoso, como medicamentos e consultas médicas.

### Modificabilidade

A modificabilidade permite que novas funcionalidades ou ajustes sejam implementados facilmente. Como o sistema pode evoluir para incluir novos tipos de tarefas, melhorias no sistema de notificações ou integração com outros serviços, é importante que o código permita modificações sem gerar impactos negativos em outras funcionalidades.

### Testabilidade

A testabilidade está relacionada à facilidade de verificar o funcionamento do sistema após alterações ou correções. Um sistema com testabilidade adequada ajuda a garantir que mudanças não introduzam novos erros e que as funcionalidades existentes continuem funcionando corretamente.

---

## Metas quantitativas

Para garantir a qualidade relacionada à manutenibilidade, foram definidas as seguintes metas mensuráveis:

| Atributo | Meta quantitativa |
|---|---|
| Modularidade | Cada funcionalidade principal deve estar separada em módulos ou camadas |
| Analisabilidade | Tempo médio de identificação de falhas inferior a 2 horas |
| Modificabilidade | Alterações simples implementadas em até 1 ou 2 dias de desenvolvimento |
| Testabilidade | Pelo menos 70% das funcionalidades principais cobertas por testes |

---

## Metodologia para validação do índice obtido

A validação da manutenibilidade será realizada por meio da análise da estrutura do código e do histórico de alterações no repositório do projeto.

Serão consideradas práticas como a revisão da organização dos módulos, análise dos commits realizados, verificação da facilidade de implementar correções ou melhorias e execução de testes após modificações no sistema.

Essas ações permitirão avaliar se as metas de manutenibilidade definidas para o projeto estão sendo atendidas ao longo do desenvolvimento.

---

## Métricas utilizadas

| Métrica | Descrição |
|---|---|
| Tempo de correção de erros | Tempo necessário para identificar e corrigir uma falha no sistema |
| Número de módulos do sistema | Quantidade de módulos independentes que compõem o sistema |
| Cobertura de testes | Percentual de funcionalidades que possuem testes implementados |
| Frequência de alterações no código | Número de modificações realizadas ao longo do desenvolvimento |

Essas métricas ajudam a acompanhar a evolução da qualidade do código e a facilidade de manutenção do sistema.

---

## Ferramentas ou procedimentos de medição

Poderão ser utilizadas as seguintes ferramentas e procedimentos:

- **GitHub** para análise do histórico de commits e mudanças no código  
- ferramentas de testes automatizados para validação das funcionalidades  
- revisão manual de código realizada pelos integrantes da equipe  
- análise da organização dos módulos do sistema durante o desenvolvimento  

Essas ferramentas permitem acompanhar a evolução do projeto e identificar possíveis problemas relacionados à manutenção do sistema.

---

## Métodos de medição recomendados em contexto profissional

Em um ambiente profissional, a avaliação da manutenibilidade normalmente utiliza ferramentas mais avançadas para acompanhar a qualidade do código de forma automática. Essas ferramentas ajudam a identificar problemas no código, acompanhar mudanças e verificar se o sistema continua fácil de modificar e manter ao longo do tempo.

Também é comum utilizar processos automatizados que executam testes sempre que novas alterações são feitas no sistema, além de ferramentas que analisam aspectos como a complexidade do código, a organização entre os módulos e a cobertura de testes.

No caso deste projeto acadêmico, o uso dessas ferramentas pode não ser viável devido a limitações de tempo e infraestrutura. Por isso, a avaliação será feita principalmente por meio de revisão manual do código, análise do histórico de alterações no repositório e realização de testes básicos pela equipe de desenvolvimento.

# Flexibilidade 

Índice: Adaptabilidade 
A adaptabilidade refere-se à capacidade do sistema de ser adaptado/transferido de forma eficaz e eficiente para outro hardware, software, ambiente operacional ou de utilização.

Justificativa:
O Amparo será utilizado por diversos membros da família, podendo cada um deles acessá-lo de diferentes dispositivos com diferentes características, o sistema deve ser capaz de se adaptar ao ambiente que o usuário possui, funcionando de maneira eficiente em cada um deles, com diferentes tamanhos de tela e sistemas operacionais.

Metas quantitativas:
- O sistema deve apresentar 100% de compatibilidade de interface e funcionalidade nos aparelhos mais utilizados no Brasil atualmente.
- Não deve ocultar nem distorcer qualquer texto, imagem ou funcionalidade do sistema em qualquer dispositivo.

Métricas utilizadas:
- Taxa de falhas de interface dividia por resolução de tela (%) 
- Volume de bugs de layout reportados por sistema operacional (iOS vs. Android). 

Ferramentas/Procedimentos: 
- Testes automatizados de UI (Appium,BrowserStack, XCTest).
- Fazendas de dispositivos / Device Farms (AWS Device Farm ou Firebase Test Lab).
- Testes manuais em emuladores nativos (Android Studio e Xcode).

---

Índice: Escalabilidade 
A escalabilidade refere-se à capacidade do sistema de lidar com cargas de trabalho crescentes ou decrescentes ou adaptar sua capacidade para lidar com variabilidade.

Justificativa:
O Amparo tem um sistema de histórico/armazenamento de informações, documentos e procedimentos, com o tempo, é previsto que o volume de dados comece a crescer exponencialmente, além das notificações diárias que lidam com picos de processamento enviando diversas mensagens diariamente. O sistema deve ser capaz de continuar eficiente com o crescimento e maior utilização dos recursos.

Metas quantitativas:
- O Sistema em um tempo máximo de resposta do servidor de 2 segundos para carregar a agenda e o histórico.
- Suporte a um aumento de 300% na carga de acessos simultâneos sem degradação de performance.
- 0% de perda de pacotes durante uploads simultâneos de documentos no cofre digital.

Métricas utilizadas:
- Tempo médio de resposta da API (milissegundos). 
- Consumo médio e picos de CPU/Memória dos servidores (%).
- Taxa de sucesso no disparo de notificações em massa (%). 

Ferramentas/Procedimentos: 
- Ferramentas de teste de carga e estresse (Apache JMeter ou K6).
- Dashboards de monitoramento de infraestrutura em tempo real (AWS CloudWatch, Datadog ou Grafana).

---

Índice: Instalabilidade
A Instalabilidade refere-se ao grau de eficácia e eficiência com que um produto ou sistema pode ser instalado e/ou desinstalado com sucesso em um ambiente especificado.

Justificativa:
O processo de adoção do Amparo por uma família começa na instalação e configuração inicial. Muitos usuários responsáveis pelo cuidado podem não ter alta fluência tecnológica. A instalação e a desinstalação devem ser processos à prova de falhas.

Metas quantitativas:
- Mínimo de 99% das instalações via loja concluídas sem erros fatais (crashes) na primeira abertura.
- Tempo máximo de inicialização do aplicativo restrito a 3 segundos.

Métricas utilizadas:
- Taxa de sucesso na instalação (%). 
- Crash rate (taxa de travamentos) restrito à primeira sessão do usuário.
- Tempo absoluto de inicialização (segundos).

Ferramentas/Procedimentos: 
- Painéis oficiais de análise das lojas (Google Play Console e App Store Connect).
- Ferramentas de monitoramento de estabilidade e travamentos (Firebase Crashlytics).

---

Índice: Substituibilidade
A Substituibilidade refere-se à capacidade do sistema de substituir outro produto de software especificado para o mesmo fim no mesmo ambiente.

Justificativa:
Para que a família adote o Amparo, ele precisa substituir com eficácia os métodos atuais que eles usam (agendas de papel, grupos de WhatsApp, pastas físicas de exames). O sistema deve facilitar a transição, permitindo importar dados, gerenciar permissões de forma intuitiva e exportar relatórios/documentos caso a família precise levar as informações para outro médico ou sistema.

Metas quantitativas:
- Tempo máximo de 5 minutos para conclusão do onboarding (criar família, cadastrar idoso e agendar a primeira tarefa recorrente). 
- 100% de integridade dos arquivos gerados na exportação de dados médicos.
- Geração de arquivos de exportação estritamente em formatos universais (PDF ou ZIP).

Métricas utilizadas:
- Tempo médio de onboarding (minutos/segundos do primeiro clique até a primeira tarefa salva). 
- Taxa de sucesso no módulo de exportação de documentos (%).
- Índice de funil: taxa de usuários que iniciam o cadastro vs. taxa de usuários que o concluem sem abandonar (%).

Ferramentas/Procedimentos: 
- Testes de Aceitação do Usuário (UAT) aplicados a pessoas reais do público-alvo.
- Ferramentas de analytics comportamental e mapeamento de funil (Mixpanel, Amplitude ou Google Analytics).

   