# 📨 Mensagens Avançadas

## SearchMessages

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/searchMessages`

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

| Parâmetro   | Tipo    | Obrigatório | Exemplo        |
| ----------- | ------- | ----------: | -------------- |
| ticketId    | string  |         Não | `{{ticketId}}` |
| searchParam | string  |         Não | `olá`          |
| page        | integer |         Não | `1`            |
| limit       | integer |         Não | `20`           |

### Respostas

| Status | Descrição           | Tipo             |
| -----: | ------------------- | ---------------- |
|    200 | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/searchMessages HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## SendLocation

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendLocation`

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

| Campo       | Tipo              | Obrigatório |
| ----------- | ----------------- | ----------: |
| number      | string            |         Não |
| latitude    | number            |         Não |
| longitude   | number            |         Não |
| name        | string            |         Não |
| address     | string            |         Não |
| ticketId    | string · anulável |         Não |
| externalKey | string            |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| -----: | ------------------- | ---------------- |
|    200 | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/sendLocation HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 213 

{ 
  "number": "5511999990001", 
  "latitude": -23.5505, 
  "longitude": -46.6333, 
  "name": "São Paulo", 
  "address": "Av. Paulista, 1000", 
  "ticketId": null, 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK" 
}
```

## SendVcard

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/sendVcard`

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

| Campo       | Tipo              | Obrigatório |
| ----------- | ----------------- | ----------: |
| number      | string            |         Não |
| contact     | object\[]         |         Não |
| ticketId    | string · anulável |         Não |
| externalKey | string            |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| -----: | ------------------- | ---------------- |
|    200 | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/sendVcard HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 228 

{ 
  "number": "5511999990001", 
  "contact": [
    { 
      "fullName": "João Silva", 
      "wuid": "5511999990002@s.whatsapp.net", 
      "phoneNumber": "5511999990002" 
    } 
  ], 
  "ticketId": null, 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK" 
}
```
