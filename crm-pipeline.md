# 🏗️ CRM Pipeline

### PipelineCreate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/pipeline/create`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo       | Tipo   | Obrigatório |
| ----------- | ------ | ----------- |
| name        | string | Não         |
| description | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/pipeline/create HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 61 

{ 
  "name": "Funil de Vendas", 
  "description": "Pipeline principal" 
}
```

### PipelineDelete

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/pipeline/delete/{id}`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

#### Corpo

`application/json`

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/pipeline/delete/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### PipelineList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/pipeline/list`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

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
GET /v2/api/external/{ApiID}/pipeline/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### PipelineShow

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/pipeline/show/{id}`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

#### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/pipeline/show/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### PipelineUpdate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/pipeline/update/{id}`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

#### Corpo

`application/json`

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| name  | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/pipeline/update/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 27 

{ 
  "name": "Funil Atualizado" 
}
```

### StageCreate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/stage/create`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Corpo

`application/json`

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------- |
| name       | string | Não         |
| pipelineId | string | Não         |
| order      | number | Não         |
| color      | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/stage/create HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 81 

{ 
  "name": "Prospecção", 
  "pipelineId": "{{pipelineId}}", 
  "order": 1, 
  "color": "#00a300" 
}
```

### StageDelete

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/stage/delete/{id}`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

#### Corpo

`application/json`

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| object | object | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/stage/delete/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

### StageList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/stage/list`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

#### Parâmetros de consulta

| Parâmetro  | Tipo    | Obrigatório | Exemplo          |
| ---------- | ------- | ----------- | ---------------- |
| page       | integer | Não         | `1`              |
| limit      | integer | Não         | `20`             |
| pipelineId | string  | Não         | `{{pipelineId}}` |

#### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/stage/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### StageShow

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/stage/show/{id}`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

#### Respostas

`200` — Successful response

```http
GET /v2/api/external/{ApiID}/stage/show/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### StageUpdate

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/stage/update/{id}`

#### Autorizações

| Tipo       | Campo                | Obrigatório | Descrição                                                 |
| ---------- | -------------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization string | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

#### Corpo

`application/json`

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| name  | string | Não         |

#### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/stage/update/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 25 

{ 
  "name": "Qualificação" 
}
```
