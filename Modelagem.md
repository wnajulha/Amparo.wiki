<html><head></head><body><h1>Modelagem de Casos de Teste</h1>
<p>Esta página centraliza todos os casos de teste modelados pelo projeto Amparo, organizados por técnica.<br>
Cada membro do grupo é responsável por documentar sua faixa de casos conforme definido na página <a href="https://claude.ai/chat/Modelo-de-Caso-de-Teste">Modelo de Caso de Teste</a>.</p>
<hr>
<h2>Partição de Equivalência</h2>

ID | Título | Referência | Membro | Status
-- | -- | -- | -- | --
CT-PE-01 | Criação de tarefa de medicamento com campos válidos | R9, F1 | Membro 1 | P
CT-PE-02 | Criação de tarefa de medicamento sem campo obrigatório | R9, F1 | Membro 1 | P
CT-PE-03 | Upload de documento em formato inválido | R18, F10 | Membro 2 | P
CT-PE-04 | Upload de documento em formato válido | R18, F10 | Membro 2 | P
CT-PE-05 | Cadastro de usuário com e-mail válido | R1 | Membro 3 | P
CT-PE-06 | Cadastro de usuário com e-mail inválido | R1 | Membro 3 | P
CT-PE-07 | Login com credenciais corretas | R2, F3 | Membro 4 | P
CT-PE-08 | Login com senha incorreta | R2, F3 | Membro 4 | P
CT-PE-09 | Criação de tarefa sem responsável | R9, F6 | Membro 5 | P
CT-PE-10 | Criação de tarefa com responsável válido | R9, F6 | Membro 5 | P
CT-PE-11 | Exportação de documento com integridade | R19, F8 | Membro 6 | P
CT-PE-12 | Exportação de documento corrompido | R19, F8 | Membro 6 | P
CT-PE-13 | Criação de família com estrutura válida | R8 | Membro 7 | P
CT-PE-14 | Criação de família sem idoso cadastrado | R8 | Membro 7 | P

</body></html># Modelagem de Casos de Teste

