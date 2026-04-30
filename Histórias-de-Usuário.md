# Histórias de Usuário 

## Para essas histórias de usuários serão utilizadas como referência, as personas que estão declaradas na página de Wiki https://github.com/wnajulha/Amparo/wiki/Personas-do-Sistema

## Estrutura Padrão
Como - Personal/Perfil ("Como um idoso....")
Quero  - Funcionalidade
Para - Objetivo

---

# Gestão de Família / Grupo

## HU 1 - Criação de família

**Como** Usuário  
**Quero** criar uma "família" no sistema com ao menos um idoso e um responsável  
**Para** organizar o cuidado do idoso de forma completa.  

## HU 2 - Cadastro do Idoso

**Como** Admin da família  
**Quero** Cadastrar um idoso  
**Para** Manter um registro completo de saúde, contendo dados importantes  
         do idoso, como: nome, data de nascimento, condições médicas, alergias  
         e contato de emergência.  

## HU 3- Administrador  

**Como** Criador da família  
**Quero** Ter total controle da família dentro do sistema, podendo alterar informações e monitorar o idoso de perto  
**Para** Acessar todas as funções dentro da família sem precisar de configuração extra e poder delegar responsabilidades de gestão.  

## HU 4 - Criação de Tarefas  

**Como** Membro da família  
**Quero** Criar uma tarefa com nome, tipo, frequência, data, início e responsável  
**Para** Registrar um compromisso de cuidado na agenda do idoso.  

## HU 5 - Exclusão de Tarefas  

**Como** Admin  
**Quero** Excluir ou editar qualquer tarefa da família  
**Para** Manter a agenda organizada e correta e corrigir ou cancelar compromissos do idoso.

## HU 6 - Definir papéis

**Como** Admin da família  
**Quero** adicionar as funções **"Membro da Família"** e **"Idoso"** às pessoas do grupo  
**Para** delimitar as permissões de cada integrante.

## HU 7 - Tipos de Tarefas

**Como** Membro da família  
**Quero** Selecionar o tipo da tarefa entre as categorias disponíveis  
**Para** classificar corretamente cada cuidado prestado ao idoso.  

**Como** Admin  
**Quero** Adicionar novos tipos de atividade ao sistema  
**Para** Adaptar as categorias às necessidades da família.  

## HU 8 - Disposição / Permanência da Tarefa  

**Como** Membro da família  
**Quero** Indicar se uma tarefa é recorrente ou avulsa  
**Para** garantir que o sistema gere ou não repita ocorrências.  

**Como** Membro da família  
**Quero** Definir a frequência de uma tarefa recorrente (diária, semanal, mensal ou anual)  
**Para** Que o sistema programe as ocorrências automaticamente.  

## HU 9 - Status da Tarefa  

**Como** Responsável  
**Quero** Marcar uma tarefa como concluída após realizá-la  
**Para** Registrar o cuidado prestado ao idoso.  

**Como** Membro da família  
**Quero** Definir um período máximo de atraso para uma tarefa  
**Para** Que o sistema a classifique corretamente como atrasada ou em dia.  

**Como** Membro da família  
**Quero** Que uma tarefa seja marcada automaticamente como **Perdida** quando passar do período de atraso  
**Para** Registrar falhas no cuidado sem intervenção manual.  

## HU 10 - Responsável da Tarefa  

**Como** Membro da família  
**Quero** Me adicionar como responsável de uma tarefa  
**Para** Assumir voluntariamente um compromisso de cuidado  

**Como** Responsável  
**Quero** Me remover da lista de responsáveis de uma tarefa  
**Para** Indicar que não poderei mais cumpri-la.  

**Como** Admin  
**Quero** Remover e adicionar qualquer responsável de uma tarefa  
**Para** Manter a lista de responsáveis atualizada.  

## HU 11 - Histórico de Tarefas  

**Como** Membro da família  
**Quero** Visualizar o histórico completo de tarefas criadas e alteradas  
**Para** Acompanhar a evolução dos cuidados do idoso.  

**Como** Membro da família  
**Quero** Filtrar o histórico por status (Concluída, Atrasada, Não Concluída)  
**Para** Encontrar rapidamente as informações relevantes.  

**Como** Membro da família  
**Quero** Ver a frequência de cumprimento e os responsáveis mais frequentes por tarefa  
**Para** Avaliar a consistência dos cuidados prestados ao idoso.  

## HU 12 - Notificação de Tarefa  

**Como** Membro da família  
**Quero** Configurar com quantas horas ou dias de antecedência recebo notificações das tarefas  
**Para** Me preparar para os compromissos de cuidado.  

**Como** Membro da família  
**Quero** Receber notificações diárias sobre tarefas atrasadas  
**Para** Agir antes que se tornem **Perdidas**  

**Como** Membro da família  
**Quero** Ser notificado quando uma tarefa passar de **Atrasada** para **Perdida**  
**Para** Registrar a ocorrência e tomar providências sobre.  

## HU 13 - Armazenamento de Documentos  

**Como** Membro da família  
**Quero** Importar documentos médicos (consultas, exames, receitas) para o sistema  
**Para** Centralizar o histórico de saúde do idoso.  

**Como** Membro da família  
**Quero** Visualizar documentos diretamente no sistema  
**Para** Acessar informações médicas sem precisar baixar o arquivo.  

**Como** Membro da família  
**Quero** Exportar documentos do sistema  
**Para** Compartilhar com médicos ou outros profissionais de saúde

---

# Gestão de Consultas

## HU 1 - Cadastrar consultas

**Como** Admin ou Membro da família  
**Quero** adicionar consultas com as seguintes informações:

- Data  
- Horário  
- Localidade  
- Médico  

**Para** manter controle das consultas do idoso.

## HU 2 - Configurar lembretes de consultas

**Como** Admin ou Membro da família  
**Quero** configurar alarmes/lembretes das consultas  
**Para** ser lembrado na data e horário definidos.

## HU 3 - Adicionar anexos às consultas

**Como** Admin ou Membro da família  
**Quero** anexar documentos às consultas, como:

- Prescrições médicas  
- Laudos  
- Resultados  

**Para** armazenar todas as informações relevantes da consulta.

---

# Gestão de Medicamentos

## HU 1 - Cadastrar medicamentos

**Como** Admin ou Membro da família  
**Quero** adicionar medicamentos informando:

- Horário  
- Dose  
- Quantidade de doses diárias  
- Dias de uso  

**Para** que o idoso seja notificado corretamente.

## HU 2 - Configurar lembretes de medicamentos

**Como** Admin ou Membro da família  
**Quero** configurar alarmes/lembretes dos medicamentos  
**Para** garantir que as doses não sejam esquecidas.

---

# Experiência do Idoso

## HU 1 - Receber notificações

**Como** Idoso  
**Quero** receber notificações (do aplicativo ou alarmes) sobre minhas tarefas (consultas, remédios, etc.)  
**Para** não esquecer minhas atividades.

## HU 2 - Acesso simplificado

**Como** Idoso  
**Quero** acessar o aplicativo sem precisar realizar login  
**Para** entrar na família/grupo e receber notificações com facilidade.