# CT05 — Login com Senha Incorreta

## Modelagem

### Partições de Equivalência

| Partição | Nome | Condição | Mensagem Esperada | Status HTTP |
|----------|------|----------|-------------------|-------------|
| P5 | Senha vazia | Campo senha não informado ou vazio | Senha obrigatória | 400 |
| P6 | Senha incorreta | Senha diferente da cadastrada | Credenciais inválidas | 401 |

### CT05 — Partição P6: Senha incorreta

**Requisição**

```json
{
  "email": "usuario@email.com",
  "senha": "senhaErrada"
}
```

**Resultado esperado**

- Mensagem: `"Credenciais inválidas."`
- Status HTTP: `401 Unauthorized`

---

## Documentação da API

**Endpoint:** `POST http://localhost:3000/api/auth/login`

**Descrição:** Verifica o comportamento do sistema ao realizar login com senha incorreta.

### Headers

Content-Type: application/json

### Body

```json
{
  "email": "usuario@email.com",
  "senha": "senhaErrada"
}
```

### Resposta Esperada

```json
{
  "error": "Credenciais inválidas"
}
```

---

## Implementação no Postman

- **Método:** `POST`
- **URL:** `http://localhost:3000/api/auth/login`

**Body:**

```json
{
  "email": "usuario@email.com",
  "senha": "senhaErrada"
}
```

**Script de teste:**

```javascript
pm.test("Status code deve ser 401", function () {
  pm.response.to.have.status(401);
});
```

---

## Relatório de Execução

| Campo | Detalhe |
|-------|---------|
| **Resultado esperado** | `401 — Credenciais inválidas` |
| **Resultado obtido** | `401 — Credenciais inválidas` |
| **Status** | ✅ Aprovado |

**Evidência:**

```json
{
  "error": "Credenciais inválidas"
}
```