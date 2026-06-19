# CT06 — Login com Email Vazio

## Modelagem

### Partições de Equivalência

| Partição | Nome | Condição | Mensagem Esperada | Status HTTP |
|----------|------|----------|-------------------|-------------|
| P5 | Senha vazia | Campo senha não informado ou vazio | Senha obrigatória | 400 |
| P6 | Senha incorreta | Senha diferente da cadastrada | Credenciais inválidas | 401 |

### CT06 — Partição P4: Email vazio

**Requisição**

```json
{
  "email": "",
  "senha": "12345678"
}
```

**Resultado esperado**

- Mensagem: `"Email obrigatório."`
- Status HTTP: `400 Bad Request`

---

## Documentação da API

**Endpoint:** `POST http://localhost:3000/api/auth/login`

**Descrição:** Verifica o comportamento do sistema ao realizar login sem e-mail informado.

### Headers

Content-Type: application/json

### Body

```json
{
  "email": "",
  "senha": "12345678"
}
```

### Resposta Esperada

```json
{
  "error": "Email obrigatório"
}
```

---

## Implementação no Postman

- **Método:** `POST`
- **URL:** `http://localhost:3000/api/auth/login`

**Body:**

```json
{
  "email": "",
  "senha": "12345678"
}
```

**Script de teste:**

```javascript
pm.test("Status code deve ser 400", function () {
  pm.response.to.have.status(400);
});
```

---

## Relatório de Execução

| Campo | Detalhe |
|-------|---------|
| **Resultado esperado** | `400 — Email obrigatório` |
| **Resultado obtido** | `400 — Email obrigatório` |
| **Status** | ✅ Aprovado |

**Evidência:**

```json
{
  "error": "Email obrigatório"
}
```