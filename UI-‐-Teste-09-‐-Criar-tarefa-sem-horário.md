# Testes de Interface (UI)

## Tabela de Decisão

| Condição / Regra | UI-06 | UI-07 | UI-08 | UI-09 | UI-10 |
|------------------|:-----:|:-----:|:-----:|:-----:|:-----:|
| R1 — Título preenchido | S | N | S | S | S |
| R2 — Data preenchida | S | S | N | S | S |
| R3 — Horário preenchido | S | S | S | N | S |
| R4 — Frequência alterável | S | S | S | S | N |
| **Resultado esperado** | **Tarefa criada** | **Título obrigatório** | **Data obrigatória** | **Todas as frequências clicáveis** | **Data inválida** |

---

## UI-09 — Alterar entre a frequência da tarefa

### Resultado Esperado

Todas as opções de frequência devem ser clicáveis, permitindo alternar a seleção entre elas.

---

# Resultados da Execução

## Ambiente de Testes

| Item | Valor |
|--------|--------|
| Ferramenta | Swift |
| Biblioteca | XCUITest |
| Navegador | Simulador Xcode |
| Ambiente | Xcode |
| Data de execução | 15/06/2026 |

---

# Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|------------------|--------|
| **UI-06 — Criar tarefa com dados válidos** | Tarefa criada com sucesso | Tarefa criada com sucesso | ✅ Aprovado |
| **UI-07 — Criar tarefa sem título** | Título consta como obrigatório | Título consta como obrigatório | ✅ Aprovado |
| **UI-08 — Criar tarefa sem data** | Data da tarefa inválida | Data da tarefa inválida | ✅ Aprovado |
| **UI-09 — Alternar frequência entre tarefas** | A frequência selecionada deve ser alterada quando houver clique em outra frequência | A frequência selecionada deve ser alterada quando houver clique em outra frequência | ✅ Aprovado |
| **UI-10 — Criar tarefa com data no passado** | A data deve ser futura | A data deve ser futura | ✅ Aprovado |

---

## Resumo dos Resultados

- Total de casos executados: **5**
- Casos aprovados: **5**
- Casos reprovados: **0**
- Taxa de sucesso: **100%**
<img width="507" height="739" alt="{AC870D6E-EF42-41E9-9D06-BEA64FDF6725}" src="https://github.com/user-attachments/assets/698da6f5-9dc8-4487-9177-731c91d79c7d" />




