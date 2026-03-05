# 📖 Regras de Negócio - Amparo

## R01 - Gerenciamento da Estrutura Familiar e Papéis de Usuário
**Premissa:**  
Permitir agrupar usuários em um núcleo de cuidado chamado **"Família"**.

**Restrição:**  
Uma família só pode ser criada e mantida no sistema se contiver, obrigatoriamente, no mínimo:
- 1 perfil de **idoso**
- 1 perfil de **pessoa responsável**

---

## R02 - Cadastro e Registro de Informações do Idoso
**Premissa:**  
Permitir o registro e acompanhamento de perfis dedicados aos idosos assistidos pela família.

**Restrição:**  
A conclusão do cadastro exige o preenchimento obrigatório dos seguintes dados:

- Nome
- Data de Nascimento
- Condições médicas relevantes (ex: Diabetes, Alzheimer)
- Alergias
- Contato de Emergência

---

## R03 - Gerenciamento de Permissões e Administradores da Família
**Premissa:**  
A família possui uma hierarquia de permissões, incluindo o papel de **Administrador**, que é atribuído inicialmente ao criador do grupo familiar.

**Restrição:**  
É obrigatório que cada família tenha **pelo menos um membro com o status de Administrador em todos os momentos**.

---

## R04 - Criação e Registro de Tarefas na Agenda do Idoso
**Premissa:**  
A agenda do idoso é colaborativa, permitindo que qualquer membro pertencente à família crie e atribua tarefas.

**Restrição:**  
Nenhuma tarefa pode ser salva no sistema sem que os seguintes campos estejam preenchidos:

- Nome da tarefa
- Tipo de atividade
- Frequência
- Data de início
- Responsável

---

## R05 - Controle de Edição e Exclusão de Tarefas
**Premissa:**  
As tarefas cadastradas na agenda do idoso podem ser alteradas (edição) ou removidas (exclusão).

**Restrição:**  
O sistema bloqueia a edição ou exclusão de tarefas para **membros comuns**.  
Essas ações são restritas apenas a:

- O membro que criou a tarefa
- Membros com perfil de **Administrador**

---

## R06 - Classificação e Gerenciamento de Tipos de Tarefas
**Premissa:**  
As tarefas são organizadas e categorizadas por tipos pré-estabelecidos para facilitar a gestão médica e rotineira.

**Restrição 1:**  
É obrigatório associar cada tarefa a um dos seguintes tipos base:

- Administração de Medicamentos
- Consultas Médicas
- Atividades Físicas
- Rotinas Alimentares
- Exames Periódicos
- Compromissos Diversos

**Restrição 2:**  
O sistema impede que **membros comuns criem novas categorias de tarefas**.  
A adição de novos tipos é privilégio exclusivo dos **Administradores**.

---

## R07 - Definição de Frequência e Recorrência das Tarefas
**Premissa:**  
Suportar o agendamento de eventos **únicos (não recorrentes)** e **contínuos (recorrentes)** a partir de uma data de início específica.

**Restrição:**  
Para tarefas marcadas como recorrentes, é obrigatório definir um padrão de repetição, sendo aceitos apenas os seguintes intervalos:

- Diário
- Semanal
- Mensal

---

## R08 - Controle de Status e Atraso de Tarefas
**Premissa:**  
O ciclo de vida e a execução de cada tarefa são monitorados por meio de estados (status).

**Restrição 1:**  
É obrigatório definir uma **margem de tolerância (período máximo de atraso)** para as tarefas.

**Restrição 2:**  
O sistema deve alterar automaticamente o status da tarefa:

- Para **"Atrasada"** dentro do período de tolerância
- Para **"Perdida/Não concluída"** quando esse limite for ultrapassado

---

## R09 - Gerenciamento de Responsáveis pelas Tarefas
**Premissa:**  
Permitir a delegação de tarefas, onde qualquer membro pode atribuir a execução a si mesmo ou a outro participante da família.

**Restrição 1:**  
É proibido criar ou manter uma tarefa **sem responsável** (mínimo de 1).

**Restrição 2:**  
A remoção de um responsável só pode ser executada por:

- O próprio responsável pela tarefa
- Um **Administrador**

---

## R10 - Registro e Imutabilidade do Histórico de Tarefas
**Premissa:**  
Atuar como um **log de auditoria**, registrando todas as:

- Criações
- Alterações
- Estatísticas de conclusão das tarefas

Permitindo filtros avançados por:

- Status
- Frequência
- Responsáveis

**Restrição:**  
Os dados de registro histórico são **definitivos e imutáveis**.  
O sistema proíbe a exclusão do histórico sob qualquer circunstância.

---

## R11 - Sistema de Notificações e Alertas de Tarefas
**Premissa:**  
Possuir um módulo de **alertas proativos** para avisar a família sobre compromissos próximos, permitindo a personalização do tempo de antecedência (horas ou dias).

**Restrição:**  
Caso uma tarefa ultrapasse a data ou hora programada sem conclusão, o sistema deve disparar **notificações diárias** alertando sobre:

- Atraso da tarefa
- Perda da tarefa

---

## R12 - Gerenciamento e Armazenamento de Documentos Médicos
**Premissa:**  
Fornecer um módulo de **cofre digital/repositório** para a gestão do prontuário do idoso.

**Restrição:**  
O módulo deve obrigatoriamente suportar as seguintes operações:

- Visualização nativa de documentos
- Importação de novos arquivos
- Exportação de dados

Exemplos de documentos armazenados:

- Receitas médicas
- Exames
- Histórico médico