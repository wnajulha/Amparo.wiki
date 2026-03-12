
# Adequação Funcional

## Índice: Completude Funcional

**Definição**

Refere-se à capacidade do sistema de atender e sanar as necessidades do usuário, abrangendo todas as tarefas especificadas e objetivos definidos nos requisitos do sistema.

**Justificativa**

É importante que o sistema funcione de forma que deixe o usuário satisfeito e atinja suas expectativas. Dessa forma, o sistema pode aumentar a adesão de usuários e agregar valor ao serviço oferecido.

**Metas Quantitativas**

- Pelo menos **95% das funcionalidades especificadas nos requisitos** devem estar implementadas e funcionando.
- Pelo menos **90% dos usuários devem conseguir completar as tarefas principais sem erros**.
- **100% dos documentos importados no aplicativo devem permanecer armazenados corretamente**.

**Métricas Utilizadas**

- Taxa de sucesso no envio de notificações enquanto o aplicativo estiver em segundo plano.
- Percentual de atividades que os usuários conseguem realizar no sistema.
- Taxa de sucesso no armazenamento e recuperação de documentos no aplicativo.

**Ferramentas / Procedimentos**

- Testes automatizados  
- Testes manuais  
- Análise de logs do sistema  
- Ferramentas de analytics  
- Testes de carga  
- Monitoramento da aplicação  


---

## Índice: Correção Funcional

**Definição**

Refere-se à capacidade do sistema de fornecer resultados corretos e precisos ao executar suas funcionalidades, garantindo que os resultados apresentados sejam confiáveis quando o sistema é utilizado pelos usuários previstos.

**Justificativa**

Garantir a correção funcional é essencial para que o sistema forneça informações confiáveis aos usuários, especialmente considerando que o público-alvo são idosos que dependem da precisão das informações para gerenciar suas atividades.  
Erros nas funcionalidades podem causar confusão, perda de confiança no sistema e comprometer a experiência do usuário.

**Metas Quantitativas**

- Pelo menos **95% das funcionalidades do sistema devem retornar resultados corretos durante os testes funcionais**.
- Pelo menos **98% das operações realizadas no sistema devem executar sem erros de processamento**.
- O sistema deve apresentar **menos de 3% de falhas funcionais identificadas durante testes de uso**.
- Pelo menos **95% dos cenários de teste definidos devem ser executados com sucesso**.

**Métricas Utilizadas**

- Percentual de funcionalidades que retornam resultados corretos durante os testes.
- Número de erros encontrados durante a execução das funcionalidades.
- Taxa de sucesso na execução dos cenários de teste.
- Quantidade de bugs funcionais identificados durante o processo de testes.
- Percentual de operações concluídas corretamente no sistema.

**Ferramentas / Procedimentos**

- Execução de testes funcionais manuais para validação das funcionalidades do sistema.
- Utilização de testes automatizados para validar regras de negócio críticas.
- Criação e execução de cenários de teste baseados nos requisitos do sistema.
- Registro e acompanhamento de falhas em ferramentas de controle de bugs.
- Revisão das funcionalidades implementadas em relação aos requisitos definidos.


---

## Índice: Adequação Funcional

**Definição**

Refere-se ao grau em que as funcionalidades do sistema facilitam a realização de tarefas e objetivos específicos pelos usuários.

**Justificativa**

Garantir a adequação funcional é importante para que o sistema ofereça funcionalidades realmente úteis para os usuários idosos, permitindo que eles realizem suas atividades de maneira simples e eficiente.

**Metas Quantitativas**

- Pelo menos **90% das tarefas principais do sistema devem poder ser realizadas com até 3 interações do usuário**.
- Pelo menos **90% dos usuários devem conseguir realizar as atividades principais do sistema sem necessidade de assistência**.
- Pelo menos **95% das funcionalidades implementadas devem estar diretamente relacionadas às necessidades identificadas nos requisitos do sistema**.
- O sistema deve permitir que **95% das tarefas principais sejam concluídas sem erros operacionais**.

**Métricas Utilizadas**

- Número médio de interações necessárias para completar tarefas principais.
- Taxa de sucesso dos usuários ao executar atividades no sistema.
- Percentual de funcionalidades relacionadas diretamente aos requisitos levantados.
- Taxa de conclusão de tarefas sem erro.
- Tempo médio necessário para executar as funcionalidades principais.

