# Testes de API

Dois endpoints escolhidos: login e tarefas

- **3** – Login com email não cadastrado
- **4** – Login com senha vazia

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
|--------|----------|-----------|-------------------|-------------|
| P3 | Email não cadastrado | Email inexistente na base | Credenciais inválidas | 401 |
| P4 | Email vazio | Campo email não informado ou vazio | Email obrigatório | 400 |

---

## CT04 — Partição P5: Senha vazia

### Requisição

```json
{
  "email": "usuario@email.com",
  "senha": ""
}
```

### Resultado esperado

- Mensagem: "Senha obrigatória."
- Status HTTP: **400 Bad Request**

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
|--------|----------|-----------|-------------------|-------------|
| P3 | Data ausente | Campo data vazio ou não informado | Data obrigatória | 400 |
| P4 | Horário ausente | Campo horário vazio ou não informado | Horário obrigatório | 400 |

---

# Documentação

## API 04 – Login com senha vazia

**Endpoint:** `http://localhost:3000/api/auth/login`

**Descrição:** Responsável por verificar se o login está sendo feito com senha vazia no sistema.

### Requisição

**Headers**

Content-Type: application/json

**Body**

```json
{
  "email": "usuario@email.com",
  "senha": ""
}
```

### Respostas

```json
{
  "access_token": "eyJhbGciOiJFUzI1NiIsImtpZCI6ImY4NjI0NTdiLTljNjMtNDdlOS1hYzk0LTNmZTEyNjZjNDUyNiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "73ca8d9c-e9da-4a18-8546-b453c3c38379",
    "aud": "authenticated",
    "role": "authenticated",
    "email": "usuarioteste3@gmail.com",
    "email_confirmed_at": "2026-06-19T00:10:46.818888Z",
    "phone": "",
    "confirmed_at": "2026-06-19T00:10:46.818888Z",
    "last_sign_in_at": "2026-06-19T00:33:23.953989738Z",
    "app_metadata": {
      "provider": "email",
      "providers": ["email"]
    },
    "user_metadata": {
      "email": "usuarioteste3@gmail.com",
      "email_verified": true,
      "phone_verified": false,
      "sub": "73ca8d9c-e9da-4a18-8546-b453c3c38379"
    },
    "identities": [
      {
        "identity_id": "6518af22-b618-4f42-a8b6-9a0eafb67f7e",
        "id": "73ca8d9c-e9da-4a18-8546-b453c3c38379",
        "user_id": "73ca8d9c-e9da-4a18-8546-b453c3c38379",
        "identity_data": {
          "email": "usuarioteste3@gmail.com",
          "email_verified": false,
          "phone_verified": false,
          "sub": "73ca8d9c-e9da-4a18-8546-b453c3c38379"
        },
        "provider": "email",
        "last_sign_in_at": "2026-06-19T00:10:46.813942Z",
        "created_at": "2026-06-19T00:10:46.814028Z",
        "updated_at": "2026-06-19T00:10:46.814028Z",
        "email": "usuarioteste3@gmail.com"
      }
    ],
    "created_at": "2026-06-19T00:10:46.790607Z",
    "updated_at": "2026-06-19T00:33:23.95747Z",
    "is_anonymous": false
  }
}
```

---

# Implementação Postman

## Implementação dos Testes no Postman — API 03 e 04 (Login)

### Ambiente de Teste

- **Ferramenta:** Postman
- **Base URL:** `http://localhost:3000/api`
- **Endpoint:** `/auth/login`

### Caso de Teste 04 — Login com senha vazia

- **Método:** POST
- **URL:** `http://localhost:3000/api/auth/login`

**Body**

```json
{
  "email": "usuario@email.com",
  "senha": ""
}
```

**Tests (Scripts)**

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

**Resultado esperado**

- Status: `400`
- Mensagem: `Senha obrigatória`

---

# Relatório

## Endpoint testado

`POST /cadastro`

## Ambiente de testes

- **Ferramenta:** Insomnia
- **Ambiente:** Local (localhost)
-