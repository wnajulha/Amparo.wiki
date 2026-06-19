# UI-10 — Criar Tarefa com Data no Passado

## Tabela de Decisão

| Condição / Regra | UI-10 |
|------------------|:-----:|
| R1 — Título preenchido | S |
| R2 — Data preenchida | S |
| R3 — Horário preenchido | S |
| R4 — Frequência alterável | N |
| Resultado esperado | Data inválida |

---

## Resultado Esperado

Mensagem:

```text
Preencha todos os campos obrigatórios
```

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
| UI-10 — Criar tarefa com data no passado | A data deve ser futura | A data deve ser futura | ✅ Aprovado |

---

## Conclusão

O sistema validou corretamente a data informada e impediu a criação da tarefa quando a data selecionada estava no passado, apresentando a mensagem de validação esperada.

<img width="559" height="690" alt="image" src="https://github.com/user-attachments/assets/7117f04a-8d55-41ea-9cf8-dff817e50efc" />
