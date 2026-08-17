# 💬 Interativo Messenger

## Quick Reply

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/messenger/quickReply`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------- |
| ticketId     | number    | Opcional    |
| message      | string    | Opcional    |
| quickReplies | object\[] | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/messenger/quickReply HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 162 

{ 
  "ticketId": 123, 
  "message": "Escolha:", 
  "quickReplies": [
    { 
      "content_type": "text", 
      "title": "Sim", 
      "payload": "YES" 
    }, 
    { 
      "content_type": "text", 
      "title": "Não", 
      "payload": "NO" 
    } 
  ] 
}
```

## Button Template

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/messenger/buttonTemplate`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo    | Tipo      | Obrigatório |
| -------- | --------- | ----------- |
| ticketId | number    | Opcional    |
| message  | string    | Opcional    |
| buttons  | object\[] | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/messenger/buttonTemplate HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 165 

{ 
  "ticketId": 123, 
  "message": "Opções:", 
  "buttons": [
    { 
      "type": "postback", 
      "title": "Opção 1", 
      "payload": "OPT_1" 
    }, 
    { 
      "type": "web_url", 
      "title": "Visitar", 
      "url": "https://..." 
    } 
  ] 
}
```

## Generic Template (cards)

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/messenger/genericTemplate`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo    | Tipo      | Obrigatório |
| -------- | --------- | ----------- |
| ticketId | number    | Opcional    |
| elements | object\[] | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/messenger/genericTemplate HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 163 

{ 
  "ticketId": 123, 
  "elements": [
    { 
      "title": "Card 1", 
      "subtitle": "Subtítulo", 
      "image_url": "https://...", 
      "buttons": [
        { 
          "type": "postback", 
          "title": "Ação", 
          "payload": "ACT" 
        } 
      ] 
    } 
  ] 
}
```

## Media Template (image/video + botões)

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/messenger/mediaTemplate`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo     | Tipo      | Obrigatório |
| --------- | --------- | ----------- |
| ticketId  | number    | Opcional    |
| mediaType | string    | Opcional    |
| mediaUrl  | string    | Opcional    |
| buttons   | object\[] | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/messenger/mediaTemplate HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 146 

{ 
  "ticketId": 123, 
  "mediaType": "image", 
  "mediaUrl": "https://exemplo.com/imagem.jpg", 
  "buttons": [
    { 
      "type": "postback", 
      "title": "Comprar", 
      "payload": "BUY" 
    } 
  ] 
}
```

## Receipt Template (recibo)

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/messenger/receiptTemplate`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| ticketId | number | Opcional    |
| receipt  | object | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/messenger/receiptTemplate HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 259 

{ 
  "ticketId": 123, 
  "receipt": { 
    "recipient_name": "João Silva", 
    "order_number": "ORD-001", 
    "currency": "BRL", 
    "payment_method": "PIX", 
    "summary": { 
      "total_cost": 150 
    }, 
    "elements": [
      { 
        "title": "Produto A", 
        "price": 100, 
        "quantity": 1 
      }, 
      { 
        "title": "Produto B", 
        "price": 50, 
        "quantity": 1 
      } 
    ] 
  } 
}
```

## Message Tag (Marketing/Utility)

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/messenger/messageTag`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| ticketId | number | Opcional    |
| message  | string | Opcional    |
| tag      | string | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/messenger/messageTag HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 82 

{ 
  "ticketId": 123, 
  "message": "Seu pedido foi aprovado.", 
  "tag": "POST_PURCHASE_UPDATE" 
}
```

## Customer Feedback Template (NPS/CSAT)

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/messenger/customerFeedback`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo                  | Tipo      | Obrigatório |
| ---------------------- | --------- | ----------- |
| ticketId               | number    | Opcional    |
| title                  | string    | Opcional    |
| subtitle               | string    | Opcional    |
| business\_privacy\_url | string    | Opcional    |
| expires\_in\_days      | number    | Opcional    |
| feedback\_screens      | object\[] | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/messenger/customerFeedback HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 252 

{ 
  "ticketId": 123, 
  "title": "Avalie sua experiência", 
  "subtitle": "Opcional", 
  "business_privacy_url": "https://exemplo.com/privacidade", 
  "expires_in_days": 7, 
  "feedback_screens": [
    { 
      "questions": [
        { 
          "id": "CSAT", 
          "type": "csat", 
          "title": "Como foi nosso atendimento?" 
        } 
      ] 
    } 
  ] 
}
```

## Greeting Text (get/set/delete)

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/messenger/greeting`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo     | Tipo      | Obrigatório |
| --------- | --------- | ----------- |
| action    | string    | Opcional    |
| greetings | object\[] | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/messenger/greeting HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 87 

{ 
  "action": "set", 
  "greetings": [
    { 
      "locale": "default", 
      "text": "Olá! Como podemos ajudar?" 
    } 
  ] 
}
```

## Personas (list/create/delete)

`POST https://{{BaseUrl}}/v2/api/external/{apiId}/messenger/personas`

### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| apiId     | string | Sim         |

### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------- | ---------------------- |
| Content-Type  | string | Opcional    | `application/json`     |
| Authorization | string | Opcional    | `Bearer {{API_TOKEN}}` |

### Corpo

`application/json`

| Campo             | Tipo   | Obrigatório |
| ----------------- | ------ | ----------- |
| action            | string | Opcional    |
| name              | string | Opcional    |
| profilePictureUrl | string | Opcional    |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/messenger/personas HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 92 

{ 
  "action": "create", 
  "name": "Atendente Ana", 
  "profilePictureUrl": "https://exemplo.com/ana.jpg" 
}
```
