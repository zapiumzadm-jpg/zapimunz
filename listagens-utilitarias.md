# 🔍 Listagens Utilitárias

### ListAutoReplies

`GET`

```http
GET /v2/api/external/{ApiID}/listAutoReplies HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

**URL**

`https://{{BaseUrl}}/v2/api/external/{ApiID}/listAutoReplies`

**Autorizações**

`bearerAuth`

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

**Respostas**

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

### ListChatFlows

`GET`

```http
GET /v2/api/external/{ApiID}/listChatFlows HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

**URL**

`https://{{BaseUrl}}/v2/api/external/{ApiID}/listChatFlows`

**Autorizações**

`bearerAuth`

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

**Respostas**

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

### ListFastReplies

`GET`

```http
GET /v2/api/external/{ApiID}/listFastReplies HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

**URL**

`https://{{BaseUrl}}/v2/api/external/{ApiID}/listFastReplies`

**Autorizações**

`bearerAuth`

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

**Parâmetros de rota**

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------: |
| ApiID     | string |         Sim |

**Respostas**

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |
