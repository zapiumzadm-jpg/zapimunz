# 📤 Envio Em Lote

### BulkDispatchIncrementProgress

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/bulkDispatch/incrementProgress/{dispatchId}

#### Autorizações

| Tipo       | Cabeçalho                      | Obrigatório |
| ---------- | ------------------------------ | ----------- |
| bearerAuth | Authorization: Bearer \<token> | Sim         |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| dispatchId | string | Sim         |

#### Corpo

`application/json`

| Campo   | Tipo    | Obrigatório |
| ------- | ------- | ----------- |
| success | boolean | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/bulkDispatch/incrementProgress/{dispatchId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 16 

{ 
  "success": true 
}
```

### BulkDispatchList

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/bulkDispatch/list

#### Autorizações

| Tipo       | Cabeçalho                      | Obrigatório |
| ---------- | ------------------------------ | ----------- |
| bearerAuth | Authorization: Bearer \<token> | Sim         |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo    | Obrigatório | Exemplo |
| --------- | ------- | ----------- | ------- |
| page      | integer | Não         | `1`     |
| limit     | integer | Não         | `20`    |

#### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/bulkDispatch/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### BulkDispatchShow

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/bulkDispatch/show/{dispatchId}

#### Autorizações

| Tipo       | Cabeçalho                      | Obrigatório |
| ---------- | ------------------------------ | ----------- |
| bearerAuth | Authorization: Bearer \<token> | Sim         |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| dispatchId | string | Sim         |

#### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/bulkDispatch/show/{dispatchId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### BulkDispatchUpdate

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/bulkDispatch/update/{dispatchId}

#### Autorizações

| Tipo       | Cabeçalho                      | Obrigatório |
| ---------- | ------------------------------ | ----------- |
| bearerAuth | Authorization: Bearer \<token> | Sim         |

#### Parâmetros de rota

| Parâmetro  | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| ApiID      | string | Sim         |
| dispatchId | string | Sim         |

#### Corpo

`application/json`

| Campo              | Tipo   | Obrigatório |
| ------------------ | ------ | ----------- |
| status             | string | Não         |
| cancellationReason | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/bulkDispatch/update/{dispatchId} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 69 

{ 
  "status": "cancelled", 
  "cancellationReason": "Cancelado pelo usuário" 
}
```

### BulkFastMessage

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/bulkFastMessage

{% hint style="info" %}
v2 crossChannelTicketCheck: quando a flag 'Verificar conversa em outros canais' do tenant esta ligada, destinatarios com ticket aberto ou pendente (em qualquer canal) NAO recebem o disparo. A resposta inclui skipped (contagem) e skippedNumbers (lista). Para ignorar a checagem nesta chamada, envie "skipActiveTicketCheck": false no body.
{% endhint %}

#### Autorizações

| Tipo       | Cabeçalho                      | Obrigatório |
| ---------- | ------------------------------ | ----------- |
| bearerAuth | Authorization: Bearer \<token> | Sim         |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------- |
| whatsappId   | string    | Não         |
| whatsappType | string    | Não         |
| arrayNumbers | string\[] | Não         |
| message      | string    | Não         |
| min          | number    | Não         |
| max          | number    | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/bulkFastMessage HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 157 

{ 
  "whatsappId": "{{whatsappId}}", 
  "whatsappType": "baileys", 
  "arrayNumbers": [
    "5511999990001", 
    "5511999990002" 
  ], 
  "message": "Olá, mensagem rápida!", 
  "min": 3, 
  "max": 8 
}
```

### BulkIndividual

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/bulkIndividual

#### Autorizações

| Tipo       | Cabeçalho                      | Obrigatório |
| ---------- | ------------------------------ | ----------- |
| bearerAuth | Authorization: Bearer \<token> | Sim         |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo       | Tipo   | Obrigatório |
| ----------- | ------ | ----------- |
| whatsappId  | string | Não         |
| number      | string | Não         |
| message     | string | Não         |
| externalKey | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/bulkIndividual HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 174 

{ 
  "whatsappId": "{{whatsappId}}", 
  "number": "5511999990001", 
  "message": "Olá, mensagem individual!", 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK" 
}
```

### BulkSendMessage

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/bulkSendMessage

{% hint style="info" %}
v2 crossChannelTicketCheck: quando a flag 'Verificar conversa em outros canais' do tenant esta ligada, destinatarios com ticket aberto ou pendente (em qualquer canal) NAO recebem o disparo. A resposta inclui skipped (contagem) e skippedNumbers (lista). Para ignorar a checagem nesta chamada, envie "skipActiveTicketCheck": false no body.
{% endhint %}

#### Autorizações

| Tipo       | Cabeçalho                      | Obrigatório |
| ---------- | ------------------------------ | ----------- |
| bearerAuth | Authorization: Bearer \<token> | Sim         |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------- |
| whatsappId   | string    | Não         |
| arrayNumbers | string\[] | Não         |
| message      | string    | Não         |
| min          | number    | Não         |
| max          | number    | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/bulkSendMessage HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 124 

{ 
  "whatsappId": "{{whatsappId}}", 
  "arrayNumbers": [
    "5511999990001", 
    "5511999990002" 
  ], 
  "message": "Olá, tudo bem?", 
  "min": 3, 
  "max": 8 
}
```

### BulkSendMessageWithVariable

`POST`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/bulkSendMessageWithVariable

{% hint style="info" %}
v2 crossChannelTicketCheck: quando a flag 'Verificar conversa em outros canais' do tenant esta ligada, o destinatario com ticket aberto ou pendente (em qualquer canal) NAO recebe o disparo. A resposta inclui skipped (contagem) e skippedNumbers (lista). Para ignorar a checagem nesta chamada, envie "skipActiveTicketCheck": false no body.
{% endhint %}

#### Autorizações

| Tipo       | Cabeçalho                      | Obrigatório |
| ---------- | ------------------------------ | ----------- |
| bearerAuth | Authorization: Bearer \<token> | Sim         |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| whatsappId | string | Não         |
| message    | string | Não         |
| dataInput  | string | Não         |
| min        | number | Não         |
| max        | number | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/bulkSendMessageWithVariable HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 165 

{ 
  "whatsappId": "{{whatsappId}}", 
  "message": "Olá {nome}, seu código é {codigo}", 
  "dataInput": "5511999990001,João,ABC123\n5511999990002,Maria,DEF456", 
  "min": 3, 
  "max": 8 
}
```
