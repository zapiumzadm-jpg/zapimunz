# 👥 Usuários

## CreateUser

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createUser`

### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |

### Corpo

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `email`    | string | Não         |
| `password` | string | Não         |
| `name`     | string | Não         |
| `profile`  | string | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/createUser HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 96 

{ 
  "email": "usuario@example.com", 
  "password": "senha123", 
  "name": "Nome do Usuário", 
  "profile": "user" 
}
```

## GetUserStatus

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/getUserStatus`

### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |

### Parâmetros de consulta

| Parâmetro | Tipo    | Obrigatório | Descrição                   |
| --------- | ------- | ----------- | --------------------------- |
| `userId`  | integer | Não         | ID do usuário. Example: `1` |

### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/getUserStatus HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## ListUsers

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/listUsers`

### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |

### Parâmetros de consulta

| Parâmetro     | Tipo    | Obrigatório | Descrição                      |
| ------------- | ------- | ----------- | ------------------------------ |
| `pageNumber`  | integer | Não         | Número da página. Example: `1` |
| `searchParam` | string  | Não         | Parâmetro de busca (opcional)  |

### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/listUsers HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## UpdateUser

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateUser`

### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |

### Corpo

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| `userId` | number | Não         |
| `name`   | string | Não         |
| `email`  | string | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateUser HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 69 

{ 
  "userId": 1, 
  "name": "Nome Atualizado", 
  "email": "novoemail@example.com" 
}
```
