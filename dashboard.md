# 📊 Dashboard

### DashTicketsAndTimes

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsAndTimes`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsAndTimes HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsChannels

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsChannels`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsChannels HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsEvolution

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsEvolution`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsEvolution HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsEvolutionByValue

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsEvolutionByValue`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsEvolutionByValue HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsEvolutionChannelsName

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsEvolutionChannelsName`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsEvolutionChannelsName HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsPerUser

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsPerUser`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsPerUser HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsQueue

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsQueue`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsQueue HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsReasons

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsReasons`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsReasons HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsStatus

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsStatus`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsStatus HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### DashTicketsUser

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/dash/ticketsUser`

#### Autorizações

`bearerAuth`

| Cabeçalho     | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro | Tipo   | Obrigatório | Exemplo      |
| --------- | ------ | ----------- | ------------ |
| startDate | string | Não         | `2026-03-01` |
| endDate   | string | Não         | `2026-03-31` |

#### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/dash/ticketsUser HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```
