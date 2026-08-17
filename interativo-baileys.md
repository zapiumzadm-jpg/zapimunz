# 🟢 Interativo Baileys

### BaileysQuickReply

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/baileys/quickReply`

#### Autorizações

**bearerAuth**

`Authorization` string obrigatório

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

`ApiID` string obrigatório

#### Corpo

`application/json`

| Campo      | Tipo      | Obrigatório |
| ---------- | --------- | ----------- |
| `ticketId` | number    | Opcional    |
| `body`     | object    | Opcional    |
| `footer`   | object    | Opcional    |
| `buttons`  | object\[] | Opcional    |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendInteractive/baileys/quickReply HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 178 

{ 
  "ticketId": 1262, 
  "body": { 
    "text": "Escolha uma opcao:" 
  }, 
  "footer": { 
    "text": "Rodape opcional" 
  }, 
  "buttons": [
    { 
      "display_text": "Opcao 1", 
      "id": "op1" 
    }, 
    { 
      "display_text": "Opcao 2", 
      "id": "op2" 
    } 
  ] 
}
```

### BaileysSingleSelect

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/baileys/singleSelect`

#### Autorizações

**bearerAuth**

`Authorization` string obrigatório

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

`ApiID` string obrigatório

#### Corpo

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `ticketId` | number | Opcional    |
| `body`     | object | Opcional    |
| `footer`   | object | Opcional    |
| `list`     | object | Opcional    |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendInteractive/baileys/singleSelect HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 235 

{ 
  "ticketId": 1262, 
  "body": { 
    "text": "Escolha uma opcao:" 
  }, 
  "footer": { 
    "text": "Rodape" 
  }, 
  "list": { 
    "title": "Ver opcoes", 
    "sections": [
      { 
        "title": "Secao 1", 
        "rows": [
          { 
            "id": "1", 
            "title": "Item 1", 
            "description": "Descricao" 
          }, 
          { 
            "id": "2", 
            "title": "Item 2" 
          } 
        ] 
      } 
    ] 
  } 
}
```

### BaileysPixButton

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/baileys/pixButton`

#### Autorizações

**bearerAuth**

`Authorization` string obrigatório

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

`ApiID` string obrigatório

#### Corpo

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| `ticketId` | number | Opcional    |
| `pixType`  | string | Opcional    |
| `pixKey`   | string | Opcional    |
| `pixName`  | string | Opcional    |
| `bodyText` | string | Opcional    |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendInteractive/baileys/pixButton HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 123 

{ 
  "ticketId": 1262, 
  "pixType": "EVP", 
  "pixKey": "chave-aleatoria-uuid", 
  "pixName": "Nome Beneficiario", 
  "bodyText": "Pague com PIX:" 
}
```

### BaileysCtaCopy

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/baileys/ctaCopy`

#### Autorizações

**bearerAuth**

`Authorization` string obrigatório

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

`ApiID` string obrigatório

#### Corpo

`application/json`

| Campo         | Tipo   | Obrigatório |
| ------------- | ------ | ----------- |
| `ticketId`    | number | Opcional    |
| `body`        | object | Opcional    |
| `footer`      | object | Opcional    |
| `displayText` | string | Opcional    |
| `copyCode`    | string | Opcional    |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendInteractive/baileys/ctaCopy HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 143 

{ 
  "ticketId": 1262, 
  "body": { 
    "text": "Copie seu codigo:" 
  }, 
  "footer": { 
    "text": "Valido por 24h" 
  }, 
  "displayText": "Copiar codigo", 
  "copyCode": "BR123456789" 
}
```

### BaileysCtaUrl

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/baileys/ctaUrl`

#### Autorizações

**bearerAuth**

`Authorization` string obrigatório

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

`ApiID` string obrigatório

#### Corpo

`application/json`

| Campo         | Tipo   | Obrigatório |
| ------------- | ------ | ----------- |
| `ticketId`    | number | Opcional    |
| `body`        | object | Opcional    |
| `footer`      | object | Opcional    |
| `displayText` | string | Opcional    |
| `url`         | string | Opcional    |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendInteractive/baileys/ctaUrl HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 151 

{ 
  "ticketId": 1262, 
  "body": { 
    "text": "Acesse nosso site:" 
  }, 
  "footer": { 
    "text": "Clique para visitar" 
  }, 
  "displayText": "Visitar site", 
  "url": "https://exemplo.com" 
}
```

### BaileysCtaCall

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendInteractive/baileys/ctaCall`

#### Autorizações

**bearerAuth**

`Authorization` string obrigatório

Bearer authentication header of the form Bearer \<token>.

#### Parâmetros de rota

`ApiID` string obrigatório

#### Corpo

`application/json`

| Campo         | Tipo   | Obrigatório |
| ------------- | ------ | ----------- |
| `ticketId`    | number | Opcional    |
| `body`        | object | Opcional    |
| `footer`      | object | Opcional    |
| `displayText` | string | Opcional    |
| `phoneNumber` | string | Opcional    |

#### Respostas

`200` Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/sendInteractive/baileys/ctaCall HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 147 

{ 
  "ticketId": 1262, 
  "body": { 
    "text": "Precisa de ajuda?" 
  }, 
  "footer": { 
    "text": "Ligue para nos" 
  }, 
  "displayText": "Ligar agora", 
  "phoneNumber": "+5511999999999" 
}
```
