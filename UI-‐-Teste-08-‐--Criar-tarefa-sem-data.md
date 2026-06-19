# UI-08 — Criar Tarefa sem Data

## Tabela de Decisão

| Condição / Regra | UI-08 |
|------------------|:-----:|
| R1 — Título preenchido | S |
| R2 — Data preenchida | N |
| R3 — Horário preenchido | S |
| R4 — Frequência alterável | S |
| Resultado esperado | Data obrigatória |

---

## Resultado Esperado

Mensagem:

text
Preencha todos os campos obrigatórios


---

## Resultados da Execução

### Ambiente de Testes

| Item | Valor |
|--------|--------|
| Ferramenta | Swift |
| Biblioteca | XCUITest |
| Navegador | Simulador Xcode |
| Ambiente | Xcode |
| Data de execução | 15/06/2026 |

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|------------------|--------|
| UI-06 — Criar tarefa com dados válidos | Tarefa criada com sucesso | Tarefa criada com sucesso | Aprovado |
| UI-07 — Criar tarefa sem título | Título consta como obrigatório | Título consta como obrigatório | Aprovado |
| UI-08 — Criar tarefa sem data | Data da tarefa inválida | Data da tarefa inválida | Aprovado |
| UI-09 — Alternar frequência entre tarefas | A frequência selecionada deve ser alterada quando houver clique em outra frequência | A frequência selecionada deve ser alterada quando houver clique em outra frequência | Aprovado |
| UI-10 — Criar tarefa com data no passado | A data deve ser futura | A data deve ser futura | Aprovado |

<img width="510" height="640" alt="WhatsApp Image 2026-06-19 at 00 36 08" src="https://github.com/user-attachments/assets/8c4e7990-cc0b-4e62-a508-5914b60cd600" />

---

## Conclusão

O sistema validou corretamente a obrigatoriedade do campo de data. Ao tentar criar uma tarefa sem informar uma data válida, a operação foi bloqueada e a mensagem de validação foi exibida conforme esperado, garantindo a integridade dos dados cadastrados.