Esta página centraliza todos os casos de teste modelados pelo projeto Amparo, organizados por técnica.  
Cada membro do grupo é responsável por documentar sua faixa de casos conforme definido na página [[Modelo de Caso de Teste](https://claude.ai/chat/Modelo-de-Caso-de-Teste)](Modelo-de-Caso-de-Teste).

---

## Partição de Equivalência

| ID | Título | Referência | Membro | Status |
|---|---|---|---|---|
| [[CT-PE-01](https://claude.ai/chat/Modelagem-CT-PE-01)](Modelagem-CT-PE-01) | Criação de tarefa de medicamento com campos válidos | R9, F1 | Membro 1 | P |
| [[CT-PE-02](https://claude.ai/chat/Modelagem-CT-PE-02)](Modelagem-CT-PE-02) | Criação de tarefa de medicamento sem campo obrigatório | R9, F1 | Membro 1 | P |
| [[CT-PE-03](https://claude.ai/chat/Modelagem-CT-PE-03)](Modelagem-CT-PE-03) | Upload de documento em formato inválido | R18, F10 | Membro 2 | P |
| [[CT-PE-04](https://claude.ai/chat/Modelagem-CT-PE-04)](Modelagem-CT-PE-04) | Upload de documento em formato válido | R18, F10 | Membro 2 | P |
| [[CT-PE-05](https://claude.ai/chat/Modelagem-CT-PE-05)](Modelagem-CT-PE-05) | Cadastro de usuário com e-mail válido | R1 | Membro 3 | P |
| [[CT-PE-06](https://claude.ai/chat/Modelagem-CT-PE-06)](Modelagem-CT-PE-06) | Cadastro de usuário com e-mail inválido | R1 | Membro 3 | P |
| [[CT-PE-07](https://claude.ai/chat/Modelagem-CT-PE-07)](Modelagem-CT-PE-07) | Login com credenciais corretas | R2, F3 | Membro 4 | P |
| [[CT-PE-08](https://claude.ai/chat/Modelagem-CT-PE-08)](Modelagem-CT-PE-08) | Login com senha incorreta | R2, F3 | Membro 4 | P |
| [[CT-PE-09](https://claude.ai/chat/Modelagem-CT-PE-09)](Modelagem-CT-PE-09) | Criação de tarefa sem responsável | R9, F6 | Membro 5 | P |
| [[CT-PE-10](https://claude.ai/chat/Modelagem-CT-PE-10)](Modelagem-CT-PE-10) | Criação de tarefa com responsável válido | R9, F6 | Membro 5 | P |
| [[CT-PE-11](https://claude.ai/chat/Modelagem-CT-PE-11)](Modelagem-CT-PE-11) | Exportação de documento com integridade | R19, F8 | Membro 6 | P |
| [[CT-PE-12](https://claude.ai/chat/Modelagem-CT-PE-12)](Modelagem-CT-PE-12) | Exportação de documento corrompido | R19, F8 | Membro 6 | P |
| [[CT-PE-13](https://claude.ai/chat/Modelagem-CT-PE-13)](Modelagem-CT-PE-13) | Criação de família com estrutura válida | R8 | Membro 7 | P |
| [[CT-PE-14](https://claude.ai/chat/Modelagem-CT-PE-14)](Modelagem-CT-PE-14) | Criação de família sem idoso cadastrado | R8 | Membro 7 | P |

---

## Análise de Valor de Borda

| ID | Título | Referência | Membro | Status |
|---|---|---|---|---|
| [[CT-AVB-01](https://claude.ai/chat/Modelagem-CT-AVB-01)](Modelagem-CT-AVB-01) | Limite de tamanho de arquivo no upload | R18, F10 | Membro 1 | P |
| [[CT-AVB-02](https://claude.ai/chat/Modelagem-CT-AVB-02)](Modelagem-CT-AVB-02) | Margem de tolerância de atraso de tarefa | R14, F5 | Membro 1 | P |
| [[CT-AVB-03](https://claude.ai/chat/Modelagem-CT-AVB-03)](Modelagem-CT-AVB-03) | Disparo de notificação no limite do horário agendado | R15, F2 | Membro 2 | P |
| [[CT-AVB-04](https://claude.ai/chat/Modelagem-CT-AVB-04)](Modelagem-CT-AVB-04) | Limite mínimo de caracteres na senha do usuário | R1 | Membro 2 | P |
| [[CT-AVB-05](https://claude.ai/chat/Modelagem-CT-AVB-05)](Modelagem-CT-AVB-05) | Limite de responsáveis por tarefa | R9, F6 | Membro 3 | P |
| [[CT-AVB-06](https://claude.ai/chat/Modelagem-CT-AVB-06)](Modelagem-CT-AVB-06) | Limite de membros por família | R8 | Membro 3 | P |
| [[CT-AVB-07](https://claude.ai/chat/Modelagem-CT-AVB-07)](Modelagem-CT-AVB-07) | Limite de antecedência configurável para notificação | R16, F2 | Membro 4 | P |
| [[CT-AVB-08](https://claude.ai/chat/Modelagem-CT-AVB-08)](Modelagem-CT-AVB-08) | Limite de frequência de recorrência de tarefa | R9, F4 | Membro 4 | P |
| [[CT-AVB-09](https://claude.ai/chat/Modelagem-CT-AVB-09)](Modelagem-CT-AVB-09) | Limite de caracteres no nome da tarefa | R9 | Membro 5 | P |
| [[CT-AVB-10](https://claude.ai/chat/Modelagem-CT-AVB-10)](Modelagem-CT-AVB-10) | Limite de documentos armazenados por família | R18 | Membro 5 | P |
| [[CT-AVB-11](https://claude.ai/chat/Modelagem-CT-AVB-11)](Modelagem-CT-AVB-11) | Limite de histórico de tarefas exibido | R14, F9 | Membro 6 | P |
| [[CT-AVB-12](https://claude.ai/chat/Modelagem-CT-AVB-12)](Modelagem-CT-AVB-12) | Limite de tentativas de login antes do bloqueio | R2, F3 | Membro 6 | P |
| [[CT-AVB-13](https://claude.ai/chat/Modelagem-CT-AVB-13)](Modelagem-CT-AVB-13) | Limite de dose no cadastro de medicamento | R9, F1 | Membro 7 | P |
| [[CT-AVB-14](https://claude.ai/chat/Modelagem-CT-AVB-14)](Modelagem-CT-AVB-14) | Limite de quantidade de doses diárias | R9, F1 | Membro 7 | P |

---

## Tabela de Decisão

| ID | Título | Referência | Membro | Status |
|---|---|---|---|---|
| [[CT-TD-01](https://claude.ai/chat/Modelagem-CT-TD-01)](Modelagem-CT-TD-01) | Permissões de exclusão de tarefa por perfil | R17, F7 | Membro 1 | P |
| [[CT-TD-02](https://claude.ai/chat/Modelagem-CT-TD-02)](Modelagem-CT-TD-02) | Transição automática de status da tarefa | R14, F5 | Membro 1 | P |
| [[CT-TD-03](https://claude.ai/chat/Modelagem-CT-TD-03)](Modelagem-CT-TD-03) | Acesso a rotas protegidas conforme autenticação | R2, F3 | Membro 2 | P |
| [[CT-TD-04](https://claude.ai/chat/Modelagem-CT-TD-04)](Modelagem-CT-TD-04) | Permissões de edição de tarefa por perfil | R17, F7 | Membro 2 | P |
| [[CT-TD-05](https://claude.ai/chat/Modelagem-CT-TD-05)](Modelagem-CT-TD-05) | Geração de recorrência conforme tipo de frequência | R9, F4 | Membro 3 | P |
| [[CT-TD-06](https://claude.ai/chat/Modelagem-CT-TD-06)](Modelagem-CT-TD-06) | Notificação conforme status da tarefa | R15, F2 | Membro 3 | P |
| [[CT-TD-07](https://claude.ai/chat/Modelagem-CT-TD-07)](Modelagem-CT-TD-07) | Controle de acesso à edição de dados do idoso | R6 | Membro 4 | P |
| [[CT-TD-08](https://claude.ai/chat/Modelagem-CT-TD-08)](Modelagem-CT-TD-08) | Exportação de documento conforme permissão do usuário | R19, F8 | Membro 4 | P |
| [[CT-TD-09](https://claude.ai/chat/Modelagem-CT-TD-09)](Modelagem-CT-TD-09) | Imutabilidade do histórico por perfil e operação | R14, F9 | Membro 5 | P |
| [[CT-TD-10](https://claude.ai/chat/Modelagem-CT-TD-10)](Modelagem-CT-TD-10) | Criação de tipo de tarefa conforme perfil | R10 | Membro 5 | P |
| [[CT-TD-11](https://claude.ai/chat/Modelagem-CT-TD-11)](Modelagem-CT-TD-11) | Atribuição de responsável conforme perfil | R13, F6 | Membro 6 | P |
| [[CT-TD-12](https://claude.ai/chat/Modelagem-CT-TD-12)](Modelagem-CT-TD-12) | Remoção de responsável conforme perfil | R13, F6 | Membro 6 | P |
| [[CT-TD-13](https://claude.ai/chat/Modelagem-CT-TD-13)](Modelagem-CT-TD-13) | Exclusão de conta conforme autenticação | R3 | Membro 7 | P |
| [[CT-TD-14](https://claude.ai/chat/Modelagem-CT-TD-14)](Modelagem-CT-TD-14) | Validação de campos obrigatórios no cadastro de idoso | R5 | Membro 7 | P |