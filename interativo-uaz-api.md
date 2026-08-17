# 🟩 Interativo Uaz API

## UazapiButton

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/uazapi/button`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo       | Tipo      | Obrigatório |
| ----------- | --------- | ----------- |
| ticketId    | number    | Não         |
| text        | string    | Não         |
| choices     | string\[] | Não         |
| footerText  | string    | Não         |
| imageButton | string    | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/sendInteractive/uazapi/button HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 162 

{ 
  "ticketId": 1262, 
  "text": "Escolha uma opcao:", 
  "choices": [
    "Opcao 1", 
    "Opcao 2", 
    "Opcao 3" 
  ], 
  "footerText": "Rodape opcional", 
  "imageButton": "https://exemplo.com/img.png" 
}
```

## UazapiList

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/uazapi/list`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo      | Tipo      | Obrigatório |
| ---------- | --------- | ----------- |
| ticketId   | number    | Não         |
| text       | string    | Não         |
| choices    | string\[] | Não         |
| listButton | string    | Não         |
| footerText | string    | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/sendInteractive/uazapi/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 154 

{ 
  "ticketId": 1262, 
  "text": "Escolha uma opcao:", 
  "choices": [
    "Item 1", 
    "Item 2", 
    "Item 3", 
    "Item 4" 
  ], 
  "listButton": "Ver opcoes", 
  "footerText": "Selecione uma opcao" 
}
```

## UazapiPoll

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/uazapi/poll`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo           | Tipo      | Obrigatório |
| --------------- | --------- | ----------- |
| ticketId        | number    | Não         |
| text            | string    | Não         |
| choices         | string\[] | Não         |
| selectableCount | number    | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/sendInteractive/uazapi/poll HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 110 

{ 
  "ticketId": 1262, 
  "text": "Qual sua preferencia?", 
  "choices": [
    "Opcao A", 
    "Opcao B", 
    "Opcao C" 
  ], 
  "selectableCount": 1 
}
```

## UazapiCarousel

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/uazapi/carousel`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo    | Tipo      | Obrigatório |
| -------- | --------- | ----------- |
| ticketId | number    | Não         |
| text     | string    | Não         |
| carousel | object\[] | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/sendInteractive/uazapi/carousel HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 271 

{ 
  "ticketId": 1262, 
  "text": "Confira nossas opcoes:", 
  "carousel": [
    { 
      "text": "Produto A", 
      "image": "https://exemplo.com/a.png", 
      "buttons": [
        { 
          "text": "Ver detalhes", 
          "type": "REPLY" 
        } 
      ] 
    }, 
    { 
      "text": "Produto B", 
      "image": "https://exemplo.com/b.png", 
      "buttons": [
        { 
          "text": "Comprar", 
          "type": "URL" 
        } 
      ] 
    } 
  ] 
}
```

## UazapiPixButton

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/uazapi/pixButton`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| ticketId | number | Não         |
| pixType  | string | Não         |
| pixKey   | string | Não         |
| pixName  | string | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/sendInteractive/uazapi/pixButton HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 95 

{ 
  "ticketId": 1262, 
  "pixType": "EVP", 
  "pixKey": "chave-aleatoria-uuid", 
  "pixName": "Nome Beneficiario" 
}
```

## UazapiLocationButton

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/uazapi/locationButton`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo    | Tipo   | Obrigatório |
| -------- | ------ | ----------- |
| ticketId | number | Não         |
| text     | string | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/sendInteractive/uazapi/locationButton HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 66 

{ 
  "ticketId": 1262, 
  "text": "Por favor, compartilhe sua localizacao:" 
}
```

## UazapiRequestPayment

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/uazapi/requestPayment`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo         | Tipo   | Obrigatório |
| ------------- | ------ | ----------- |
| ticketId      | number | Não         |
| amount        | number | Não         |
| title         | string | Não         |
| text          | string | Não         |
| footer        | string | Não         |
| itemName      | string | Não         |
| invoiceNumber | string | Não         |
| pixType       | string | Não         |
| pixKey        | string | Não         |
| pixName       | string | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/sendInteractive/uazapi/requestPayment HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 245 

{ 
  "ticketId": 1262, 
  "amount": 150, 
  "title": "Pedido #001", 
  "text": "Sua cobranca esta pronta:", 
  "footer": "Vencimento em 3 dias", 
  "itemName": "Produto X", 
  "invoiceNumber": "NF-001", 
  "pixType": "EVP", 
  "pixKey": "chave-aleatoria-uuid", 
  "pixName": "Nome Beneficiario" 
}
```
