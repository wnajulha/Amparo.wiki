# Modelagem
## Testes de API

Dois endpoints escolhidos: login e tarefas

- **7** – Login sem body na requisição

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
|--------|----------|-----------|-------------------|-------------|
| P7 | Body ausente | Requisição enviada sem body | Requisição inválida | 400 |

---

## CT07 — Partição P7: Body ausente

### Requisição

```http
POST /auth/login
Content-Type: application/json
```

**Body**

```json
{}
```

### Resultado esperado

- Mensagem: "Requisição inválida."
- Status HTTP: **400 Bad Request**

---

# Documentação

## API 07 – Login sem body na requisição

**Endpoint:** `http://localhost:3000/api/auth/login`

**Descrição:** Responsável por verificar se o login está sendo enviado sem body no sistema.

### Requisição

**Headers**

Content-Type: application/json

**Body**

```json
{}
```

---

# Implementação Postman

## Implementação dos Testes no Postman — API 07 (Login)

### Ambiente de Teste

- **Ferramenta:** Postman
- **Base URL:** `http://localhost:3000/api`
- **Endpoint:** `/auth/login`

### Caso de Teste 07 — Login sem body na requisição

- **Método:** POST
- **URL:** `http://localhost:3000/api/auth/login`

**Body**

```json
{}
```

**Tests (Scripts)**

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

**Resultado esperado**

- Status: `400`
- Mensagem: `Requisição inválida`

---

# Relatório

## Endpoint testado

`POST /auth/login`

## Ambiente de testes

- **Ferramenta:** Insomnia
- **Ambiente:** Local (localhost)
- **Base URL:** `http://localhost:3000/`
- **Data de execução:** 19/06/2026

## Casos de Teste e Evidências

### CT07 — Login sem body na requisição

- **Resultado esperado:** 400 — Requisição inválida
- **Resultado obtido:** 400 — Requisição inválida
- **Status:** ✅ Aprovado

**Evidência**

```json
{
  "message": "Requisição inválida."
}
```