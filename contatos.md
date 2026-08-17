# 👤 Contatos

## BlockContact

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/blockContact`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo     | Tipo    | Obrigatório |
| --------- | ------- | ----------- |
| contactId | number  | Não         |
| blocked   | boolean | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/blockContact HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 30 

{ 
  "contactId": 1, 
  "blocked": true 
}
```

## CreateContact

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/createContact`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------- |
| name           | string  | Não         |
| number         | string  | Não         |
| email          | string  | Não         |
| cpf            | string  | Não         |
| firstName      | string  | Não         |
| lastName       | string  | Não         |
| businessName   | string  | Não         |
| birthdayDate   | string  | Não         |
| externalKey    | string  | Não         |
| validateNumber | boolean | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/createContact HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 297 

{ 
  "name": "Nome", 
  "number": "5515998566622", 
  "email": "contato@email.com", 
  "cpf": "012.345.678.91", 
  "firstName": "Nome Principal", 
  "lastName": "Sobrenome", 
  "businessName": "Empresa", 
  "birthdayDate": "01/01/1990", 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK", 
  "validateNumber": true 
}
```

## GetContactExtraInfo

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/getContactExtraInfo`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Parâmetros de consulta

| Parâmetro | Tipo    | Obrigatório | Descrição     | Exemplo |
| --------- | ------- | ----------- | ------------- | ------- |
| contactId | integer | Não         | ID do contato | `1`     |

### Respostas

**200** — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/getContactExtraInfo HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## SearchContacts

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/contacts/search`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo       | Tipo   | Obrigatório |
| ----------- | ------ | ----------- |
| searchParam | string | Não         |
| page        | number | Não         |
| limit       | number | Não         |
| tagId       | number | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/contacts/search HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 48 

{ 
  "searchParam": "", 
  "page": 1, 
  "limit": 40, 
  "tagId": 1 
}
```

## ShowContact

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/showcontact`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------- |
| number         | string  | Não         |
| validateNumber | boolean | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/showcontact HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 48 

{ 
  "number": "5515998566622", 
  "validateNumber": true 
}
```

## UpdateContact

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateContact`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------- |
| name           | string  | Não         |
| number         | string  | Não         |
| email          | string  | Não         |
| cpf            | string  | Não         |
| firstName      | string  | Não         |
| lastName       | string  | Não         |
| businessName   | string  | Não         |
| birthdayDate   | string  | Não         |
| kanban         | number  | Não         |
| externalKey    | string  | Não         |
| validateNumber | boolean | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateContact HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 308 

{ 
  "name": "Nome", 
  "number": "5515998566622", 
  "email": "contato@email.com", 
  "cpf": "012.345.678.91", 
  "firstName": "Nome Principal", 
  "lastName": "Sobrenome", 
  "businessName": "Empresa", 
  "birthdayDate": "01/01/1990", 
  "kanban": 2, 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK", 
  "validateNumber": true 
}
```

## UpdateContactExtraInfo

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateContactExtraInfo`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo     | Tipo      | Obrigatório |
| --------- | --------- | ----------- |
| contactId | number    | Não         |
| extraInfo | object\[] | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateContactExtraInfo HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 149 

{ 
  "contactId": 1, 
  "extraInfo": [
    { 
      "name": "Campo Personalizado 1", 
      "value": "Valor do campo 1" 
    }, 
    { 
      "name": "Campo Personalizado 2", 
      "value": "Valor do campo 2" 
    } 
  ] 
}
```

## UpdateContactKanban

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateContactKanban`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo     | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| contactId | number | Não         |
| kanban    | number | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateContactKanban HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 26 

{ 
  "contactId": 1, 
  "kanban": 2 
}
```

## UpdateContactWallet

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/updateContactWallet`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo     | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| contactId | number | Não         |
| walletId  | number | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/updateContactWallet HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 28 

{ 
  "contactId": 1, 
  "walletId": 2 
}
```

## MergeContacts

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/mergecontacts`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo | Tipo      | Obrigatório |
| ----- | --------- | ----------- |
| pairs | object\[] | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/mergecontacts HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 114 

{ 
  "pairs": [
    { 
      "primaryId": 123, 
      "duplicateId": 456 
    }, 
    { 
      "primaryNumber": "5511999999999", 
      "duplicateNumber": "551199999999" 
    } 
  ] 
}
```

## FindDuplicateContacts

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/findduplicatecontacts`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo      | Tipo      | Obrigatório |
| ---------- | --------- | ----------- |
| limit      | number    | Não         |
| matchKinds | string\[] | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/findduplicatecontacts HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 67 

{ 
  "limit": 500, 
  "matchKinds": [
    "nine_digit_variant", 
    "cross_collision" 
  ] 
}
```

## UnmergeContacts

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/unmergecontacts`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------- |
| duplicateIds | number\[] | Não         |
| mergeLogIds  | string\[] | Não         |

### Respostas

**200** — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/unmergecontacts HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 39 

{ 
  "duplicateIds": [
    456 
  ], 
  "mergeLogIds": [] 
}
```
