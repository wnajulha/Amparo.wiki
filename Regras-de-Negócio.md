# 📖 Regras de Negócio - Amparo


//Remover as açÕes do sistema!
## 📋 R01 - Criação de Famílias
- O permite a criação de uma família, que deve conter **no mínimo um idoso e uma pessoa responsável**.

## 📋 R02 - Cadastro do Idoso 
- Os idosos cadastrados devem conter os seguintes campos registrados: 
   * **Nome**;
   * **Data de Nascimento**;
   * **Condições médicas relevantes** (quadros como: Diabetes, Alzheimer, Demência etc);
   * **Alergias**;
   * **Contato de Emergências**.

## 📋 R03 - Administrador
- Cada família conterá **um ou mais administradores**, sendo definido como administrador o criador da família.

## 📋 R04 - Criação de tarefas
- Cada membro da família pode criar tarefas e atribuí-las a agenda do idoso em questão.
- As tarefas tem campos obrigatórios como: 
   * **Nome**;
   * **Tipo de Atividade**;
   * **Frequência**;
   * **Data de Início**;
   * **Responsável**.

## 📋 R05 - Exclusão de Tarefas 
- Somente **membros administradores e criadores das tarefas poderão excluir/editar as tarefas**. Os membros que não são administradores e não criaram a tarefa em questão, não podem excluir ou editar ela.

## 📋 R06 - Tipos de Tarefas
- Todas as tarefas tem tipos específicos e só podem ser criadas se associadas a uma dessas, sendo: 
   * **Administração de Medicamentos**; 
   * **Consultas Médicas**; 
   * **Atividades Físicas**; 
   * **Rotinas Alimentares**; 
   * **Exames Periódicos**; 
   * **Compromissos Diversos**.
- **Somente os administradores podem adicionar novos tipos de atividades**.

## 📋 R07 - Disposição/Permanência da Tarefa
- As tarefas são criadas com uma data específica, mas são separadas em dois tipos: **recorrentes e não recorrentes**, basicamente isso garante se elas se repetem com certa frequência ou se são um compromisso atípico, e **caso elas se repitam**, o membro criador deve informar a frequência: **diária, semanal e mensal**.
- As tarefas diárias vão se repetir todos os dias, as semanais semanalmente e assim por diante.

## 📋 R08 - Status da Tarefa
- Todas as tarefas tem um status podendo ser: 
   * **Concluída**;
   * **Atrasada**(o usuário deve informar o período máximo de atraso);
   * **Perdida/Não concluída**(caso passe do período aceito de atraso).

## 📋 R09 - Responsável da Tarefa
- Todas as tarefas devem ter **no mínimo 1 responsável**, podendo ser adicionado um responsável por qualquer membro e excluido por quem se colocou como responsável ou pelo administrador. 

## 📋 R10 - Histórico de Tarefas
- O sistema deve **guardar um histórico de todas as tarefas que foram criadas e alteradas**, o histórico não pode ser apagado.
- Sendo possível **filtrar e visualizar**: 
   * **Tarefas concluídas**;
   * **Atrasadas**;
   * **Não concluídas**; 
   * **Frequência de cumprimento da tarefa**;
   * **Responsáveis mais frequentes**.

## 📋 R11 - Notificação de Tarefa
- O sistema deve **notificar todos os membros da família da tarefa que está marcada**, podendo ser editado o em quanto tempo começarão as notificações (horas ou dias antes da tarefa). 
- O sistema deve **notificar diariamente a respeito das tarefas atrasadas e quando elas passam do prazo de atraso** e se tornam Perdidas/Não concluídas.

## 📋 R12 - Armazenamento de Documentos
- Deve ser possível **visualizar/(importar e exportar) documentos de consultas realizadas, exames, medicamentos administrados e histórico médico**.