**Ferramentas / Procedimentos**

- Realização de testes de usabilidade com usuários para validar se as funcionalidades ajudam na execução das tarefas.
- Criação de cenários de uso representando atividades reais dos usuários.
- Avaliação da quantidade de interações necessárias para executar cada funcionalidade.
- Coleta de feedback dos usuários durante testes de utilização do sistema.
- Análise dos requisitos do sistema para garantir que as funcionalidades implementadas correspondam às necessidades definidas.
----

# Eficiência de Desempenho

## Índice: Comportamento Temporal

### Justificativa
O comportamento temporal refere-se ao tempo de resposta e processamento do sistema ao executar suas funcionalidades. No contexto do Amparo, essa característica é importante porque os usuários precisam acessar rapidamente informações críticas, como horários de medicamentos, consultas médicas e tarefas diárias do idoso. Atrasos no carregamento da agenda, no registro de medicamentos ou na exibição de notificações podem comprometer a experiência de uso e até gerar falhas no acompanhamento da rotina do idoso.

Garantir tempos de resposta baixos contribui para que o sistema seja percebido como confiável e eficiente, permitindo que familiares registrem e consultem informações importantes de forma rápida e sem frustração.

### Metas quantitativas ou critérios mensuráveis

Tempo máximo de 2 segundos para carregamento da agenda do idoso.  
Tempo máximo de 1 segundo para abertura de telas principais do aplicativo.  
Tempo máximo de 2 segundos para registro ou atualização de tarefas e medicamentos.  
Tempo máximo de 5 segundos para sincronização de dados com o servidor em condições normais de rede.

### Métricas utilizadas

Métrica                              | Descrição
------------------------------------ | -----------------------------------------------------------------------
Tempo médio de resposta da API       | Tempo médio necessário para o servidor responder às requisições do aplicativo
Tempo de carregamento de telas       | Tempo necessário para abrir telas principais do sistema
Tempo de sincronização de dados      | Tempo necessário para salvar ou recuperar dados do servidor
Tempo de execução de operações       | Tempo para registrar tarefas, consultas ou medicamentos

### Ferramentas/Procedimentos

Testes de desempenho da API utilizando ferramentas como Postman, K6 ou Apache JMeter.  
Monitoramento de tempo de resposta das requisições durante testes de uso do aplicativo.  
Testes manuais e automatizados para medir tempo de carregamento das telas principais.  
Monitoramento de logs do backend para identificar requisições com tempo de resposta elevado.

---

## Índice: Utilização de Recursos

### Justificativa
A utilização de recursos refere-se à quantidade de recursos computacionais que o sistema consome durante sua execução, como memória, CPU e rede. Como o Amparo será utilizado em dispositivos móveis com diferentes níveis de capacidade de hardware, é essencial que o aplicativo utilize esses recursos de forma eficiente.

Um consumo excessivo de memória ou processamento pode causar lentidão no dispositivo, aumento no consumo de bateria ou até o fechamento automático do aplicativo pelo sistema operacional. Garantir uma boa utilização de recursos contribui para uma experiência de uso estável, permitindo que o aplicativo funcione corretamente mesmo em dispositivos mais simples.

### Metas quantitativas ou critérios mensuráveis

Consumo médio de memória do aplicativo inferior a 200 MB durante uso normal.  
Uso médio de CPU inferior a 40% durante operações comuns do aplicativo.  
Consumo de bateria reduzido, sem impacto perceptível após 30 minutos de uso contínuo.  
Uso de rede otimizado, evitando requisições redundantes ou excessivas ao servidor.

### Métricas utilizadas

Métrica                         | Descrição
------------------------------- | -------------------------------------------------------------------
Consumo médio de memória        | Quantidade média de memória utilizada pelo aplicativo durante o uso
Uso de CPU                      | Percentual médio de utilização do processador durante a execução
Consumo de bateria              | Impacto estimado do aplicativo no consumo de bateria do dispositivo
Uso de rede                     | Volume de dados transmitidos entre aplicativo e servidor

### Ferramentas/Procedimentos

Monitoramento de desempenho com ferramentas de profiling do Android Studio e Xcode Instruments.  
Testes de uso contínuo do aplicativo para avaliar consumo de memória e CPU.  
Análise do consumo de rede utilizando ferramentas de inspeção de tráfego.  
Monitoramento do impacto do aplicativo na bateria durante testes prolongados.

