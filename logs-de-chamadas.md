# 📞 Logs De Chamadas

### CallLogList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/callLog/list`

#### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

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

| Código | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/callLog/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### CallLogShow

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/callLog/show/{id}`

#### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

#### Respostas

| Código | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/callLog/show/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### WavoipCallList

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/wavoip/calls`

#### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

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

| Código | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/wavoip/calls HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

### WavoipCallShow

`GET https://{{BaseUrl}}/v2/api/external/{ApiID}/wavoip/calls/{id}`

#### Autorizações

| Tipo       | Campo         | Obrigatório | Descrição                                                 |
| ---------- | ------------- | ----------- | --------------------------------------------------------- |
| bearerAuth | Authorization | Sim         | Bearer authentication header of the form Bearer \<token>. |

#### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

#### Respostas

| Código | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
GET /v2/api/external/{ApiID}/wavoip/calls/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```
