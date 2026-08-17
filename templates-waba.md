# 📋 Templates WABA

### SendTemplateWaba

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/template

A resposta retorna o ticketId do atendimento criado ou reutilizado. Exemplo: { "success": true, "data": { "message": "Message sent successfully", "ticketId": 123 } }

#### Autorizações

`bearerAuth`

**Authorization** `string` **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------- |
| number         | string  | Opcional    |
| isClosed       | boolean | Opcional    |
| templateData   | object  | Opcional    |
| validateNumber | boolean | Opcional    |

#### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/template HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 214 

{ 
  "number": "5515998566622", 
  "isClosed": false, 
  "templateData": { 
    "messaging_product": "whatsapp", 
    "to": "5515998566622", 
    "type": "template", 
    "template": { 
      "name": "hello_world", 
      "language": { 
        "code": "en_US" 
      } 
    } 
  }, 
  "validateNumber": true 
}
```

### SendTemplateWabaBody

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/templateBody

A resposta retorna o ticketId do atendimento criado ou reutilizado. Exemplo: { "success": true, "data": { "message": "Message sent successfully", "ticketId": 123 } }

#### Autorizações

`bearerAuth`

**Authorization** `string` **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------- |
| number         | string  | Opcional    |
| isClosed       | boolean | Opcional    |
| templateData   | object  | Opcional    |
| validateNumber | boolean | Opcional    |

#### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/templateBody HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 214 

{ 
  "number": "5515998566622", 
  "isClosed": false, 
  "templateData": { 
    "messaging_product": "whatsapp", 
    "to": "5515998566622", 
    "type": "template", 
    "template": { 
      "name": "hello_world", 
      "language": { 
        "code": "en_US" 
      } 
    } 
  }, 
  "validateNumber": true 
}
```

### SendTemplateWabaMarketing

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/templateMarketingBody

A resposta retorna o ticketId do atendimento criado ou reutilizado. Exemplo: { "success": true, "data": { "message": "Message sent successfully", "ticketId": 123 } }

#### Autorizações

`bearerAuth`

**Authorization** `string` **Obrigatório**

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------- |
| number         | string  | Opcional    |
| isClosed       | boolean | Opcional    |
| templateData   | object  | Opcional    |
| validateNumber | boolean | Opcional    |

#### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/templateMarketingBody HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 214 

{ 
  "number": "5515998566622", 
  "isClosed": false, 
  "templateData": { 
    "messaging_product": "whatsapp", 
    "to": "5515998566622", 
    "type": "template", 
    "template": { 
      "name": "hello_world", 
      "language": { 
        "code": "en_US" 
      } 
    } 
  }, 
  "validateNumber": true 
}
```
