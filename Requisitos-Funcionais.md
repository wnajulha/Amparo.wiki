cat > /mnt/user-data/outputs/requisitos-funcionais.md << 'EOF'
# ⚙️ REQUISITOS FUNCIONAIS

---

## RF1 - Cadastrar Usuário

**Classificação:** Funcional

**Descrição:** O sistema deve permitir ao usuário ser capaz de entrar no sistema, criando uma conta e inserindo suas informações no App.

**Origem:** R01

---

## RF2 - Realizar Login

**Classificação:** Funcional

**Descrição:** O sistema deve permitir o usuário entrar em uma conta já existente com suas credenciais.

**Origem:** R01

---

## RF3 - Excluir Conta

**Classificação:** Funcional

**Descrição:** O sistema deve permitir o usuário deletar sua própria conta.

**Origem:** ?

---

## RF4 - Atualizar Dados do Perfil

**Classificação:** Funcional

**Descrição:** O usuário deve poder editar o próprio perfil.

**Origem:** ?

---

## RF5 - Cadastrar um Usuário Especial

**Classificação:** Funcional

**Descrição:** O sistema deve permitir que um usuário cadastre outro usuário, que será como um convidado.

**Origem:** RN2

---

## RF6 - Editar o Usuário Convidado

**Classificação:** Funcional

**Descrição:** O sistema deve permitir ao usuário responsável que edite informações sobre o seu convidado.

**Origem:** RN2

---

## RF7 - Criar uma Família

**Classificação:** Funcional

**Descrição:** Um usuário poderá criar um grupo e convidar outros usuários para esse grupo.

**Origem:** RN1 e RN3

---

## RF8 - Criar Tarefas

**Classificação:** Funcional

**Descrição:** Todos os usuários dentro de uma família poderão criar tarefas relacionadas ao cuidado com o idoso.

**Origem:** RN4

---

## RF9 - Definir Tipos de Tarefas

**Classificação:** Funcional

**Descrição:** Deve ser possível definir um tipo para as tarefas que estão sendo criadas.

**Origem:** RN4 e RN6

---

## RF10 - Visualizar Tarefas

**Classificação:** Funcional

**Descrição:** Todos os usuários dentro de uma família poderão visualizar tarefas relacionadas ao cuidado com o idoso.

**Origem:** R07 e R10

---

## RF11 - Filtrar Visualização por Tarefa

**Classificação:** Funcional

**Descrição:** O sistema deve permitir ao usuário dentro de uma família filtrar por qual tarefa ele deseja ver.

**Origem:** R07 e R10

---

## RF12 - Definir Responsável pela Tarefa

**Classificação:** Funcional

**Descrição:** Todos os usuários dentro de uma família devem ser capazes de atribuir um responsável para a tarefa.

**Origem:** R09

---

## RF13 - Alterar Status de uma Tarefa

**Classificação:** Funcional

**Descrição:** O usuário deve ser capaz de interagir com as tarefas e determinar qual o status da tarefa.

**Origem:** R08

---

## RF14 - Notificar Tarefa

**Classificação:** Funcional

**Descrição:** O sistema deve notificar todos os membros da família sobre tarefas agendadas para um idoso.

**Origem:** RN11

---

## RF15 - Configurar Notificações

**Classificação:** Funcional

**Descrição:** O usuário deve ter a capacidade de definir suas preferências de notificação.

**Origem:** RN11

---

## RF16 - Excluir Tarefa

**Classificação:** Funcional

**Descrição:** O usuário com a role de ADM poderá excluir uma tarefa.

**Origem:** RN5
EOF