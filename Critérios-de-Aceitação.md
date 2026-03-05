#  Critérios de Aceitação - Padrão Gherkin

## Épico 01: Gestão de Acessos e Perfil

### RF1 - Cadastrar Usuário
**Cenário:** Cadastro de novo usuário com sucesso
* **Dado** que o usuário está na tela de cadastro do aplicativo;
* **Quando** preencher os campos de e-mail, senha, idade, posição na família e horários de atuação;
* **E** confirmar o registro;
* **Então** o sistema deve validar os dados e criar a conta;
* **E** o tempo de resposta não deve ultrapassar o limite estabelecido (RNF04).

### RF2 - Realizar Login
**Cenário:** Autenticação de usuário existente
* **Dado** que o usuário possui uma conta ativa;
* **Quando** inserir as credenciais corretas (e-mail e senha);
* **Então** o sistema deve conceder acesso às funcionalidades restritas (RNF01).

### RF3 - Excluir Conta
**Cenário:** Deleção de conta com opção de recuperação
* **Dado** que o usuário está autenticado;
* **Quando** solicitar a exclusão de sua própria conta;
* **Então** o sistema deve realizar a exclusão lógica dos dados;
* **E** garantir que o backup permita a recuperação caso solicitado futuramente (RNF07).

### RF4 - Atualizar Dados do Perfil
**Cenário:** Edição de informações pessoais
* **Dado** que o usuário está autenticado e na tela de perfil;
* **Quando** alterar ou remover informações pertinentes à sua conta;
* **Então** o sistema deve salvar as alterações com sucesso.

---

## Épico 02: Gestão de Dependentes (Idosos)

### RF5 - Cadastrar Idoso
**Cenário:** Adição de idoso à hierarquia sistêmica
* **Dado** que o usuário logado possui acesso à área de dependentes;
* **Quando** inserir os dados do convidado (idoso);
* **Então** o sistema deve criar o perfil do idoso vinculado ao usuário responsável.

### RF6 - Editar Dados do Idoso
**Cenário:** Atualização de informações de saúde e perfil
* **Dado** que o usuário responsável visualiza o perfil de um idoso cadastrado;
* **Quando** alterar campos como "nome", "idade", "enfermidades" ou "descrição";
* **Então** o sistema deve salvar as alterações e manter a integridade do histórico (RNF06).

### RF7 - Visualizar Dados do Idoso
**Cenário:** Acesso compartilhado aos dados do idoso
* **Dado** que os usuários são membros de uma mesma família;
* **Quando** acessarem o perfil do idoso cadastrado;
* **Então** o sistema deve exibir as informações atualizadas de forma clara (RNF08).

---

## Épico 03: Colaboração Familiar

### RF8 - Criar uma Família
**Cenário:** Criação de grupo familiar e convites
* **Dado** que o usuário deseja iniciar um grupo de cuidados;
* **Quando** criar uma "Família" e convidar outros usuários;
* **Então** o sistema deve estabelecer a hierarquia familiar com diversos papéis;
* **E** limitar as funcionalidades de acordo com o perfil de cada integrante (RNF03).

---

## 📋 Épico 04: Gestão de Cuidados (Tarefas)

### RF9, RF10 e RF11 - Fluxo de Criação e Visualização de Tarefas
**Cenário:** Criação e visualização de tarefas com criticidade
* **Dado** que um membro da família acessa a área de tarefas do idoso;
* **Quando** criar uma nova tarefa definindo seu tipo, criticidade (tags/cores) e impacto;
* **Então** a tarefa deve ficar visível para todos os membros da família;
* **E** a interface deve exibir a distinção visual claramente (RNF08).

### RF12 e RF13 - Filtros e Atribuição de Responsável
**Cenário:** Filtragem e delegação de tarefas
* **Dado** que existem várias tarefas cadastradas;
* **Quando** um usuário filtrar por "tags" ou "integrante" e atribuir um responsável;
* **Então** o sistema deve atualizar a visualização e vincular o usuário à respectiva tarefa.

### RF14 - Alterar Status de uma Tarefa
**Cenário:** Atualização do andamento da atividade
* **Dado** que uma tarefa foi criada;
* **Quando** o usuário alterar o status (ex: "Criada", "Em andamento", "Finalizada");
* **Então** o sistema deve registrar a mudança mantendo a integridade do histórico (RNF06).

### RF15 e RF16 - Notificações e Preferências
**Cenário:** Disparo de alertas de tarefas agendadas
* **Dado** que uma tarefa está agendada para um idoso;
* **Quando** o momento da tarefa se aproximar;
* **Então** o sistema deve enviar uma notificação confiável para os membros da família (RNF10);
* **E** respeitar os horários e tipos de alerta configurados nas preferências do usuário.

### RF17 - Excluir Tarefa
**Cenário:** Exclusão de tarefa por administrador
* **Dado** que um usuário com o papel de ADM acessa uma tarefa;
* **Quando** solicitar a exclusão da mesma;
* **Então** o sistema deve remover a tarefa da visualização ativa.

---

## Épico 05: Gestão Documental

### RF18 - Importar Documentos
**Cenário:** Upload de arquivos e exames
* **Dado** que o usuário deseja inserir um documento para a família;
* **Quando** selecionar um arquivo descritivo nos formatos PDF, PNG ou CSV;
* **E** o arquivo respeitar o limite de tamanho estabelecido (RNF12);
* **Então** o sistema deve armazenar o documento de forma segura e protegida (RNF02).

### RF19 e RF20 - Visualização e Exportação Confiável
**Cenário:** Acesso e download de documentos salvos
* **Dado** que o usuário tem permissão para ver os documentos da família;
* **Quando** visualizar os arquivos e solicitar a exportação de um deles;
* **Então** o sistema deve realizar o download no formato padrão adequado;
* **E** garantir que não haja perda de informações ou corrupção de dados (RNF13).

---

## Observações de Arquitetura e Usabilidade (Transversais)

* **Disponibilidade e Manutenção (RNF05):** O sistema deve ser estável 24/7. Em caso de atualizações que impactem o uso, um aviso prévio deve ser enviado via e-mail ou canal de transmissão do próprio sistema.
* **Segurança e Proteção (RNF02):** Todos os dados sensíveis e médicos devem ser criptografados e acessados apenas por pessoas autorizadas.
* **Compatibilidade (RNF09):** A interface deve ser fluida, responsiva e operar adequadamente em diferentes dispositivos móveis e tamanhos de tela (iOS e Android).