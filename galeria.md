# 📂 Galeria

## GalleryDelete

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/gallery/delete/{id}`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |
| id        | string | Sim         |

### Corpo

`application/json`

object opcional

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/gallery/delete/{id} HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 2 

{}
```

## GalleryList

**GET** `https://{{BaseUrl}}/v2/api/external/{ApiID}/gallery/list`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Parâmetros de consulta

| Parâmetro  | Tipo    | Obrigatório | Exemplo |
| ---------- | ------- | ----------- | ------- |
| pageNumber | integer | Não         | `1`     |
| fileType   | string  | Não         | `image` |

### Respostas

`200` — Successful response

`application/json`

```http
GET /v2/api/external/{ApiID}/gallery/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## GalleryUpload

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/gallery/upload`

### Autorizações

**bearerAuth**

| Parâmetro     | Tipo   | Obrigatório | Descrição                                                  |
| ------------- | ------ | ----------- | ---------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer `<token>`. |

### Parâmetros de rota

| Parâmetro | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| ApiID     | string | Sim         |

### Corpo

`application/json`

| Parâmetro   | Tipo   | Obrigatório |
| ----------- | ------ | ----------- |
| description | string | Não         |

### Respostas

`200` — Successful response

`application/json`

```http
POST /v2/api/external/{ApiID}/gallery/upload HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 38 

{ 
  "description": "Arquivo de marketing" 
}
```
