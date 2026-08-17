# 🎫 Tickets Extras

### EndTicketPause

`POST`

`https://{{BaseUrl}}/v2/api/external/{ApiID}/ticket/pause/end/{ticketId}`

#### Autorizações

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| ticketId  | string | Sim         |

#### Corpo

`application/json`

object **Opcional**

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/ticket/pause/end/{ticketId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### ListTicketEvaluations

`GET`

`https://{{BaseUrl}}/v2/api/external/{ApiID}/listTicketEvaluations`

#### Autorizações

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo    | Obrigatório | Exemplo |
| --------- | ------- | ----------- | ------- |
| page      | integer | Não         | `1`     |
| limit     | integer | Não         | `20`    |

#### Respostas

`200` Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/listTicketEvaluations HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### SendEvaluation

`POST`

`https://{{BaseUrl}}/v2/api/external/{ApiID}/sendEvaluation`

#### Autorizações

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Parâmetro   | Tipo    | Obrigatório |
| ----------- | ------- | ----------- |
| ticketId    | number  | Não         |
| body        | string  | Não         |
| externalKey | string  | Não         |
| force       | boolean | Não         |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendEvaluation HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 58 

{ 
  "ticketId": 1262, 
  "body": "", 
  "externalKey": "", 
  "force": false 
}
```

### ListTicketPauseLogs

`GET`

`https://{{BaseUrl}}/v2/api/external/{ApiID}/ticket/pause/logs/{ticketId}`

#### Autorizações

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| ticketId  | string | Sim         |

#### Respostas

`200` Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/ticket/pause/logs/{ticketId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### ShowTicketById

`POST`

`https://{{BaseUrl}}/v2/api/external/{ApiID}/showTicketById`

#### Autorizações

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ticketId  | string | Não         |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/showTicketById HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 27 

{ 
  "ticketId": "{{ticketId}}" 
}
```

### StartTicketPause

`POST`

`https://{{BaseUrl}}/v2/api/external/{ApiID}/ticket/pause/start/{ticketId}`

#### Autorizações

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| ticketId  | string | Sim         |

#### Corpo

`application/json`

| Parâmetro   | Tipo   | Obrigatório |
| ----------- | ------ | ----------- |
| pauseReason | string | Não         |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/ticket/pause/start/{ticketId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 36 

{ 
  "pauseReason": "Aguardando cliente" 
}
```

### TicketShareCreate

`POST`

`https://{{BaseUrl}}/v2/api/external/{ApiID}/ticket/share`

#### Autorizações

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ticketId  | string | Não         |
| inviteUrl | string | Não         |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/ticket/share HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 72 

{ 
  "ticketId": "{{ticketId}}", 
  "inviteUrl": "https://app.example.com/shared" 
}
```

### TicketShareShow

`GET`

`https://{{BaseUrl}}/v2/api/external/{ApiID}/ticket/share/{ticketId}`

#### Autorizações

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| ticketId  | string | Sim         |

#### Respostas

`200` Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/ticket/share/{ticketId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```
