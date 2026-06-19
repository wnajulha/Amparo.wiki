
## Tabela de Partição
| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
|---------|-----------|-------------|---------------------|-------------|
| P5 | Data inválida | Data anterior à data atual | Data inválida | 400 |

<h2>2. Caso de Teste 12 — Criar tarefa com data passada</h2><ul><li><p><strong>Método:</strong> <code inline="">POST</code></p></li><li><p><strong>URL:</strong> <code inline="">http://localhost:3000/api/elderly/{elderlyId}/tasks</code></p></li></ul><h3>Body</h3><pre><code class="language-json">{
  "name": "Consulta médica",
  "taskTypeId": "cuidabc",
  "frequency": "DAILY",
  "startDate": "2024-01-01T14:00:00.000Z",
  "endDate": "2024-01-01T15:00:00.000Z",
  "assigneeIds": [
    "member-cuid-1"
  ],
  "familyId": "cuid123"
}
</code></pre><h3>Tests (Scripts)</h3><pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
</code></pre><h3>Resultado esperado</h3><ul><li><p>Status <code inline="">400</code></p></li><li><p>Mensagem: "Data inválida."</p></li><li><p>Tarefa não registrada.</p></li></ul><hr><h1>Relatório</h1><h2>Ambiente de Testes</h2><ul><li><p><strong>Endpoint testado:</strong> <code inline="">POST /elderly/{elderlyId}/tasks</code></p></li><li><p><strong>Ferramenta:</strong> Postman</p></li><li><p><strong>Ambiente:</strong> Local (localhost)</p></li><li><p><strong>Base URL:</strong> <code inline="">http://localhost:3000</code></p></li><li><p><strong>Data de execução:</strong> 19/06/2026</p></li></ul><h2>Casos de Teste e Evidências</h2><h3>CT12 — Criar tarefa com data passada</h3><ul><li><p><strong>Resultado esperado:</strong> 400 — Data inválida</p></li><li><p><strong>Resultado obtido:</strong> 400 — Data inválida</p></li><li><p><strong>Status:</strong> Aprovado</p></li></ul><h3>Evidência</h3><pre><code class="language-json">{
  "error": "Data inválida."
}
</code></pre><hr><h2>Conclusão</h2><p>O sistema validou corretamente a data informada para a criação da tarefa, impedindo o cadastro de tarefas com datas anteriores à data atual.</p><p><strong>Status final:</strong> ✅ Aprovado</p></body></html><!--EndFragment-->
</body>
</html>