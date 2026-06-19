---

# Modelagem

## Tabela de Partição

| Índice | Partição | Descrição | Resultado Esperado | Status HTTP |
| --- | --- | --- | --- | --- |
| **P1** | Credenciais válidas | Email cadastrado e senha correta | Login realizado com sucesso | 200 |

## Caso de Teste

### CT01 — Partição P1: Credenciais válidas

**Requisição:**

```json
{ 
  "email": "usuario@email.com", 
  "senha": "12345678" 
}

```

**Resultado esperado:**

* Login realizado com sucesso.
* Token JWT retornado na resposta.
* **Status HTTP:** 200 OK

---

# Documentação

## API 01 - Login com e-mail e senha válidos

* **Endpoint:** `http://localhost:3000/api/auth/login`
* **Descrição:** Responsável pelo cadastro e login de usuários no sistema.

### Requisição

* **Headers:** * `Content-Type: application/json`
* **Body:**

```json
{
  "email": "usuarioteste3@gmail.com",
  "senha": "123456"
}

```

### Respostas

**200 OK — Login realizado com sucesso**

```json
{
    "access_token": "eyJhbGciOiJFUzI1NiIsImtpZCI6ImY4NjI0NTdiLTljNjMtNDdlOS1hYzk0LTNmZTEyNjZjNDUyNiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwczovL3p0ZXNva21tdHl2enZ2Z3dwbnRqLnN1cGFiYXNlLmNvL2F1dGgvdjEiLCJzdWIiOiI3M2NhOGQ5Yy1lOWRhLTRhMTgtODU0Ni1iNDUzYzNjMzgzNzkiLCJhdWQiOiJhdXRoZW50aWNhdGVkIiwiZXhwIjoxNzgxODMyNTk3LCJpYXQiOjE3ODE4Mjg5OTcsImVtYWlsIjoidXN1YXJpb3Rlc3RlM0BnbWFpbC5jb20iLCJwaG9uZSI6IiIsImFwcF9tZXRhZGF0YSI6eyJwcm92aWRlciI6ImVtYWlsIiwicHJvdmlkZXJzIjpbImVtYWlsIl19LCJ1c2VyX21ldGFkYXRhIjp7ImVtYWlsIjoidXN1YXJpb3Rlc3RlM0BnbWFpbC5jb20iLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwicGhvbmVfdmVyaWZpZWQiOmZhbHNlLCJzdWIiOiI3M2NhOGQ5Yy1lOWRhLTRhMTgtODU0Ni1iNDUzYzNjMzgzNzkifSwicm9sZSI6ImF1dGhlbnRpY2F0ZWQiLCJhYWwiOiJhYWwxIiwiYW1yIjpbeyJtZXRob2QiOiJwYXNzd29yZCIsInRpbWVzdGFtcCI6MTc4MTgyODk5N31dLCJzZXNzaW9uX2lkIjoiNmVmNjcyN2ItYzc4NS00Njc4LTg1NmEtOWQ5NWQzN2RjMjI1IiwiaXNfYW5vbnltb3VzIjpmYWxzZX0.HWvuHvjNxl-C5EkK16Fz0pJz2zPfOmwQ8hHcSv6XqF2OMTxC_LhX9CjboswROzu4VrsVlwfz7ny648SNw-iAEA",
    "user": {
        "id": "73ca8d9c-e9da-4a18-8546-b453c3c38379",
        "aud": "authenticated",
        "role": "authenticated",
        "email": "usuarioteste3@gmail.com",
        "email_confirmed_at": "2026-06-19T00:10:46.818888Z",
        "phone": "",
        "confirmed_at": "2026-06-19T00:10:46.818888Z",
        "last_sign_in_at": "2026-06-19T00:29:57.601567499Z",
        "app_metadata": {
            "provider": "email",
            "providers": [
                "email"
            ]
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
        "updated_at": "2026-06-19T00:29:57.606414Z",
        "is_anonymous": false
    }
}

```

**201 Created — Usuário criado com sucesso**

```json
{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso",
  "dados": {
    "idUsuario": "a1b2c3d4",
    "email": "usuario@email.com",
    "dataCriacao": "2026-05-23T10:15:30Z"
  }
}

```

**400 Bad Request — Dados inválidos**

```json
{
  "error": "Mensagem de erro"
}

```

**401 Unauthorized — Token ausente ou inválido**

```json
{
  "error": "Mensagem de erro"
}

```