---

## Índice: Capacidade

### Justificativa
A capacidade refere-se à habilidade do sistema de suportar diferentes volumes de uso e crescimento no número de usuários ou dados armazenados. No caso do Amparo, o sistema pode ser utilizado por diversas famílias simultaneamente, armazenando informações como agendas médicas, documentos, tarefas e histórico de medicamentos.

Com o crescimento do número de usuários e do volume de dados armazenados, é importante que o sistema continue funcionando de forma estável e sem degradação significativa de desempenho. Garantir capacidade adequada evita lentidão, falhas de sincronização e indisponibilidade do sistema.

### Metas quantitativas ou critérios mensuráveis

Suportar pelo menos 1000 usuários ativos simultaneamente sem degradação significativa de desempenho.  
Tempo de resposta médio da API inferior a 2 segundos mesmo sob carga elevada.  
Capacidade de armazenamento crescente sem perda de desempenho perceptível para o usuário.  
Taxa de sucesso superior a 99% nas requisições realizadas ao servidor.

### Métricas utilizadas

Métrica                              | Descrição
------------------------------------ | -------------------------------------------------------------------------
Número de usuários simultâneos       | Quantidade de usuários que utilizam o sistema ao mesmo tempo
Tempo de resposta sob carga          | Tempo médio de resposta da API durante testes de carga
Taxa de sucesso das requisições      | Percentual de requisições processadas com sucesso pelo servidor
Volume de dados armazenados          | Quantidade de dados mantidos no sistema sem degradação de desempenho

### Ferramentas/Procedimentos

Testes de carga utilizando ferramentas como Apache JMeter ou K6 para simular múltiplos usuários simultâneos.  
Monitoramento de desempenho do servidor durante testes de estresse.  
Análise de logs do sistema para identificar falhas ou requisições não concluídas.  
Monitoramento da infraestrutura com ferramentas de observabilidade como Grafana ou Datadog.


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

## Índice: Acessibilidade  
**Justificativa**  
O  Amparo é utilizado por um público diverso, que inclui tanto familiares responsáveis pelo cuidado quanto o próprio idoso. Esse público pode apresentar limitações visuais, motoras ou baixo letramento digital, o que torna a acessibilidade uma característica essencial para que o sistema seja adotado e utilizado de forma correta e contínua. Uma interface inacessível pode impedir o usuário de registrar medicamentos, consultar agendas ou acessar documentos médicos, comprometendo diretamente a qualidade do cuidado prestado ao idoso.  

**Metas quantitativas e critérios mensuráveis
- Taxa de contraste entre texto e fundo de no mínimo 4,5:1 em todas as telas principais, em conformidade com WCAG 2.1 nível AA.
- Tamanho mínimo de fonte de 16sp para textos de leitura e 14 sp para textos secundários.
- Todos os elementos interativos devem possuir área de toque mínima de 48 x 48 dp.
- 100% das telas principais navegáveis por leitores de tela nativos (TalkBack no Android e VoiceOver no iOS).
- Tempo médio para conclusão de tarefas básicas inferior a 3 minutos em testes realizados com usuários do público-alvo.  

**Métricas Utilizadas**  

| Métrica | Descrição |
|---|---|
| Taxa de contraste visual | Relação de contraste entre a cor do texto e a cor de fundo |
| Tamanho da fonte | Tamanho mínimo em sp dos textos principais e secundários em cada tela |
| Área de toque dos elementos | Dimensão mínima dos componentes interativos em dp |
| Cobertura por leitor de tela | Percentual de telas navegáveis via TalkBack e VoiceOver sem interrupção |
| Tempo de conclusão de tarefa | Tempo médio gasto pelo usuário para completar ações básicas no app |

**Ferramentas/Procedimentos**  
- Auditoria de acessibilidade com Accessibility Scanner (Android) e Accessibility Inspector (iOS/Xcode).
- Verificacao de contraste com Color Contrast Analyzer.
- Testes manuais de navegação com TalkBack (Android) e VoiceOver (iOS) ativados, percorrendo o fluxo completo do aplicativo.
- Testes de usabilidade com usuários reais do público-alvo, cronometrando o tempo de conclusão de tarefas básicas.

