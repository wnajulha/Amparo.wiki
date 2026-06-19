# Modelagem

## Tabela de Partição

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
|---------|-----------|-------------|---------------------|-------------|
| P2 | Email inválido | Email em formato incorreto | Email inválido | 400 |

## Caso de Teste

### CT02 — Partição P2: Email inválido

**Requisição:**

```json
{
  "email": "usuarioemail.com",
  "senha": "12345678"
}
```

**Resultado esperado:**

- Mensagem informando que o e-mail é inválido.
- Login não realizado.
- **Status HTTP:** 400 Bad Request

---

# Documentação

## API 02 - Login com e-mail inválido

- **Endpoint:** `http://localhost:3000/api/auth/login`
- **Descrição:** Responsável por validar o formato do e-mail informado durante o processo de autenticação.

### Requisição

#### Headers

| Key | Value |
|------|--------|
| Content-Type | application/json |

#### Body

```json
{
  "email": "usuarioemail.com",
  "senha": "12345678"
}
```

### Respostas

#### 400 Bad Request — Email inválido

```json
{
  "detail": "Email inválido."
}
```

#### 401 Unauthorized — Credenciais inválidas

```json
{
  "detail": "Email ou senha incorretos."
}
```

#### 500 Internal Server Error — Erro interno

```json
{
  "detail": "Erro interno do servidor."
}
```

---

# Implementação dos Testes no Postman — API 02 (Login)

## Ambiente de Teste

- **Ferramenta:** Postman
- **Base URL:** `http://localhost:3000/api`
- **Endpoint:** `/auth/login`

## 1. Configuração Inicial no Postman

Criar uma **Collection** chamada:

```text
Amparo - Auth API
```

### Headers

| Key | Value |
|------|--------|
| Content-Type | application/json |

## 2. Caso de teste 02 — Login com e-mail inválido

- **Método:** `POST`
- **URL:** `http://localhost:3000/api/auth/login`

### Body

```json
{
  "email": "usuarioemail.com",
  "senha": "12345678"
}
```

### Tests (Scripts)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de email inválido retornada", function () {
    let json = pm.response.json();
    pm.expect(json.detail).to.eql("Email inválido.");
});
```

### Resultado esperado

- Status `400`
- Mensagem informando que o e-mail é inválido

---

# Relatório

## Ambiente de Testes

- **Endpoint testado:** `POST /auth/login`
- **Ferramenta:** Postman
- **Ambiente:** Local (localhost)
- **Base URL:** `http://localhost:3000`
- **Data de execução:** 19/06/2026

## Casos de Teste e Evidências

### CT02 — Login com e-mail inválido

- **Resultado esperado:** 400 — Email inválido
- **Resultado obtido:** 400 — Email inválido
- **Status:** Aprovado

### Evidência

```json
{
  "detail": "Email inválido."
}
```

---

## Conclusão

O sistema validou corretamente o formato do e-mail informado, impedindo a autenticação quando o endereço não continha um formato válido.

**Status final:** ✅ Aprovado