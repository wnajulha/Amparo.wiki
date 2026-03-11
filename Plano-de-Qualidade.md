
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
   
   