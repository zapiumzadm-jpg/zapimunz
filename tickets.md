# 🎫 Tickets

### AddTag

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/addTag`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `ticketId` | number | Opcional    |
| `tagId`    | number | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/addTag HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 24 

{ 
  "ticketId": 4, 
  "tagId": 1 
}
```

### AddTagContact

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/addTagContact`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo            | Tipo    | Obrigatório |
| ---------------- | ------- | ----------- |
| `contactId`      | number  | Opcional    |
| `tagId`          | number  | Opcional    |
| `validateNumber` | boolean | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/addTagContact HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 49 

{ 
  "contactId": 123, 
  "tagId": 1, 
  "validateNumber": true 
}
```

### RemoveTagContact

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/removeTagContact`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo            | Tipo      | Obrigatório |
| ---------------- | --------- | ----------- |
| `number`         | string    | Opcional    |
| `tagIds`         | number\[] | Opcional    |
| `validateNumber` | boolean   | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/removeTagContact HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 63 

{ 
  "number": "5511999999999", 
  "tagIds": [
    1, 
    2 
  ], 
  "validateNumber": true 
}
```

### CreateNotes

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createNotes`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `notes`    | string | Opcional    |
| `ticketId` | number | Opcional    |
| `userId`   | number | Opcional    |
| `idFront`  | string | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/createNotes HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 130 

{ 
  "notes": "Mensagem da nota", 
  "ticketId": 1262, 
  "userId": 1, 
  "idFront": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK" 
}
```

### CreateTicketWebmail

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createTicket`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo            | Tipo    | Obrigatório |
| ---------------- | ------- | ----------- |
| `body`           | string  | Opcional    |
| `email`          | string  | Opcional    |
| `channelId`      | number  | Opcional    |
| `externalKey`    | string  | Opcional    |
| `userId`         | number  | Opcional    |
| `status`         | string  | Opcional    |
| `name`           | string  | Opcional    |
| `firstName`      | string  | Opcional    |
| `lastName`       | string  | Opcional    |
| `validateNumber` | boolean | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/createTicket HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 305 

{ 
  "body": "Mensagem inicial do ticket por email", 
  "email": "contato@exemplo.com", 
  "channelId": 17841443941506796, 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK", 
  "userId": 3, 
  "status": "pending", 
  "name": "Nome do Contato", 
  "firstName": "Nome", 
  "lastName": "Sobrenome", 
  "validateNumber": true 
}
```

### ListNotes

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/listNotes`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Parâmetros de consulta**

| Campo      | Tipo    | Obrigatório | Descrição    |
| ---------- | ------- | ----------- | ------------ |
| `ticketId` | integer | Opcional    | ID do ticket |

Exemplo: `1262`

**Respostas**

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/listNotes HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### RemoveTag

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/removeTag`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `ticketId` | number | Opcional    |
| `tagId`    | number | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/removeTag HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 24 

{ 
  "ticketId": 4, 
  "tagId": 1 
}
```

### SendPresence

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendPresence`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `ticketId` | number | Opcional    |
| `state`    | string | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/sendPresence HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 34 

{ 
  "ticketId": 1262, 
  "state": "typing" 
}
```

### SetQueue

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updatequeue`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `ticketId` | number | Opcional    |
| `queueId`  | number | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/updatequeue HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 26 

{ 
  "ticketId": 4, 
  "queueId": 1 
}
```

### SetTag

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updatetag`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `ticketId` | number | Opcional    |
| `tag`      | number | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/updatetag HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 22 

{ 
  "ticketId": 4, 
  "tag": 1 
}
```

### SetTicketInfo

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateticketinfo`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo              | Tipo              | Obrigatório |
| ------------------ | ----------------- | ----------- |
| `ticketId`         | number            | Opcional    |
| `userId`           | number            | Opcional    |
| `status`           | string            | Opcional    |
| `queueId`          | string · anulável | Opcional    |
| `typebotStatus`    | boolean           | Opcional    |
| `chatgptStatus`    | boolean           | Opcional    |
| `dialogflowStatus` | boolean           | Opcional    |
| `difyStatus`       | boolean           | Opcional    |
| `n8nStatus`        | boolean           | Opcional    |
| `chatFlowId`       | string · anulável | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/updateticketinfo HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 186 

{ 
  "ticketId": 1262, 
  "userId": 1, 
  "status": "pending", 
  "queueId": null, 
  "typebotStatus": false, 
  "chatgptStatus": false, 
  "dialogflowStatus": false, 
  "difyStatus": false, 
  "n8nStatus": false, 
  "chatFlowId": null 
}
```

### ShowAllMessages

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/showAllMessages`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| `ticket` | string | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/showAllMessages HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 16 

{ 
  "ticket": "123" 
}
```

### ShowAllTicketInformation

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/showallticket`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| `number` | string | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/showallticket HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 26 

{ 
  "number": "5515998566622" 
}
```

### ShowTicketInformation

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/showticket`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| `number` | string | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/showticket HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 26 

{ 
  "number": "5515998566622" 
}
```

### ShowTicketInformationChatBot

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/showticketchatbot`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| `number` | string | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/showticketchatbot HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 26 

{ 
  "number": "5515998566622" 
}
```

### UpdateNote

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateNote`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| `noteId` | number | Opcional    |
| `notes`  | string | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/updateNote HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 51 

{ 
  "noteId": 1, 
  "notes": "Conteúdo atualizado da nota" 
}
```

### UpdateTicketChannel

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateTicketChannel`

**Autorizações**

`bearerAuth`

`Authorization` string **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

**Parâmetros de rota**

`ApiID` string **Obrigatório**

**Corpo**

`application/json`

| Campo        | Tipo   | Obrigatório |
| ------------ | ------ | ----------- |
| `ticketId`   | number | Opcional    |
| `whatsappId` | number | Opcional    |
| `channel`    | string | Opcional    |

**Respostas**

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/updateTicketChannel HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 53 

{ 
  "ticketId": 1262, 
  "whatsappId": 1, 
  "channel": "whatsapp" 
}
```
