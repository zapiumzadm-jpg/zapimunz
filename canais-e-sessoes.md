# 🔌 Canais E Sessões

### CreateSession

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createtSession`

**Autorizações**

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

**Corpo**

`application/json`

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| name   | string | Não         |
| status | string | Não         |
| type   | string | Não         |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/createtSession HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 72 

{ 
  "name": "My WhatsApp Instance", 
  "status": "DISCONNECTED", 
  "type": "baileys" 
}
```

### DeleteSession

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/deleteSession`

**Autorizações**

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| whatsappId | number | Não         |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/deleteSession HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 16 

{ 
  "whatsappId": 1 
}
```

### RequestNewQrCode

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/requestNewQrCodeSession`

**Autorizações**

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| whatsappId | number | Não         |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/requestNewQrCodeSession HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 16 

{ 
  "whatsappId": 1 
}
```

### ShowChannelInformation

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/showChannel`

**Autorizações**

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

**Corpo**

`application/json`

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| number | string | Não         |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/showChannel HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 26 

{ 
  "number": "5515998566622" 
}
```

### ShowChannelInformationById

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/showChannelById`

**Autorizações**

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

**Corpo**

`application/json`

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| id    | number | Não         |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/showChannelById HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 9 

{ 
  "id": 43 
}
```

### ShowQrCode

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/qrCodeSession`

**Autorizações**

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| whatsappId | number | Não         |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/qrCodeSession HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 16 

{ 
  "whatsappId": 1 
}
```

### StartSession

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/startSession`

**Autorizações**

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| whatsappId | number | Não         |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/startSession HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 16 

{ 
  "whatsappId": 1 
}
```
