# Testes de API

Dois endpoints escolhidos: login e tarefas

- **3** – Login com email não cadastrado
- **4** – Login com senha vazia

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
|--------|----------|-----------|-------------------|-------------|
| P3 | Email não cadastrado | Email inexistente na base | Credenciais inválidas | 401 |
| P4 | Email vazio | Campo email não informado ou vazio | Email obrigatório | 400 |

---

## CT03 — Partição P3: Email não cadastrado

### Requisição

```json
{
  "email": "naocadastrado@email.com",
  "senha": "12345678"
}
```

### Resultado esperado

- Mensagem: "Credenciais inválidas."
- Status HTTP: **401 Unauthorized**

---

# Documentação

## API 03 – Login com email não cadastrado

**Endpoint:** `http://localhost:3000/api/auth/login`

**Descrição:** Responsável por verificar se o login está sendo feito com um email que não foi cadastrado no sistema.

### Requisição

**Headers**

Content-Type: application/json

**Body**

```json
{
  "email": "naocadastrado@email.com",
  "senha": "12345678"
}
```

---

# Implementação Postman

## Implementação dos Testes no Postman — API 03 e 04 (Login)

### Ambiente de Teste

- **Ferramenta:** Postman
- **Base URL:** `http://localhost:3000/api`
- **Endpoint:** `/auth/login`

### Caso de Teste 03 — Login com email não cadastrado

- **Método:** POST
- **URL:** `http://localhost:3000/api/auth/login`

**Body**

```json
{
  "email": "naocadastrado@email.com",
  "senha": "12345678"
}
```

**Tests (Scripts)**

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
```

**Resultado esperado**

- Status: `401`
- Mensagem: `Credenciais inválidas`

---

# Relatório

## Endpoint testado

`POST /cadastro`

## Ambiente de testes

- **Ferramenta:** Insomnia
- **Ambiente:** Local (localhost)
- **Base URL:** `http://localhost:3000/`
- **Data de execução:** 15/06/2026

## Casos de Teste e Evidências

### CT03 — Login com email não cadastrado

- **Resultado esperado:** 401 — Credenciais inválidas
- **Resultado obtido:** 401 — Credenciais inválidas
- **Status:** ✅ Aprovado

**Evidência**

```json
{
  "error": "Credenciais inválidas"
}
```
<img width="939" height="284" alt="WhatsApp Image 2026-06-19 at 00 49 23" src="https://github.com/user-attachments/assets/4d786346-c43d-4754-950e-d0083abb3a76" />

<img width="453" height="939" alt="WhatsApp Image 2026-06-19 at 00 49 28" src="https://github.com/user-attachments/assets/6830ea93-aab2-496c-a99b-eee9e80509ac" />
