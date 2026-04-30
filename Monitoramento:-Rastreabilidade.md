# Monitoramento: Rastreabilidade

Esta página documenta a Matriz de Rastreabilidade do projeto Amparo, correlacionando os requisitos de negócio e os modos de falha aos seus respectivos testes de aceite e de controle.

---

## 1. Legenda de Estados

- **P**: Pendente  
- **C**: Em construção  
- **I**: Implementado  
- **A**: Aprovado  
- **R**: Reprovado  
- **-**: Não se aplica  

---

## 2. Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | R11 | R12 | R13 | R14 | R15 | R16 | R17 | R18 | R19 | R20 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 |
|------|----|----|----|----|----|----|----|----|----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|----|----|----|----|----|----|----|----|----|-----|
| T1   | P  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T2   | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T3   | -  | -  | P  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T4   | -  | -  | -  | P  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T5   | -  | -  | -  | -  | P  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF1  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | P  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF2  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF3  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | P  | -  | -  | -  | -  | -  | -  | -   |
| TF4  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | P  | -  | -  | -  | -  | -  | -   |
| TF5  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | P  | -  | -  | -  | -  | -   |
---

## 3. Definição dos Índices

### Requisitos (R#)

- R1: Cadastrar Usuário  
- R2: Realizar Login  
- R3: Excluir Conta  
- R4: Atualizar Dados do Perfil  
- R5: Cadastrar idoso  
- R6: Editar os dados do idoso  
- R7: Visualizar dados do idoso  
- R8: Criar uma Família  
- R9: Criar Tarefas  
- R10: Definir Tipos de Tarefas  
- R11: Visualizar Tarefas  
- R12: Filtrar Visualização por Tarefa  
- R13: Definir Responsável pela Tarefa  
- R14: Alterar Status de uma Tarefa  
- R15: Notificar Tarefa  
- R16: Configurar Notificações  
- R17: Excluir Tarefa  
- R18: Importar documentos  
- R19: Exportar documentos  
- R20: Visualizar documentos  

---

### Modos de Falha (F#)

**🔴 Alto risco:**
- F1: Medicamento sem campos obrigatórios (RPN = 216)  
- F2: Notificação não disparada (RPN = 192)  
- F3: Acesso sem autenticação (RPN = 180)  
- F4: Recorrência não gerada (RPN = 135)  
- F5: Status não atualizado automaticamente (RPN = 128)  
- F6: Tarefa salva sem responsável (RPN = 112)  
- F7: Exclusão indevida por membro comum (RPN = 105)  
- F8: Exportação com dados corrompidos (RPN = 105)  

**🟡 Médio risco:**
- F9: Histórico mutável (RPN = 96)  
- F10: Upload de formato inválido aceito (RPN = 80)  


---

## 4. Detalhamento dos Testes

### Testes de Aceite (T1 - T35)

. Usuário / Autenticação

- **T1:** Cadastrar usuário com nome, email válido e senha ≥ 8 caracteres  
- **T2:** Impedir cadastro com email já existente 
- **T3:** Realizar login com email e senha corretos
- **T4:** Bloquear login com senha incorreta após 3 tentativas 
- **T5:** Excluir conta autenticada com confirmação por senha  

. Perfil

- **T6:** Atualizar nome do usuário e persistir alteração
- **T7:** Atualizar email com formato válido
- **T8:** Impedir atualização com email inválido
- **T9:** Alterar senha informando senha atual correta
- **T10:** Impedir alteração de senha com senha atual incorreta

. Idoso

- **T11:** Cadastrar idoso com nome, data de nascimento e contato
- **T12:** Impedir cadastro de idoso com campos obrigatórios vazios
- **T13:** Editar dados do idoso (nome e telefone)
- **T14:** Visualizar lista de idosos cadastrados
- **T15:** Visualizar detalhes completos de um idoso

---

### Testes de Controle de Falha (TF1 - TF35)

. Alto risco

- **TF1:** Tentar salvar medicamento sem nome → sistema deve bloquear  
- **TF2:** Tentar salvar medicamento sem horário → erro exibido
- **TF3:** Criar tarefa com notificação ativa e verificar se não dispara  
- **TF4:** Simular falha no serviço de notificação 
- **TF5:** Acessar sistema sem login → redirecionamento obrigatório
- **TF6:** Acessar endpoint protegido sem token
- **TF7:** Criar tarefa recorrente e verificar ausência de repetições
- **TF8:** Validar geração automática de recorrência diária
- **TF9:** Concluir tarefa e verificar se status não atualiza
- **TF10:** Atualizar status sem persistência no banco
- **TF11:** Criar tarefa sem responsável → deve falhar
- **TF12:** Remover responsável e salvar tarefa
- **TF13:** Usuário comum tentar excluir tarefa de outro
- **TF14:** Usuário sem permissão tentar excluir conta alheia
- **TF15:** Exportar documento e verificar corrupção do arquivo

---