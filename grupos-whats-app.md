# 👥 Grupos Whats App

## GroupAddParticipant

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/addParticipant`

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

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------: |
| whatsappId   | string    |         Não |
| groupIds     | string\[] |         Não |
| participants | string\[] |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/addParticipant HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 91 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ], 
  "participants": [
    "5511999990001" 
  ] 
}
```

## GroupChangeDescription

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/changeDescription`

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

| Campo       | Tipo      | Obrigatório |
| ----------- | --------- | ----------: |
| whatsappId  | string    |         Não |
| groupIds    | string\[] |         Não |
| description | string    |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/changeDescription HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 100 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ], 
  "description": "Nova descrição do grupo" 
}
```

## GroupChangePicture

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/changePicture`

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

| Campo      | Tipo      | Obrigatório |
| ---------- | --------- | ----------: |
| whatsappId | string    |         Não |
| groupIds   | string\[] |         Não |
| picture    | string    |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/changePicture HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 99 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ], 
  "picture": "https://exemplo.com/foto.jpg" 
}
```

## GroupChangeTitle

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/changeTitle`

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

| Campo      | Tipo      | Obrigatório |
| ---------- | --------- | ----------: |
| whatsappId | string    |         Não |
| groupIds   | string\[] |         Não |
| title      | string    |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/changeTitle HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 90 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ], 
  "title": "Novo Título do Grupo" 
}
```

## GroupCreate

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/create`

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

| Campo      | Tipo      | Obrigatório |
| ---------- | --------- | ----------: |
| whatsappId | string    |         Não |
| titles     | string\[] |         Não |
| number     | string    |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/create HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 81 

{ 
  "whatsappId": "{{whatsappId}}", 
  "titles": [
    "Meu Grupo 1" 
  ], 
  "number": "5511999990001" 
}
```

## GroupDemote

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/demote`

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

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------: |
| whatsappId   | string    |         Não |
| groupIds     | string\[] |         Não |
| participants | string\[] |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/demote HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 91 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ], 
  "participants": [
    "5511999990001" 
  ] 
}
```

## GroupGetInviteLink

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/getInviteLink`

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

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------: |
| whatsappId | string |         Não |
| groupId    | string |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/getInviteLink HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 55 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupId": "{{groupId}}" 
}
```

## GroupList

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/list`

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

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------: |
| whatsappId | string |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/list HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 31 

{ 
  "whatsappId": "{{whatsappId}}" 
}
```

## GroupListParticipants

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/listParticipants`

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

| Campo      | Tipo      | Obrigatório |
| ---------- | --------- | ----------: |
| whatsappId | string    |         Não |
| groupIds   | string\[] |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/listParticipants HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 58 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ] 
}
```

## GroupPromote

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/promote`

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

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------: |
| whatsappId   | string    |         Não |
| groupIds     | string\[] |         Não |
| participants | string\[] |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/promote HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 91 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ], 
  "participants": [
    "5511999990001" 
  ] 
}
```

## GroupRemoveParticipant

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/removeParticipant`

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

| Campo        | Tipo      | Obrigatório |
| ------------ | --------- | ----------: |
| whatsappId   | string    |         Não |
| groupIds     | string\[] |         Não |
| participants | string\[] |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/removeParticipant HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 91 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ], 
  "participants": [
    "5511999990001" 
  ] 
}
```

## GroupSetAdminsOnly

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/setAdminsOnly`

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

| Campo      | Tipo      | Obrigatório |
| ---------- | --------- | ----------: |
| whatsappId | string    |         Não |
| groupIds   | string\[] |         Não |
| adminsOnly | boolean   |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/setAdminsOnly HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 76 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupIds": [
    "{{groupId}}" 
  ], 
  "adminsOnly": true 
}
```

## GroupShowById

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/group/showById`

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

| Campo      | Tipo   | Obrigatório |
| ---------- | ------ | ----------: |
| whatsappId | string |         Não |
| groupId    | string |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/group/showById HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 55 

{ 
  "whatsappId": "{{whatsappId}}", 
  "groupId": "{{groupId}}" 
}
```

## ListGroupsInfo

**POST** `https://{{BaseUrl}}/v2/api/external/{ApiID}/listGroupInfo`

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

| Campo            | Tipo    | Obrigatório |
| ---------------- | ------- | ----------: |
| listGroups       | boolean |         Não |
| listParticipants | boolean |         Não |

### Respostas

`200` — Successful response

```http
POST /v2/api/external/{ApiID}/listGroupInfo HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 43 

{ 
  "listGroups": true, 
  "listParticipants": true 
}
```