**409 Conflict — Usuário já registrado**

```json
{
  "error": "Mensagem de erro"
}

```

---

# Implementação dos Testes no Postman — API 01 a 07 (Login)

## Ambiente de Teste

* **Ferramenta:** Postman
* **Base URL:** `http://localhost:3000/api`
* **Endpoint:** `/auth/login`

## 1. Configuração Inicial no Postman

Criar uma **Collection** chamada: `Amparo - Auth API`

### Headers

| Key | Value |
| --- | --- |
| Content-Type | application/json |

## 2. Caso de teste 01 — Login com email e senha válidos

* **Método:** `POST`
* **URL:** `http://localhost:3000/api/auth/login`

**Body:**

```json
{
  "email": "usuario@email.com",
  "senha": "12345678"
}

```

**Tests (Scripts):**

```javascript
pm.test("Status code deve ser 200", function () { 
    pm.response.to.have.status(200); 
});

pm.test("Token JWT retornado", function () { 
    let json = pm.response.json(); 
    pm.expect(json.token).to.not.be.null; 
});

```

**Resultado esperado:**

* Status `200`
* Token JWT retornado

---

# Relatório

## Ambiente de Testes

* **Endpoint testado:** `POST /cadastro`
* **Ferramenta:** Insomnia
* **Ambiente:** Local (localhost)
* **Base URL:** `http://localhost:3000`
* **Data de execução:** 15/06/2026

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos

* **Resultado esperado:** 200 — Registrado com sucesso
* **Resultado obtido:** 200 — Registrado com sucesso
* **Status:** Aprovado

**Evidência:**

```json
{
    "token": "eyJhbGciOiJFUzI1NiIsImtpZCI6ImY4NjI0NTdiLTljNjMtNDdlOS1hYzk0LTNmZTEyNjZjNDUyNiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwczovL3p0ZXNva21tdHl2enZ2Z3dwbnRqLnN1cGFiYXNlLmNvL2F1dGgvdjEiLCJzdWIiOiI3M2NhOGQ5Yy1lOWRhLTRhMTgtODU0Ni1iNDUzYzNjMzgzNzkiLCJhdWQiOiJhdXRoZW50aWNhdGVkIiwiZXhwIjoxNzgxODM2NDQ1LCJpYXQiOjE3ODE4MzI4NDUsImVtYWlsIjoidXN1YXJpb3Rlc3RlM0BnbWFpbC5jb20iLCJwaG9uZSI6IiIsImFwcF9tZXRhZGF0YSI6eyJwcm92aWRlciI6ImVtYWlsIiwicHJvdmlkZXJzIjpbImVtYWlsIl19LCJ1c2VyX21ldGFkYXRhIjp7ImVtYWlsIjoidXN1YXJpb3Rlc3RlM0BnbWFpbC5jb20iLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwicGhvbmVfdmVyaWZpZWQiOmZhbHNlLCJzdWIiOiI3M2NhOGQ5Yy1lOWRhLTRhMTgtODU0Ni1iNDUzYzNjMzgzNzkifSwicm9sZSI6ImF1dGhlbnRpY2F0ZWQiLCJhYWwiOiJhYWwxIiwiYW1yIjpbeyJtZXRob2QiOiJwYXNzd29yZCIsInRpbWVzdGFtcCI6MTc4MTgzMjg0NX1dLCJzZXNzaW9uX2lkIjoiYWQxNDZlNjAtZDEyZC00ZmJhLTlmMmUtYTU5YTAyOWNmZDE5IiwiaXNfYW5vbnltb3VzIjpmYWxzZX0.j-KGUI5ZgNtOH74GnjfafZKAcmi_42zdRnYF5YAaC_edKpDIytxjICLDNkPazTXQyjiMhJ3nf-I5vByV_Iiw_g",
    "user": {
        "id": "73ca8d9c-e9da-4a18-8546-b453c3c38379",
        "aud": "authenticated",
        "role": "authenticated",
        "email": "usuarioteste3@gmail.com",
        "email_confirmed_at": "2026-06-19T00:10:46.818888Z",
        "phone": "",
        "confirmed_at": "2026-06-19T00:10:46.818888Z",
        "last_sign_in_at": "2026-06-19T01:34:05.595027103Z",
        "app_metadata": {
            "provider": "email",
            "providers": [
                "email"
            ]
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
        "updated_at": "2026-06-19T01:34:05.60126Z",
        "is_anonymous": false
    }
}

```