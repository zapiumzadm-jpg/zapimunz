# 💼 Oportunidades

## CreateOpportunity

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/createOpportunity`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------: |
| ApiID | string |         Sim |

### Corpo

`application/json`

| Campo           | Tipo    | Obrigatório |
| --------------- | ------- | ----------: |
| number          | string  |         Não |
| contactName     | string  |         Não |
| email           | string  |         Não |
| name            | string  |         Não |
| value           | number  |         Não |
| status          | string  |         Não |
| pipelineId      | number  |         Não |
| stageId         | number  |         Não |
| responsibleId   | number  |         Não |
| closingForecast | string  |         Não |
| description     | string  |         Não |
| validateNumber  | boolean |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/createOpportunity HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 291 

{ 
  "number": "5535912345678", 
  "contactName": "Nome do Contato", 
  "email": "contato@email.com", 
  "name": "Nome da Oportunidade 2", 
  "value": 10000, 
  "status": "open", 
  "pipelineId": 16, 
  "stageId": 7, 
  "responsibleId": 1, 
  "closingForecast": "2024-12-31", 
  "description": "Descrição da oportunidade", 
  "validateNumber": true 
}
```

## DeleteOpportunity

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/deleteOpportunity`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------: |
| ApiID | string |         Sim |

### Corpo

`application/json`

| Campo         | Tipo   | Obrigatório |
| ------------- | ------ | ----------: |
| opportunityId | number |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/deleteOpportunity HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 20 

{ 
  "opportunityId": 19 
}
```

## UpdateOpportunity

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/updateOpportunity`

### Autorizações

`bearerAuth`

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------: |
| ApiID | string |         Sim |

### Corpo

`application/json`

| Campo           | Tipo   | Obrigatório |
| --------------- | ------ | ----------: |
| opportunityId   | number |         Não |
| name            | string |         Não |
| value           | number |         Não |
| status          | string |         Não |
| pipelineId      | number |         Não |
| stageId         | number |         Não |
| responsibleId   | number |         Não |
| closingForecast | string |         Não |
| description     | string |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/updateOpportunity HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 205 

{ 
  "opportunityId": 30, 
  "name": "Nome da Oportunidade 2 API", 
  "value": 500, 
  "status": "open", 
  "pipelineId": 16, 
  "stageId": 7, 
  "responsibleId": 1, 
  "closingForecast": "2024-12-31", 
  "description": "Descrição da oportunidade" 
}
```
