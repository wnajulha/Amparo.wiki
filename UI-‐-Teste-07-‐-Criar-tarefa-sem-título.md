# UI-07 — Criar Tarefa sem Título

## Tabela de Decisão

| Condição / Regra | UI-07 |
|------------------|:-----:|
| R1 — Título preenchido | N |
| R2 — Data preenchida | S |
| R3 — Horário preenchido | S |
| R4 — Frequência alterável | S |
| Resultado esperado | Título obrigatório |

---

## Resultado Esperado

Mensagem:

text
Preencha todos os campos obrigatórios


---

## Ambiente de Testes

| Item | Valor |
|--------|--------|
| Ferramenta | Swift |
| Biblioteca | XCUITest |
| Navegador | Simulador Xcode |
| Ambiente | Xcode |
| Data de execução | 15/06/2026 |

---

## Evidência do Caso de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|------------------|--------|
| UI-07 — Criar tarefa sem título | Título consta como obrigatório | Título consta como obrigatório | ✅ Aprovado |

---

## Conclusão

O sistema validou corretamente o preenchimento do campo título. Ao tentar criar uma tarefa sem informar um título, a operação foi bloqueada e a mensagem de validação foi exibida ao usuário, garantindo a obrigatoriedade do campo.

---

## Resumo da Execução

| Item | Resultado |
|--------|--------|
| Caso de Teste | UI-07 |
| Objetivo | Validar criação de tarefa sem título |
| Resultado Esperado | Exibir mensagem de campo obrigatório |
| Resultado Obtido | Título consta como obrigatório |
| Status Final | ✅ Aprovado |