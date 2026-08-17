# 📨 Mensagens

## GetMessageByMessageId

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/getMessageByMessageId`

### Autorizações

**bearerAuth**

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Descrição                                            |
| --------- | ------ | ----------: | ---------------------------------------------------- |
| messageId | string |         Não | ID da mensagem retornado pela Meta (ex: wamid.xxxxx) |

Exemplo: `wamid.xxxxx`

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/getMessageByMessageId HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## SendMessageAPIText

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}`

### Autorizações

**bearerAuth**

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------: |
| body           | string  |         Não |
| number         | string  |         Não |
| externalKey    | string  |         Não |
| isClosed       | boolean |         Não |
| validateNumber | boolean |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 173 

{ 
  "body": "A mensagem desejada", 
  "number": "5515998566622", 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK", 
  "isClosed": false, 
  "validateNumber": true 
}
```

## SendMessageAPIFileURL

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/url`

### Autorizações

**bearerAuth**

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------: |
| mediaUrl       | string  |         Não |
| body           | string  |         Não |
| number         | string  |         Não |
| externalKey    | string  |         Não |
| isClosed       | boolean |         Não |
| validateNumber | boolean |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/url HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 254 

{ 
  "mediaUrl": "https://comunidadezdg.com.br/wp-content/uploads/2022/07/icon100.png", 
  "body": "A mensagem desejada", 
  "number": "5515998566622", 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK", 
  "isClosed": false, 
  "validateNumber": true 
}
```

## SendMessageAPITextBase64

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/base64`

### Autorizações

**bearerAuth**

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

### Corpo

`application/json`

| Campo          | Tipo    | Obrigatório |
| -------------- | ------- | ----------: |
| body           | string  |         Não |
| number         | string  |         Não |
| base64Data     | string  |         Não |
| mimeType       | string  |         Não |
| fileName       | string  |         Não |
| isClosed       | boolean |         Não |
| validateNumber | boolean |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/base64 HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 277 

{ 
  "body": "A mensagem desejada", 
  "number": "5515998566622", 
  "base64Data": "iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAAHElEQVQI12P4//8/w38GIAXDIBKE0DHxgljNBAAO9TXL0Y4OHwAAAABJRU5ErkJggg==", 
  "mimeType": "image/png", 
  "fileName": "exemplo_imagem", 
  "isClosed": false, 
  "validateNumber": true 
}
```

## SendMessageAPIVoice

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/voice`

### Autorizações

**bearerAuth**

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

### Corpo

`application/json`

| Campo       | Tipo    | Obrigatório |
| ----------- | ------- | ----------: |
| audio       | string  |         Não |
| number      | string  |         Não |
| externalKey | string  |         Não |
| isClosed    | boolean |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/voice HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 198 

{ 
  "audio": "https://comunidadezdg.com.br/wp-content/uploads/2022/12/audio.ogg", 
  "number": "5515998566622", 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK", 
  "isClosed": false 
}
```

## SendMessageParams

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/params/`

### Autorizações

**bearerAuth**

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

### Parâmetros de consulta

| Parâmetro      | Tipo    | Obrigatório | Descrição                                                                                                                                       |
| -------------- | ------- | ----------: | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| body           | string  |         Não | Texto da mensagem que será enviada                                                                                                              |
| number         | integer |         Não | Número do WhatsApp do destinatário (formato: 5511999999999)                                                                                     |
| externalKey    | string  |         Não | Chave única do sistema para identificação (valor gerado do seu lado para controle do envio e não pode se repetir)                               |
| bearertoken    | string  |         Não | Token de autenticação                                                                                                                           |
| isClosed       | boolean |         Não | Define se o ticket será fechado após o envio                                                                                                    |
| validateNumber | boolean |         Não | Validar numero (opcional, padrao true). Se false, usa o numero exatamente como enviado, sem normalizacao do 9o digito BR (recomendado p/ WABA). |

Exemplos:

* `body`: `A%20mensagem%20desejadaa`
* `number`: `5515998566622`
* `externalKey`: `ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK`
* `bearertoken`: `{{BearerToken}}`
* `isClosed`: `false`
* `validateNumber`: `true`

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/params/ HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```