## Índice: Operabilidade  

**Justificativa**
O Amparo exige que os usuários realizem ações recorrentes e de alta importância, como cadastrar medicamentos com horários específicos, registrar consultas médicas e marcar tarefas como concluídas. Uma baixa operabilidade — causada por fluxos confusos, falta de confirmação em ações destrutivas ou navegação imprevisível — pode levar a erros graves, como a exclusão acidental de uma receita médica ou o registro incorreto de uma dosagem. Garantir que o sistema seja fácil de operar reduz a chance de erros e aumenta a confiança dos familiares no cuidado do idoso.  

**Metas quantitativas e critérios mensuráveis**  
- 100% das ações destrutivas (exclusão de tarefas, documentos ou membros da família) devem exibir diálogo de confirmação antes de serem executadas.
- Profundidade máxima de navegação de 4 telas para acessar qualquer funcionalidade principal a partir da tela inicial.
- Taxa de erros de navegação inferior a 10% das tentativas por tarefa avaliada em testes de usabilidade.
- Todas as ações de edição devem ser reversíveis dentro da mesma sessão de uso.  

**Métricas utilizadas**

| Métrica | Descrição |
|---|---|
| Taxa de confirmação em ações destrutivas | Percentual de ações destrutivas que exibem diálogo de confirmação antes de executar |
| Profundidade de navegação | Número máximo de telas para acessar qualquer funcionalidade principal |
| Taxa de erros de navegação | Percentual de tentativas em que o usuário tomou o caminho errado em testes |
| Reversibilidade de ações | Percentual de ações editáveis que permitem desfazer dentro da sessão |  

**Ferramentas/Procedimentos**  
- Testes de usabilidade moderados com usuários reais, registrando erros de navegação e caminho percorrido por tarefa.
- Revisão manual do mapa de telas (wireframe/protótipo) para verificar a profundidade de navegação de cada funcionalidade.
- Testes exploratórios pela equipe de desenvolvimento para confirmar presença de confirmação em todas as ações destrutivas.
- Ferramentas de gravação de sessão (ex.: UXCam ou Firebase Analytics) para identificar pontos de abandono e confusão.  

##Índice: Proteção contra Erros do Usuário

**Justificativa**  
No contexto do Amparo, erros de preenchimento podem ter consequências diretas na saúde do idoso: um horário de medicamento registrado incorretamente, uma dosagem errada ou um documento salvo com informações equivocadas podem gerar riscos reais. O sistema deve validar entradas em tempo real, apresentar mensagens de erro claras e orientadas à correção, e salvar rascunhos automaticamente para evitar perda de dados por navegação acidental ou fechamento inesperado do aplicativo.  

**Metas quantitativas e critérios mensuráveis**  
- 100% dos campos obrigatórios dos formulários principais (cadastro de medicamento, agendamento de consulta, cadastro de tarefa) com validação em tempo real e mensagem de erro descritiva.
- Nenhum formulário deve aceitar a submissão de dados inválidos (campo de data impossível, campo obrigatório vazio, formato incorreto).
- Salvamento automático de rascunho a cada 30 segundos em formulários com mais de 3 campos.
- Taxa de abandono de formulários por erros não tratados inferior a 5% nas telas de cadastro principais.  

**Métricas utilizadas**

| Métrica | Descrição |
|---|---|
| Cobertura de validação de campos | Percentual de campos obrigatórios com validação em tempo real implementada |
| Taxa de submissões inválidas aceitas | Percentual de submissões com dados inválidos que passaram pela validação do sistema |
| Frequência de salvamento automático | Intervalo máximo entre salvamentos automáticos de rascunho em formulários longos |
| Taxa de abandono de formulario | Percentual de usuários que iniciam e não concluem o cadastro por erros não tratados |  

**Ferramentas/Procedimentos**  
- Testes automatizados de formulários com entradas inválidas: valores nulos, datas impossíveis, campos em branco e formatos incorretos.
- Inspeção manual de todos os formulários para verificar presença e clareza das mensagens de erro exibidas.
- Testes de usabilidade observando se usuários conseguem corrigir erros sem assistência externa.
- Ferramentas de analytics (Firebase Analytics, Amplitude) para monitorar taxa de abandono por tela.  

##Índice: Reconhecimento, Diagnóstico e Recuperação de Erros  

