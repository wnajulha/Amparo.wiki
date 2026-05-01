<h1>Modelagem de Casos de Teste</h1>
<p>Esta página centraliza todos os casos de teste modelados pelo projeto Amparo, organizados por técnica.<br>
Cada membro do grupo é responsável por documentar sua faixa de casos conforme definido na página Modelo de Caso de Teste.</p>
<hr>

## Partição de Equivalência

| ID | Título | Referência | Status |
|---|---|---|---|
| [CT-PE-01](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Cadastro de usuário com e-mail válido | R1, T1 | P |
| [CT-PE-02](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Cadastro de usuário com e-mail já existente | R1, T2 | P |
| [CT-PE-03](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Login com credenciais corretas e incorretas | R2, T3 | P |
| [CT-PE-04](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Exclusão de conta com e sem confirmação de senha | R3, T5 | P |
| [CT-PE-05](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Atualização de e-mail com formato válido e inválido | R4, T7, T8 | P |
| [CT-PE-06](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Cadastro de idoso com campos válidos e inválidos | R5, T11, T12 | P |
| [CT-PE-07](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Criação de tarefa de medicamento com e sem campos obrigatórios | R9, F1, TF1, TF2 | P |
| [CT-PE-08](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Acesso a rotas protegidas com e sem autenticação | R2, F3, TF5, TF6 | P |
| [CT-PE-09](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Criação de tarefa com e sem responsável | R9, R13, F6, TF11 | P |
| [CT-PE-10](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Upload de documento em formato válido e inválido | R18, F10, TF18, TF19 | P |
| [CT-PE-11](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Exportação de documento com e sem integridade | R19, F8, TF15 | P |
| [CT-PE-12](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Visualização de documentos com e sem permissão | R20, T34, T35 | P |
| [CT-PE-13](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Criação de família com estrutura válida e inválida | R8, T16, T18 | P |
| [CT-PE-14](https://github.com/wnajulha/Amparo/wiki/Partição-de-equivalência) | Alteração de status de tarefa por perfil válido e inválido | R14, T26 | P |

---

## Análise de Valor de Borda

| ID | Título | Referência | Status |
|---|---|---|---|
| [CT-AVB-01](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite mínimo de caracteres na senha | R1, TF22 | P |
| [CT-AVB-02](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de tamanho de arquivo no upload | R18, F10, TF20 | P |
| [CT-AVB-03](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Disparo de notificação no limite do horário agendado | R15, F2, TF3, TF4 | P |
| [CT-AVB-04](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de tentativas de login antes do bloqueio | R2, T4 | P |
| [CT-AVB-05](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Margem de tolerância de atraso de tarefa | R14, F5, TF9, TF10 | P |
| [CT-AVB-06](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de antecedência configurável para notificação | R16, T28 | P |
| [CT-AVB-07](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de caracteres no nome da tarefa | R9, T21 | P |
| [CT-AVB-08](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de frequência de recorrência de tarefa | R9, F4, TF7, TF8 | P |
| [CT-AVB-09](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de dose no cadastro de medicamento | R9, F1, TF2 | P |
| [CT-AVB-10](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de quantidade de doses diárias | R9, F1, TF1 | P |
| [CT-AVB-11](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de imutabilidade do histórico | R14, F9, TF16, TF17 | P |
| [CT-AVB-12](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Timeout de sessão após inatividade | R2, F3, TF30 | P |
| [CT-AVB-13](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de membros por família | R8, T17, T19 | P |
| [CT-AVB-14](https://github.com/wnajulha/Amparo/wiki/Análise-de-valor-de-borda) | Limite de documentos armazenados por família | R18, T31 | P |

---

## Tabela de Decisão

| ID | Título | Referência | Status |
|---|---|---|---|
| [CT-TD-01](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Permissões de exclusão de tarefa por perfil | R17, F7, TF13 | P |
| [CT-TD-02](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Transição automática de status da tarefa | R14, F5, TF9, TF10 | P |
| [CT-TD-03](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Acesso a rotas protegidas conforme autenticação | R2, F3, TF5, TF6 | P |
| [CT-TD-04](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Permissões de edição de tarefa por perfil | R17, F7, TF14 | P |
| [CT-TD-05](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Geração de recorrência conforme tipo de frequência | R9, F4, TF7, TF8 | P |
| [CT-TD-06](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Notificação conforme status da tarefa | R15, R16, F2, TF3, TF4 | P |
| [CT-TD-07](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Controle de acesso à edição de dados do idoso | R6, T13 | P |
| [CT-TD-08](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Exportação de documento conforme permissão | R19, F8, TF15 | P |
| [CT-TD-09](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Imutabilidade do histórico por perfil e operação | R14, F9, TF16, TF17 | P |
| [CT-TD-10](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Criação de tipo de tarefa conforme perfil | R10, T22 | P |
| [CT-TD-11](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Atribuição de responsável conforme perfil | R13, F6, T25 | P |
| [CT-TD-12](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Remoção de responsável conforme perfil | R13, F6 | P |
| [CT-TD-13](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Exclusão de conta conforme autenticação | R3, T5 | P |
| [CT-TD-14](https://github.com/wnajulha/Amparo/wiki/Tabela-de-decisão) | Validação de campos obrigatórios no cadastro de idoso | R5, T11, T12 | P |