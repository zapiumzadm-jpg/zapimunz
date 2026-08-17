# 🔘 Interativo Waba

## SendButtonWABA

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/sendButtonWABA`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

### Corpo

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------: |
| number   | string |         Não |
| message  | string |         Não |
| button1  | string |         Não |
| button2  | string |         Não |
| button3  | string |         Não |
| ticketId | number |         Não |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendButtonWABA HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 141 

{ 
  "number": "5515998566622", 
  "message": "Escolha uma opção:", 
  "button1": "Opção 1", 
  "button2": "Opção 2", 
  "button3": "Opção 3", 
  "ticketId": 1262 
}
```

## SendListWABA

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/sendListWABA`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

### Corpo

`application/json`

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------: |
| number       | string    |         Não |
| header       | string    |         Não |
| body         | string    |         Não |
| footer       | string    |         Não |
| button\_text | string    |         Não |
| sections     | object\[] |         Não |
| ticketId     | number    |         Não |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendListWABA HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 357 

{ 
  "number": "5515998566622", 
  "header": "Menu Principal", 
  "body": "Escolha uma opção da lista:", 
  "footer": "Selecione uma opção", 
  "button_text": "Ver opções", 
  "sections": [
    { 
      "title": "Seção 1", 
      "rows": [
        { 
          "id": "1", 
          "title": "Opção 1", 
          "description": "Descrição da opção 1" 
        }, 
        { 
          "id": "2", 
          "title": "Opção 2", 
          "description": "Descrição da opção 2" 
        } 
      ] 
    } 
  ], 
  "ticketId": 1262 
}
```
