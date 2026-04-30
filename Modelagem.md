<html><head></head><body><h1>Modelagem de Casos de Teste</h1>
<p>Esta página centraliza todos os casos de teste modelados pelo projeto Amparo, organizados por técnica.<br>
Cada membro do grupo é responsável por documentar sua faixa de casos conforme definido na página <a href="https://claude.ai/chat/Modelo-de-Caso-de-Teste">Modelo de Caso de Teste</a>.</p>
<hr>
<h2>Partição de Equivalência</h2>

ID | Título | Referência | Status
-- | -- | -- | --
CT-PE-01 | Cadastro de usuário com e-mail válido | R1, T1 | P
CT-PE-02 | Cadastro de usuário com e-mail já existente | R1, T2 | P
CT-PE-03 | Login com credenciais corretas e incorretas | R2, T3 | P
CT-PE-04 | Exclusão de conta com e sem confirmação de senha | R3, T5 | P
CT-PE-05 | Atualização de e-mail com formato válido e inválido | R4, T7, T8 | P
CT-PE-06 | Cadastro de idoso com campos válidos e inválidos | R5, T11, T12 | P
CT-PE-07 | Criação de tarefa de medicamento com e sem campos obrigatórios | R9, F1, TF1, TF2 | P
CT-PE-08 | Acesso a rotas protegidas com e sem autenticação | R2, F3, TF5, TF6 | P
CT-PE-09 | Criação de tarefa com e sem responsável | R9, R13, F6, TF11 | P
CT-PE-10 | Upload de documento em formato válido e inválido | R18, F10, TF18, TF19 | P
CT-PE-11 | Exportação de documento com e sem integridade | R19, F8, TF15 | P
CT-PE-12 | Visualização de documentos com e sem permissão | R20, T34, T35 | P
CT-PE-13 | Criação de família com estrutura válida e inválida | R8, T16, T18 | P
CT-PE-14 | Alteração de status de tarefa por perfil válido e inválido | R14, T26 | P

</body></html># Modelagem de Casos de Teste

