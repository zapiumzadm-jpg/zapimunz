# 🏷️ Kanban / Tags / Motivos / Filas

## CreateKanban

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createKanban`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Nome | Tipo   | Obrigatório |
| ---- | ------ | ----------- |
| name | string | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/createKanban HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 19 

{ 
  "name": "Coluna 1" 
}
```

## CreateQueueData

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createQueueData`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Nome     | Tipo    | Obrigatório |
| -------- | ------- | ----------- |
| queue    | string  | Não         |
| isActive | boolean | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/createQueueData HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 35 

{ 
  "queue": "Suporte", 
  "isActive": true 
}
```

## CreateReason

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createReason`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Nome | Tipo   | Obrigatório |
| ---- | ------ | ----------- |
| name | string | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/createReason HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 20 

{ 
  "name": "Resolvido" 
}
```

## CreateTag

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createTag`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Nome     | Tipo    | Obrigatório |
| -------- | ------- | ----------- |
| tag      | string  | Não         |
| color    | string  | Não         |
| isActive | boolean | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/createTag HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 51 

{ 
  "tag": "Urgente", 
  "color": "#FF0000", 
  "isActive": true 
}
```

## DeleteKanban

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/deleteKanban/{id}`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Nome   | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/deleteKanban/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

## DeleteQueueData

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/deleteQueueData/{id}`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Nome   | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/deleteQueueData/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

## DeleteReason

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/deleteReason/{id}`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Nome   | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/deleteReason/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

## DeleteTag

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/deleteTag/{id}`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Nome   | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/deleteTag/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

## ListKanban

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/listKanban`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/listKanban HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## ListReasons

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/listReasons`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/listReasons HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## UpdateKanban

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateKanban/{id}`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Nome | Tipo   | Obrigatório |
| ---- | ------ | ----------- |
| name | string | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateKanban/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 28 

{ 
  "name": "Coluna Atualizada" 
}
```

## UpdateQueueData

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateQueueData/{id}`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Nome     | Tipo    | Obrigatório |
| -------- | ------- | ----------- |
| queue    | string  | Não         |
| isActive | boolean | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateQueueData/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 38 

{ 
  "queue": "Suporte v2", 
  "isActive": true 
}
```

## UpdateReason

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateReason/{id}`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Nome | Tipo   | Obrigatório |
| ---- | ------ | ----------- |
| name | string | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateReason/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 32 

{ 
  "name": "Resolvido com sucesso" 
}
```

## UpdateTagData

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateTagData/{id}`

### Autorizações

`bearerAuth`

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| tag   | string | Não         |
| color | string | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateTagData/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 38 

{ 
  "tag": "Urgente v2", 
  "color": "#CC0000" 
}
```
