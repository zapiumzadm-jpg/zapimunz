# 📅 Agendamentos E Lembretes

## AppointmentCreate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/appointment/create`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo        | Tipo   | Obrigatório |
| ------------ | ------ | ----------- |
| title        | string | Não         |
| description  | string | Não         |
| contactId    | string | Não         |
| contactName  | string | Não         |
| contactPhone | string | Não         |
| whatsappId   | string | Não         |
| startAt      | string | Não         |
| endAt        | string | Não         |
| status       | string | Não         |
| notes        | string | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/appointment/create HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 322 

{ 
  "title": "Reunião de Vendas", 
  "description": "Reunião sobre proposta comercial", 
  "contactId": "{{contactId}}", 
  "contactName": "João Silva", 
  "contactPhone": "5511999999999", 
  "whatsappId": "{{whatsappId}}", 
  "startAt": "2026-04-15T14:00:00.000Z", 
  "endAt": "2026-04-15T15:00:00.000Z", 
  "status": "pending", 
  "notes": "Levar proposta impressa" 
}
```

## AppointmentDelete

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/appointment/delete/{id}`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/appointment/delete/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

## AppointmentList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/appointment/list`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Parâmetros de consulta

| Nome      | Tipo    | Obrigatório | Descrição                                           | Exemplo                    |
| --------- | ------- | ----------- | --------------------------------------------------- | -------------------------- |
| page      | integer | Não         |                                                     | `1`                        |
| limit     | integer | Não         |                                                     | `20`                       |
| status    | string  | Não         | pending \| confirmed \| cancelled \| completed      | `pending`                  |
| startFrom | number  | Não         | Filtrar agendamentos a partir desta data (ISO 8601) | `2026-04-01T00:00:00.000Z` |
| startTo   | number  | Não         | Filtrar agendamentos até esta data (ISO 8601)       | `2026-04-30T23:59:59.000Z` |
| search    | string  | Não         | Busca por título ou nome do contato                 |                            |

### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/appointment/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## AppointmentShow

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/appointment/show/{id}`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/appointment/show/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## AppointmentUpdate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/appointment/update/{id}`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Campo        | Tipo   | Obrigatório |
| ------------ | ------ | ----------- |
| title        | string | Não         |
| description  | string | Não         |
| contactId    | string | Não         |
| contactName  | string | Não         |
| contactPhone | string | Não         |
| whatsappId   | string | Não         |
| startAt      | string | Não         |
| endAt        | string | Não         |
| status       | string | Não         |
| notes        | string | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/appointment/update/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 330 

{ 
  "title": "Reunião de Vendas (atualizada)", 
  "description": "Descrição atualizada", 
  "contactId": "{{contactId}}", 
  "contactName": "João Silva", 
  "contactPhone": "5511999999999", 
  "whatsappId": "{{whatsappId}}", 
  "startAt": "2026-04-15T15:00:00.000Z", 
  "endAt": "2026-04-15T16:00:00.000Z", 
  "status": "confirmed", 
  "notes": "Cliente confirmou presença" 
}
```

## ScheduleReminderCreate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/scheduleReminder/create`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Corpo

`application/json`

| Campo            | Tipo    | Obrigatório |
| ---------------- | ------- | ----------- |
| name             | string  | Não         |
| description      | string  | Não         |
| hoursBeforeEvent | number  | Não         |
| messageType      | string  | Não         |
| messageContent   | string  | Não         |
| whatsappId       | string  | Não         |
| active           | boolean | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/scheduleReminder/create HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 254 

{ 
  "name": "Lembrete 24h antes", 
  "description": "Envia mensagem ao contato 24h antes do agendamento", 
  "hoursBeforeEvent": 24, 
  "messageType": "message", 
  "messageContent": "Olá {{nome}}, lembrete da sua reunião amanhã!", 
  "whatsappId": "{{whatsappId}}", 
  "active": true 
}
```

## ScheduleReminderDelete

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/scheduleReminder/delete/{id}`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/scheduleReminder/delete/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

## ScheduleReminderList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/scheduleReminder/list`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/scheduleReminder/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## ScheduleReminderToggle

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/scheduleReminder/toggle/{id}`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/scheduleReminder/toggle/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

## ScheduleReminderUpdate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/scheduleReminder/update/{id}`

### Autorizações

| Nome          | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |
| id    | string | Sim         |

### Corpo

`application/json`

| Campo            | Tipo    | Obrigatório |
| ---------------- | ------- | ----------- |
| name             | string  | Não         |
| description      | string  | Não         |
| hoursBeforeEvent | number  | Não         |
| messageType      | string  | Não         |
| messageContent   | string  | Não         |
| whatsappId       | string  | Não         |
| active           | boolean | Não         |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/scheduleReminder/update/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 231 

{ 
  "name": "Lembrete 48h antes", 
  "description": "Envia mensagem 48h antes do evento", 
  "hoursBeforeEvent": 48, 
  "messageType": "message", 
  "messageContent": "Olá {{nome}}, sua reunião é em 2 dias!", 
  "whatsappId": "{{whatsappId}}", 
  "active": true 
}
```
