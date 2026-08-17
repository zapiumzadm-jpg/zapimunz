# 👥 Mensagens Em Grupo

## SendGroupMessageAPIText

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/group`

### Autorizações

**bearerAuth**

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------: |
| ApiID | string |         Sim |

### Corpo

`application/json`

| Campo       | Tipo    | Obrigatório |
| ----------- | ------- | ----------: |
| body        | string  |         Não |
| number      | string  |         Não |
| externalKey | string  |         Não |
| isClosed    | boolean |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/group HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 155 

{ 
  "body": "A mensagem desejada", 
  "number": "12356818915189153", 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK", 
  "isClosed": false 
}
```

## SendMessageAPIFileURLGroup

`POST https://{{BaseUrl}}/v2/api/external/{ApiID}/groupMediaUrl`

### Autorizações

**bearerAuth**

| Campo         | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------: | --------------------------------------------------------- |
| Authorization | string |         Sim | Bearer authentication header of the form Bearer \<token>. |

### Parâmetros de rota

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------: |
| ApiID | string |         Sim |

### Corpo

`application/json`

| Campo       | Tipo    | Obrigatório |
| ----------- | ------- | ----------: |
| mediaUrl    | string  |         Não |
| body        | string  |         Não |
| number      | string  |         Não |
| externalKey | string  |         Não |
| isClosed    | boolean |         Não |

### Respostas

| Status | Descrição           | Tipo             |
| ------ | ------------------- | ---------------- |
| 200    | Successful response | application/json |

```http
POST /v2/api/external/{ApiID}/groupMediaUrl HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 236 

{ 
  "mediaUrl": "https://comunidadezdg.com.br/wp-content/uploads/2022/07/icon100.png", 
  "body": "A mensagem desejada", 
  "number": "12356818915189153", 
  "externalKey": "ID_UNICA_DO_SISTEMA_CLIENTE_PARA_EXECUTAR_UMA_ACAO_COM_WEBHOOK", 
  "isClosed": false 
}
```