**Justificativa**
Quando um erro ocorre no Amparo — seja uma falha de conexão ao tentar salvar um documento médico, seja uma inconsistência ao carregar a agenda do idoso — o sistema precisa comunicar o problema de forma clara, indicar o que aconteceu e orientar o usuário sobre o próximo passo. Mensagens de erro técnicas ou ausência de feedback deixam o usuário sem saber se a ação foi concluída ou não, o que pode gerar duplicidade de registros, perda de dados ou simples abandono do aplicativo. Uma boa recuperação de erros é fundamental para manter a confiança da família no sistema.  

**Metas quantitativas e critérios mensuráveis**  
- 100% das mensagens de erro do sistema devem ser escritas em linguagem simples, sem códigos técnicos, e devem indicar uma ação de recuperação ao usuário.
- Em caso de falha de conexão durante o salvamento de dados, o sistema deve reter os dados localmente e retentar o envio automaticamente quando a conexão for restabelecida, com taxa de sucesso de 100% para os dados retidos.
- Tempo máximo de 5 segundos para exibir feedback visual ao usuário após qualquer ação que resulte em erro.
- Taxa de sucesso de recuperação pelo próprio usuário (sem suporte externo) superior a 85% em cenários de erro simulados durante testes de usabilidade.  

**Métricas utilizadas**

| Métrica | Descrição |
|---|---|
| Clareza das mensagens de erro | Percentual de mensagens de erro em linguagem simples com orientação de recuperação |
| Taxa de retenção de dados em falha | Percentual de dados salvos localmente e sincronizados após reconexão |
| Tempo de exibição de feedback de erro | Tempo máximo em segundos entre a ocorrência do erro e o feedback visual ao usuário |
| Taxa de auto-recuperação | Percentual de cenários de erro em que o usuário conseguiu se recuperar sem ajuda externa |   

**Ferramentas/Procedimentos**  
- Revisão manual de todas as mensagens de erro cadastradas no sistema, avaliando clareza e presença de orientação de recuperação.
- Testes de simulação de falha de conexão (modo avião, interrupção de rede) para verificar retenção e reenvio de dados.
- Testes de usabilidade com cenários de erro propositalmente induzidos, avaliando se o usuário consegue se recuperar sem instrução.
- Monitoramento de logs de erro em tempo real durante os testes para identificar erros não tratados.




 ---
# Confiabilidade

## Índice pretendido para os atributos de qualidade

Para o projeto **Amparo**, assumimos a premissa de que "todo sistema falha". Portanto, os índices de confiabilidade foram definidos não apenas para evitar falhas, mas para garantir que o sistema lide com elas de forma inteligente, mantendo a veracidade do funcionamento e minimizando o impacto no cuidado com o idoso.

| Atributo | Índice pretendido |
|---|---|
| Exatidão (Veracidade) | Execução correta e pontual das regras de negócio e agendamentos |
| Tolerância a Falhas | Isolamento de erros (Degradação Graciosa) sem queda total do sistema |
| Recuperabilidade | Retorno rápido ao funcionamento normal após um incidente crítico |
| Monitoramento e RCA | Detecção proativa de erros antes do reporte do usuário |

Esses índices foram definidos para garantir a confiança das famílias no aplicativo, assegurando que tarefas críticas (como o horário de um medicamento) não sejam perdidas devido a instabilidades técnicas.

---

## Atributos relevantes e justificativa

### Exatidão (Veracidade de Funcionamento)
A exatidão garante que o sistema faça exatamente o que promete. No **Amparo**, se uma tarefa crítica de medicação é agendada para as 14h, o sistema tem a responsabilidade irrevogável de processar e disparar essa notificação no horário correto. A falta de veracidade aqui impacta diretamente a saúde do idoso.

### Tolerância a Falhas
Sabendo que serviços externos ou bancos de dados podem apresentar instabilidade, o sistema deve isolar o problema. Se, por exemplo, o módulo de "Exportação de PDF" falhar, o aplicativo deve adotar a degradação graciosa: desabilitar temporariamente apenas a exportação, mantendo o painel de tarefas e a visualização de dados totalmente operacionais para a família.

### Recuperabilidade
A recuperabilidade dita o tempo e o esforço necessários para reestabelecer o serviço. Em um sistema de cuidados contínuos, longos períodos de inatividade são inaceitáveis. A arquitetura deve prever *backups* automatizados e reinicialização rápida de serviços para que o sistema volte ao estado normal o mais rápido possível.

