# ✅ To Do List

### TodoCreate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/todo/create`

#### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |

#### Corpo

`application/json`

| Campo         | Tipo   | Obrigatório |
| ------------- | ------ | ----------- |
| `name`        | string | Não         |
| `description` | string | Não         |
| `owner`       | string | Não         |
| `ownerId`     | string | Não         |
| `status`      | string | Não         |
| `priority`    | string | Não         |

#### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/todo/create HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 140 

{ 
  "name": "Ligar para cliente", 
  "description": "Confirmar proposta", 
  "owner": "João", 
  "ownerId": "{{userId}}", 
  "status": "pending", 
  "priority": "high" 
}
```

### TodoDelete

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/todo/delete/{id}`

#### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |
| `id`      | string | Sim         |

#### Corpo

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| `object` | object | Não         |

#### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/todo/delete/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### TodoList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/todo/list`

#### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/todo/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### TodoLogs

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/todo/logs/{userId}`

#### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |
| `userId`  | string | Sim         |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/todo/logs/{userId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### TodoUpdate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/todo/update/{id}`

#### Autorizações

**bearerAuth**

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| `ApiID`   | string | Sim         |
| `id`      | string | Sim         |

#### Corpo

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| `status` | string | Não         |

#### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/todo/update/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 21 

{ 
  "status": "finished" 
}
```