Esta página centraliza todos os casos de teste modelados pelo projeto Amparo, organizados por técnica.  
Cada membro do grupo é responsável por documentar sua faixa de casos conforme definido na página [[Modelo de Caso de Teste](https://claude.ai/chat/Modelo-de-Caso-de-Teste)](Modelo-de-Caso-de-Teste).

---

## Partição de Equivalência

| ID | Título | Referência | Status |
|---|---|---|---|
| [[CT-PE-01](https://claude.ai/chat/CT-PE-01)](CT-PE-01) | Cadastro de usuário com e-mail válido | R1, T1 | P |
| [[CT-PE-02](https://claude.ai/chat/CT-PE-02)](CT-PE-02) | Cadastro de usuário com e-mail já existente | R1, T2 | P |
| [[CT-PE-03](https://claude.ai/chat/CT-PE-03)](CT-PE-03) | Login com credenciais corretas e incorretas | R2, T3 | P |
| [[CT-PE-04](https://claude.ai/chat/CT-PE-04)](CT-PE-04) | Exclusão de conta com e sem confirmação de senha | R3, T5 | P |
| [[CT-PE-05](https://claude.ai/chat/CT-PE-05)](CT-PE-05) | Atualização de e-mail com formato válido e inválido | R4, T7, T8 | P |
| [[CT-PE-06](https://claude.ai/chat/CT-PE-06)](CT-PE-06) | Cadastro de idoso com campos válidos e inválidos | R5, T11, T12 | P |
| [[CT-PE-07](https://claude.ai/chat/CT-PE-07)](CT-PE-07) | Criação de tarefa de medicamento com e sem campos obrigatórios | R9, F1, TF1, TF2 | P |
| [[CT-PE-08](https://claude.ai/chat/CT-PE-08)](CT-PE-08) | Acesso a rotas protegidas com e sem autenticação | R2, F3, TF5, TF6 | P |
| [[CT-PE-09](https://claude.ai/chat/CT-PE-09)](CT-PE-09) | Criação de tarefa com e sem responsável | R9, R13, F6, TF11 | P |
| [[CT-PE-10](https://claude.ai/chat/CT-PE-10)](CT-PE-10) | Upload de documento em formato válido e inválido | R18, F10, TF18, TF19 | P |
| [[CT-PE-11](https://claude.ai/chat/CT-PE-11)](CT-PE-11) | Exportação de documento com e sem integridade | R19, F8, TF15 | P |
| [[CT-PE-12](https://claude.ai/chat/CT-PE-12)](CT-PE-12) | Visualização de documentos com e sem permissão | R20, T34, T35 | P |
| [[CT-PE-13](https://claude.ai/chat/CT-PE-13)](CT-PE-13) | Criação de família com estrutura válida e inválida | R8, T16, T18 | P |
| [[CT-PE-14](https://claude.ai/chat/CT-PE-14)](CT-PE-14) | Alteração de status de tarefa por perfil válido e inválido | R14, T26 | P |

---

## Análise de Valor de Borda

| ID | Título | Referência | Status |
|---|---|---|---|
| [[CT-AVB-01](https://claude.ai/chat/CT-AVB-01)](CT-AVB-01) | Limite mínimo de caracteres na senha | R1, TF22 | P |
| [[CT-AVB-02](https://claude.ai/chat/CT-AVB-02)](CT-AVB-02) | Limite de tamanho de arquivo no upload | R18, F10, TF20 | P |
| [[CT-AVB-03](https://claude.ai/chat/CT-AVB-03)](CT-AVB-03) | Disparo de notificação no limite do horário agendado | R15, F2, TF3, TF4 | P |
| [[CT-AVB-04](https://claude.ai/chat/CT-AVB-04)](CT-AVB-04) | Limite de tentativas de login antes do bloqueio | R2, T4 | P |
| [[CT-AVB-05](https://claude.ai/chat/CT-AVB-05)](CT-AVB-05) | Margem de tolerância de atraso de tarefa | R14, F5, TF9, TF10 | P |
| [[CT-AVB-06](https://claude.ai/chat/CT-AVB-06)](CT-AVB-06) | Limite de antecedência configurável para notificação | R16, T28 | P |
| [[CT-AVB-07](https://claude.ai/chat/CT-AVB-07)](CT-AVB-07) | Limite de caracteres no nome da tarefa | R9, T21 | P |
| [[CT-AVB-08](https://claude.ai/chat/CT-AVB-08)](CT-AVB-08) | Limite de frequência de recorrência de tarefa | R9, F4, TF7, TF8 | P |
| [[CT-AVB-09](https://claude.ai/chat/CT-AVB-09)](CT-AVB-09) | Limite de dose no cadastro de medicamento | R9, F1, TF2 | P |
| [[CT-AVB-10](https://claude.ai/chat/CT-AVB-10)](CT-AVB-10) | Limite de quantidade de doses diárias | R9, F1, TF1 | P |
| [[CT-AVB-11](https://claude.ai/chat/CT-AVB-11)](CT-AVB-11) | Limite de imutabilidade do histórico | R14, F9, TF16, TF17 | P |
| [[CT-AVB-12](https://claude.ai/chat/CT-AVB-12)](CT-AVB-12) | Timeout de sessão após inatividade | R2, F3, TF30 | P |
| [[CT-AVB-13](https://claude.ai/chat/CT-AVB-13)](CT-AVB-13) | Limite de membros por família | R8, T17, T19 | P |
| [[CT-AVB-14](https://claude.ai/chat/CT-AVB-14)](CT-AVB-14) | Limite de documentos armazenados por família | R18, T31 | P |

---

## Tabela de Decisão

| ID | Título | Referência | Status |
|---|---|---|---|
| [[CT-TD-01](https://claude.ai/chat/CT-TD-01)](CT-TD-01) | Permissões de exclusão de tarefa por perfil | R17, F7, TF13 | P |
| [[CT-TD-02](https://claude.ai/chat/CT-TD-02)](CT-TD-02) | Transição automática de status da tarefa | R14, F5, TF9, TF10 | P |
| [[CT-TD-03](https://claude.ai/chat/CT-TD-03)](CT-TD-03) | Acesso a rotas protegidas conforme autenticação | R2, F3, TF5, TF6 | P |
| [[CT-TD-04](https://claude.ai/chat/CT-TD-04)](CT-TD-04) | Permissões de edição de tarefa por perfil | R17, F7, TF14 | P |
| [[CT-TD-05](https://claude.ai/chat/CT-TD-05)](CT-TD-05) | Geração de recorrência conforme tipo de frequência | R9, F4, TF7, TF8 | P |
| [[CT-TD-06](https://claude.ai/chat/CT-TD-06)](CT-TD-06) | Notificação conforme status da tarefa | R15, R16, F2, TF3, TF4 | P |
| [[CT-TD-07](https://claude.ai/chat/CT-TD-07)](CT-TD-07) | Controle de acesso à edição de dados do idoso | R6, T13 | P |
| [[CT-TD-08](https://claude.ai/chat/CT-TD-08)](CT-TD-08) | Exportação de documento conforme permissão | R19, F8, TF15 | P |
| [[CT-TD-09](https://claude.ai/chat/CT-TD-09)](CT-TD-09) | Imutabilidade do histórico por perfil e operação | R14, F9, TF16, TF17 | P |
| [[CT-TD-10](https://claude.ai/chat/CT-TD-10)](CT-TD-10) | Criação de tipo de tarefa conforme perfil | R10, T22 | P |
| [[CT-TD-11](https://claude.ai/chat/CT-TD-11)](CT-TD-11) | Atribuição de responsável conforme perfil | R13, F6, T25 | P |
| [[CT-TD-12](https://claude.ai/chat/CT-TD-12)](CT-TD-12) | Remoção de responsável conforme perfil | R13, F6 | P |
| [[CT-TD-13](https://claude.ai/chat/CT-TD-13)](CT-TD-13) | Exclusão de conta conforme autenticação | R3, T5 | P |
| [[CT-TD-14](https://claude.ai/chat/CT-TD-14)](CT-TD-14) | Validação de campos obrigatórios no cadastro de idoso | R5, T11, T12 | P |