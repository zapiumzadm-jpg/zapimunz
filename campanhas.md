# 📣 Campanhas

### CampaignCancel

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/cancel/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/cancel/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignContactsAdd

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/contacts/add/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object\[]

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| name   | string | Não         |
| number | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/contacts/add/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 93 

[
  { 
    "name": "Contato 1", 
    "number": "5511999990001" 
  }, 
  { 
    "name": "Contato 2", 
    "number": "5511999990002" 
  } 
]
```

### CampaignContactsList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/contacts/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/campaign/contacts/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### CampaignContactsRemove

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/contacts/remove/{campaignId}/{contactId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |
| contactId  | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/contacts/remove/{campaignId}/{contactId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignContactsRemoveAll

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/contacts/removeAll/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/contacts/removeAll/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignCreate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/create`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo     | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| name      | string | Não         |
| start     | string | Não         |
| message1  | string | Não         |
| message2  | string | Não         |
| message3  | string | Não         |
| sessionId | string | Não         |
| delay     | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/create HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 173 

{ 
  "name": "Campanha Teste", 
  "start": "2026-04-10T10:00:00.000Z", 
  "message1": "Olá {nome}!", 
  "message2": "Como vai?", 
  "message3": "Até logo!", 
  "sessionId": "{{sessionId}}", 
  "delay": "5" 
}
```

### CampaignDelete

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/delete/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/delete/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignDuplicate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/duplicate/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/duplicate/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/list`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo    | Obrigatório | Exemplo |
| --------- | ------- | ----------- | ------- |
| page      | integer | Não         | `1`     |
| limit     | integer | Não         | `10`    |

#### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/campaign/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### CampaignPause

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/pause/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/pause/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignReport

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/report/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/campaign/report/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### CampaignResume

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/resume/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/resume/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignSkip

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/skip/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/skip/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignStart

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/start/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json` — object opcional

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/start/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### CampaignUpdate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/campaign/update/{campaignId}`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| campaignId | string | Sim         |

#### Corpo

`application/json`

| Campo     | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| name      | string | Não         |
| start     | string | Não         |
| message1  | string | Não         |
| message2  | string | Não         |
| message3  | string | Não         |
| sessionId | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/campaign/update/{campaignId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 159 

{ 
  "name": "Campanha Atualizada", 
  "start": "2026-04-15T10:00:00.000Z", 
  "message1": "Olá!", 
  "message2": "Tudo bem?", 
  "message3": "Até logo!", 
  "sessionId": "{{sessionId}}" 
}
```
