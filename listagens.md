# 📊 Listagens

### GetAllSessionApis

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/getAllSessionApis

#### Autorizações

**bearerAuth**

| Nome          | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

#### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

#### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/getAllSessionApis HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### ListChannels

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/listChannels

#### Autorizações

**bearerAuth**

| Nome          | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

#### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

#### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/listChannels HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### ListContacts

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/listContacts

#### Autorizações

**bearerAuth**

| Nome          | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

#### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

#### Parâmetros de consulta

| Nome        | Tipo    | Obrigatório | Descrição                     | Exemplo |
| ----------- | ------- | ----------- | ----------------------------- | ------- |
| pageNumber  | integer | Não         | Número da página              | `1`     |
| searchParam | string  | Não         | Parâmetro de busca (opcional) |         |
| walletId    | string  | Não         | ID da wallet (opcional)       |         |
| tagId       | string  | Não         | ID da tag (opcional)          |         |

#### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/listContacts HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### ListOpportunities

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/listOpportunities

#### Autorizações

**bearerAuth**

| Nome          | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

#### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

#### Parâmetros de consulta

| Nome       | Tipo    | Obrigatório | Descrição                         | Exemplo |
| ---------- | ------- | ----------- | --------------------------------- | ------- |
| page       | integer | Não         | Número da página                  | `1`     |
| limit      | integer | Não         | Limite de resultados por página   | `40`    |
| status     | string  | Não         | Status da oportunidade (opcional) |         |
| pipelineId | string  | Não         | ID do pipeline (opcional)         |         |

#### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/listOpportunities HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### ListQueues

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/listQueues

#### Autorizações

**bearerAuth**

| Nome          | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

#### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

#### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/listQueues HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### ListSessions

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/listSessions

#### Autorizações

**bearerAuth**

| Nome          | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

#### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

#### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/listSessions HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### ListTags

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/listTags

#### Autorizações

**bearerAuth**

| Nome          | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

#### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

#### Parâmetros de consulta

| Nome     | Tipo    | Obrigatório | Descrição                            | Exemplo |
| -------- | ------- | ----------- | ------------------------------------ | ------- |
| isActive | boolean | Não         | Filtrar por tags ativas (true/false) | `true`  |

#### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/listTags HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### ListTickets

`GET`

https://\{{BaseUrl\}}/v2/api/external/{ApiID}/listTickets

#### Autorizações

**bearerAuth**

| Nome          | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

#### Parâmetros de rota

| Nome  | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| ApiID | string | Sim         |

#### Parâmetros de consulta

| Nome        | Tipo    | Obrigatório | Descrição                                | Exemplo |
| ----------- | ------- | ----------- | ---------------------------------------- | ------- |
| pageNumber  | integer | Não         | Número da página                         | `1`     |
| status      | string  | Não         | Status do ticket (open, pending, closed) | `open`  |
| searchParam | string  | Não         | Parâmetro de busca (opcional)            |         |
| queuesIds   | string  | Não         | IDs das filas (opcional)                 |         |
| whatsappIds | string  | Não         | IDs dos canais (opcional)                |         |

#### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/listTickets HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```
