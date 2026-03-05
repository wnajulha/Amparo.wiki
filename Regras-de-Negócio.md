# 📖 Regras de Negócio - Amparo

## R01 - Criação de Roles Arquiteturais.
* **Premissa:** Permitir agrupar usuários em um núcleo de cuidado chamado "Família".
* **Restrição:** Uma família só pode ser criada e mantida no sistema se contiver, obrigatoriamente, no mínimo um (1) perfil de idoso e um (1) perfil de pessoa responsável.

## R02 - Cadastro do Idoso
* **Premissa:** Permitir o registro e acompanhamento de perfis dedicados aos idosos assistidos pela família.
* **Restrição:** A conclusão do cadastro exige o preenchimento obrigatório dos seguintes dados: Nome, Data de Nascimento, Condições médicas relevantes (ex: Diabetes, Alzheimer), Alergias e Contato de Emergência.

## R03 - Administrador
* **Premissa:** A família possui uma hierarquia de permissões, incluindo o papel de "Administrador", que é atribuído inicialmente ao criador do grupo familiar.
* **Restrição:** É obrigatório que cada família tenha pelo menos um (1) membro com o status de administrador em todos os momentos.

## R04 - Criação de Tarefas
* **Premissa:** A agenda do idoso é colaborativa, permitindo que qualquer membro pertencente à família crie e atribua tarefas.
* **Restrição:** Nenhuma tarefa pode ser salva no sistema sem que os campos Nome, Tipo de Atividade, Frequência, Data de Início e Responsável estejam preenchidos.

## R05 - Exclusão/Edição de Tarefas
* **Premissa:** As tarefas cadastradas na agenda do idoso são passíveis de alteração (edição) ou remoção (exclusão).
* **Restrição:** O sistema bloqueia a edição ou exclusão de tarefas para membros comuns; essas ações são estritamente restritas ao membro que criou a referida tarefa ou aos membros com perfil de Administrador.

## R06 - Tipos de Tarefas
* **Premissa:** As tarefas são organizadas e categorizadas por tipos pré-estabelecidos para facilitar a gestão médica e rotineira.
* **Restrição 1:** É obrigatório associar cada tarefa a um dos tipos base (Administração de Medicamentos, Consultas Médicas, Atividades Físicas, Rotinas Alimentares, Exames Periódicos, Compromissos Diversos).
* **Restrição 2:** O sistema impede que membros comuns criem novas categorias de tarefas; a adição de novos tipos é privilégio exclusivo dos Administradores.

## R07 - Disposição/Permanência da Tarefa
* **Premissa:** Suportar o agendamento de eventos únicos (não recorrentes) e contínuos (recorrentes) a partir de uma data de início específica.
* **Restrição:** Para tarefas marcadas como recorrentes, é obrigatório definir um padrão exato de repetição, sendo aceitos apenas os intervalos: diário, semanal ou mensal.

## R08 - Status da Tarefa
* **Premissa:** O ciclo de vida e a execução de cada tarefa são monitorados por meio de estados (status).
* **Restrição 1:** É obrigatório definir uma margem de tolerância (período máximo de atraso) para as tarefas.
* **Restrição 2:** O sistema deve alterar automaticamente o status para "Atrasada" dentro do período de tolerância e para "Perdida/Não concluída" assim que esse limite expirar.

## R09 - Responsável da Tarefa
* **Premissa:** Permitir a delegação de tarefas, onde qualquer membro pode atribuir a execução a si mesmo ou a outro participante da família.
* **Restrição 1:** É proibido criar ou manter uma tarefa sem nenhum responsável (exigência de no mínimo 1).
* **Restrição 2:** A remoção de um responsável específico só pode ser executada por ele mesmo (quem assumiu a tarefa) ou por um Administrador.

## R10 - Histórico de Tarefas
* **Premissa:** Atuar como um log de auditoria, registrando todas as criações, alterações e estatísticas de conclusão das tarefas, permitindo filtros avançados (por status, frequência e responsáveis).
* **Restrição:** Os dados de registro histórico são definitivos e imutáveis; o sistema proíbe a exclusão do histórico sob qualquer circunstância.

## R11 - Notificação de Tarefa
* **Premissa:** Possuir um módulo de alertas proativos para avisar a família sobre compromissos próximos, permitindo a personalização do tempo de antecedência (horas ou dias).
* **Restrição:** Caso uma tarefa passe da data/hora programada sem conclusão, o sistema é obrigado a disparar notificações com periodicidade diária alertando sobre o atraso ou perda.

## R12 - Armazenamento de Documentos
* **Premissa:** Fornecer um módulo de cofre digital/repositório para a gestão do prontuário do idoso.
* **Restrição:** O módulo deve, obrigatoriamente, suportar as operações completas de visualização nativa, importação de novos arquivos e exportação de dados (receitas, exames e histórico médico).