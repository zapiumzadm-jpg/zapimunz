# 📷 Interativo Instagram

### Quick Reply

**POST** `https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/instagram/quickReply`

#### Autorizações

`bearerAuth`

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| apiId     | string |         Sim |

#### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------: | ---------------------- |
| Content-Type  | string |         Não | `application/json`     |
| Authorization | string |         Não | `Bearer {{API_TOKEN}}` |

#### Corpo

`application/json`

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------: |
| ticketId     | number    |         Não |
| message      | string    |         Não |
| quickReplies | object\[] |         Não |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/instagram/quickReply HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 211 

{ 
  "ticketId": 123, 
  "message": "Escolha uma opção:", 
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
    }, 
    { 
      "content_type": "user_phone_number" 
    } 
  ] 
}
```

### Button Template

**POST** `https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/instagram/buttonTemplate`

#### Autorizações

`bearerAuth`

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| apiId     | string |         Sim |

#### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------: | ---------------------- |
| Content-Type  | string |         Não | `application/json`     |
| Authorization | string |         Não | `Bearer {{API_TOKEN}}` |

#### Corpo

`application/json`

| Campo    | Tipo      | Obrigatório |
| -------- | --------- | ----------: |
| ticketId | number    |         Não |
| message  | string    |         Não |
| buttons  | object\[] |         Não |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/instagram/buttonTemplate HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 185 

{ 
  "ticketId": 123, 
  "message": "Clique em uma opção:", 
  "buttons": [
    { 
      "type": "postback", 
      "title": "Comprar", 
      "payload": "BUY" 
    }, 
    { 
      "type": "postback", 
      "title": "Falar com atendente", 
      "payload": "HUMAN" 
    } 
  ] 
}
```

### Generic Template (cards)

**POST** `https://{{BaseUrl}}/v2/api/external/{apiId}/sendInteractive/instagram/genericTemplate`

#### Autorizações

`bearerAuth`

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| apiId     | string |         Sim |

#### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------: | ---------------------- |
| Content-Type  | string |         Não | `application/json`     |
| Authorization | string |         Não | `Bearer {{API_TOKEN}}` |

#### Corpo

`application/json`

| Campo    | Tipo      | Obrigatório |
| -------- | --------- | ----------: |
| ticketId | number    |         Não |
| elements | object\[] |         Não |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/sendInteractive/instagram/genericTemplate HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 167 

{ 
  "ticketId": 123, 
  "elements": [
    { 
      "title": "Produto 1", 
      "subtitle": "Descrição", 
      "image_url": "https://...", 
      "buttons": [
        { 
          "type": "postback", 
          "title": "Ver", 
          "payload": "PROD_1" 
        } 
      ] 
    } 
  ] 
}
```

### Ice Breakers (get/set/delete)

**POST** `https://{{BaseUrl}}/v2/api/external/{apiId}/instagram/iceBreakers`

#### Autorizações

`bearerAuth`

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| apiId     | string |         Sim |

#### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------: | ---------------------- |
| Content-Type  | string |         Não | `application/json`     |
| Authorization | string |         Não | `Bearer {{API_TOKEN}}` |

#### Corpo

`application/json`

| Campo       | Tipo      | Obrigatório |
| ----------- | --------- | ----------: |
| action      | string    |         Não |
| iceBreakers | object\[] |         Não |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/instagram/iceBreakers HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 140 

{ 
  "action": "set", 
  "iceBreakers": [
    { 
      "question": "Qual o horário?", 
      "payload": "HOURS" 
    }, 
    { 
      "question": "Vocês fazem entrega?", 
      "payload": "DELIVERY" 
    } 
  ] 
}
```

### Persistent Menu (get/set/delete)

**POST** `https://{{BaseUrl}}/v2/api/external/{apiId}/instagram/persistentMenu`

#### Autorizações

`bearerAuth`

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| apiId     | string |         Sim |

#### Parâmetros de cabeçalho

| Parâmetro     | Tipo   | Obrigatório | Exemplo                |
| ------------- | ------ | ----------: | ---------------------- |
| Content-Type  | string |         Não | `application/json`     |
| Authorization | string |         Não | `Bearer {{API_TOKEN}}` |

#### Corpo

`application/json`

| Campo                 | Tipo      | Obrigatório |
| --------------------- | --------- | ----------: |
| action                | string    |         Não |
| composerInputDisabled | boolean   |         Não |
| menuItems             | object\[] |         Não |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{apiId}/instagram/persistentMenu HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 171 

{ 
  "action": "set", 
  "composerInputDisabled": false, 
  "menuItems": [
    { 
      "type": "postback", 
      "title": "Menu", 
      "payload": "MAIN_MENU" 
    }, 
    { 
      "type": "web_url", 
      "title": "Site", 
      "url": "https://..." 
    } 
  ] 
}
```