### Monitoramento e RCA (*Root Cause Analysis*)
Para que o sistema evolua e as falhas não se repitam, é necessário observabilidade. O sistema do **Amparo** deve registrar *logs* detalhados de qualquer anomalia. Isso permite que a equipe técnica realize uma Análise de Causa Raiz (RCA) precisa, corrigindo o problema de forma definitiva.

---

## Metas quantitativas

Para garantir a qualidade relacionada à confiabilidade, foram definidas as seguintes metas mensuráveis:

| Atributo | Meta quantitativa |
|---|---|
| Exatidão (Veracidade) | 100% de precisão no disparo de notificações de tarefas de alta criticidade |
| Tolerância a Falhas | Taxa de erros não tratados (*Crash Free Sessions* no mobile) superior a 99% |
| Recuperabilidade | MTTR (*Mean Time To Recovery* - Tempo Médio de Recuperação) inferior a 1 hora |
| Monitoramento e RCA | 100% das falhas de sistema (*Status 500*) registradas em ferramentas de observabilidade |





 ---
# Segurança

## Índice pretendido para os atributos de qualidade

Para o nosso projeto **Amparo**, foram definidos índices de segurança para garantir a proteção rigorosa das informações familiares e médicas, adotando os pilares da tríade CIA (Confidencialidade, Integridade e Disponibilidade) e a infraestrutura de RBAC (*Role-Based Access Control*).

| Atributo | Índice pretendido |
|---|---|
| Confidencialidade | Acesso restrito estritamente aos dados da própria família e garantindo o acesso integro |
| Integridade | Bloqueio total contra alterações indevidas de dados sensíveis ou falta de permissionamento |
| Disponibilidade | Sistema e dados acessíveis sempre que requisitados pelos familiares |
| Controle de Acesso (RBAC) | Segmentação rigorosa de permissões por papéis (ADM, Cuidador, Leitor) |

Esses índices foram definidos considerando a criticidade dos dados manipulados pelo sistema, como relatórios médicos e rotinas de saúde dos idosos, exigindo máxima proteção e segmentação.

---

## Atributos relevantes e justificativa

### Confidencialidade
A confidencialidade garante que cada usuário logado tenha acesso exclusivo apenas às informações pertinentes ao seu grupo familiar. No contexto do **Amparo**, vazar a rotina ou os dados de saúde de um idoso para terceiros é uma violação crítica, logo, o acesso não autorizado deve ser bloqueado em nível de rede e aplicação.

### Integridade
A integridade assegura que os dados não sofram alterações indesejadas ou não autorizadas. Como o sistema gerencia receitas de remédios, agendamentos de tarefas e relatórios médicos, é vital garantir que apenas usuários com a devida autorização (como o Administrador ou Cuidador principal) possam inserir ou modificar essas informações.

### Disponibilidade
A disponibilidade garante que o sistema esteja operante para que os integrantes do grupo familiar possam acessar informações cruciais a qualquer momento. Em emergências médicas ou consultas, o histórico do idoso precisa estar prontamente disponível para exportação ou leitura.

### Controle de Acesso (RBAC)
Pensando na segurança como infraestrutura, o RBAC é o pilar que sustenta quem pode fazer o quê no sistema. No **Amparo**, a hierarquia familiar dita as ações: um "Leitor" pode apenas ver as tarefas, enquanto um "ADM" gerencia toda a estrutura. Isso mitiga falhas humanas e ataques cibernéticos limitando o raio de ação de qualquer credencial comprometida.

---

## Metas quantitativas

Para garantir a qualidade relacionada à segurança, foram definidas as seguintes metas mensuráveis:

| Atributo | Meta quantitativa |
|---|---|
| Confidencialidade | 100% dos *endpoints* da API protegidos por autenticação via Token |
| Integridade | baixa de perda ou alteração de histórico médico sem trilha de auditoria (logs) |
| Disponibilidade | *Uptime* (tempo de atividade) do sistema de 99% ao mês utilizando de balanceamento |
| Controle de Acesso (RBAC) | 100% das requisições de escrita/deleção validadas por *middlewares* de controle de papéis |


<br>
<br>  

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

   