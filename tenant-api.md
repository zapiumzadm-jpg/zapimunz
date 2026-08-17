# 🏢 Tenant API

## CreateApi

`POST https://{{BaseUrl}}/tenantCreateApi`

### Autorizações

**bearerAuth**

| Header        | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Corpo

`application/json`

| Campo            | Tipo              | Obrigatório |
| ---------------- | ----------------- | ----------- |
| name             | string            | Não         |
| sessionId        | number            | Não         |
| urlServiceStatus | string · anulável | Não         |
| urlMessageStatus | string · anulável | Não         |
| userId           | number            | Não         |
| authToken        | string            | Não         |
| tenant           | number            | Não         |

### Respostas

`200` Successful response

```http
POST /tenantCreateApi HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 121 

{ 
  "name": "API 1", 
  "sessionId": 1, 
  "urlServiceStatus": null, 
  "urlMessageStatus": null, 
  "userId": 1, 
  "authToken": "123456", 
  "tenant": 1 
}
```

## CreateSessionTenant

`POST https://{{BaseUrl}}/tenantApiCreateSession`

### Autorizações

**bearerAuth**

| Header        | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Corpo

`application/json`

| Campo  | Tipo   | Obrigatório |
| ------ | ------ | ----------- |
| tenant | number | Não         |
| name   | string | Não         |
| status | string | Não         |
| type   | string | Não         |

### Respostas

`200` Successful response

```http
POST /tenantApiCreateSession HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 83 

{ 
  "tenant": 1, 
  "name": "My WhatsApp Instance", 
  "status": "DISCONNECTED", 
  "type": "baileys" 
}
```

## DeleteApi

`POST https://{{BaseUrl}}/tenantDeleteApi`

### Autorizações

**bearerAuth**

| Header        | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Corpo

`application/json`

| Campo     | Tipo   | Obrigatório |
| --------- | ------ | ----------- |
| sessionId | number | Não         |
| userId    | number | Não         |
| tenant    | number | Não         |
| apiId     | string | Não         |

### Respostas

`200` Successful response

```http
POST /tenantDeleteApi HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 85 

{ 
  "sessionId": 43, 
  "userId": 1, 
  "tenant": 1, 
  "apiId": "5ec32c80-4549-4256-8ed1-ed57b86396c3" 
}
```

## ListTenants

`GET https://{{BaseUrl}}/tenantApiListTenants`

### Autorizações

**bearerAuth**

| Header        | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Respostas

`200` Successful response

```http
GET /tenantApiListTenants HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Accept: */*
```

## ShowTenant

`POST https://{{BaseUrl}}/tenantApiShowTenant`

### Autorizações

**bearerAuth**

| Header        | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Corpo

`application/json`

| Campo | Tipo   | Obrigatório |
| ----- | ------ | ----------- |
| id    | number | Não         |

### Respostas

`200` Successful response

```http
POST /tenantApiShowTenant HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 8 

{ 
  "id": 1 
}
```

## StoreTenant

`POST https://{{BaseUrl}}/tenantApiStoreTenant`

### Autorizações

**bearerAuth**

\| Header | Tipo | Obrigatório | Descrição | |---|---|---| | Authorization | string | Sim | Bearer authentication header of the form Bearer \<token>. |

### Corpo

`application/json`

| Campo            | Tipo    | Obrigatório |
| ---------------- | ------- | ----------- |
| status           | string  | Não         |
| name             | string  | Não         |
| maxUsers         | number  | Não         |
| maxConnections   | number  | Não         |
| acceptTerms      | boolean | Não         |
| email            | string  | Não         |
| password         | string  | Não         |
| userName         | string  | Não         |
| profile          | string  | Não         |
| paymentGateway   | string  | Não         |
| stripeCustomerId | string  | Não         |
| stripeToken      | string  | Não         |

### Respostas

`200` Successful response

```http
POST /tenantApiStoreTenant HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 305 

{ 
  "status": "active", 
  "name": "Empresa Exemplo", 
  "maxUsers": 3, 
  "maxConnections": 3, 
  "acceptTerms": true, 
  "email": "user@example.com", 
  "password": "securePassword123!", 
  "userName": "Pedro Bastos", 
  "profile": "admin", 
  "paymentGateway": "stripe", 
  "stripeCustomerId": "cus_XXXXXXXXXXXXXX", 
  "stripeToken": "sk_live_XXXXXXXXXXXXXXXX" 
}
```

## UpdateTenant

`POST https://{{BaseUrl}}/tenantApiUpdateTenant`

### Autorizações

**bearerAuth**

| Header        | Tipo   | Obrigatório | Descrição                                                 |
| ------------- | ------ | ----------- | --------------------------------------------------------- |
| Authorization | string | Sim         | Bearer authentication header of the form Bearer \<token>. |

### Corpo

`application/json`

| Campo                       | Tipo      | Obrigatório |
| --------------------------- | --------- | ----------- |
| identity                    | string    | Não         |
| status                      | string    | Não         |
| maxUsers                    | number    | Não         |
| maxConnections              | number    | Não         |
| paymentGateway              | string    | Não         |
| supportChatEnabled          | string    | Não         |
| menuVisibility              | string\[] | Não         |
| allowedChannels             | string\[] | Não         |
| channelConnectionLimits     | object    | Não         |
| oauthEnabled                | boolean   | Não         |
| oauthProxyUrl               | string    | Não         |
| instagramWebhookProxyUrl    | string    | Não         |
| instagramWebhookProxySecret | string    | Não         |
| messengerWebhookProxyUrl    | string    | Não         |
| messengerWebhookProxySecret | string    | Não         |

### Respostas

`200` Successful response

```http
POST /tenantApiUpdateTenant HTTP/1.1 
Host: {{BaseUrl}} 
Authorization: Bearer YOUR_SECRET_TOKEN 
Content-Type: application/json 
Accept: */* 
Content-Length: 942 

{ 
  "identity": "07122989674", 
  "status": "active", 
  "maxUsers": 100, 
  "maxConnections": 10, 
  "paymentGateway": "asaas", 
  "supportChatEnabled": "enabled", 
  "menuVisibility": [
    "Groups", 
    "MassDispatch", 
    "Kanban", 
    "Tasks", 
    "Api", 
    "ChatBot", 
    "Reports", 
    "Campaigns", 
    "PrivateChat", 
    "Teams", 
    "AllowedChannels" 
  ], 
  "allowedChannels": [
    "waba", 
    "baileys", 
    "whatsapp", 
    "meow", 
    "evo", 
    "zapi", 
    "uazapi", 
    "telegram", 
    "hub", 
    "webchat", 
    "webmail", 
    "wabaoauth", 
    "instagramoauth", 
    "facebookoauth" 
  ], 
  "channelConnectionLimits": { 
    "waba": 0, 
    "baileys": 0, 
    "whatsapp": 0, 
    "meow": 0, 
    "evo": 0, 
    "zapi": 0, 
    "uazapi": 0, 
    "telegram": 0, 
    "hub": 0, 
    "webchat": 0, 
    "webmail": 0, 
    "wabaoauth": 0, 
    "instagramoauth": 0, 
    "facebookoauth": 0 
  }, 
  "oauthEnabled": false, 
  "oauthProxyUrl": "https://proxy.exemplo.com/oauth", 
  "instagramWebhookProxyUrl": "https://proxy.exemplo.com/instagram/webhook", 
  "instagramWebhookProxySecret": "secret_instagram", 
  "messengerWebhookProxyUrl": "https://proxy.exemplo.com/messenger/webhook", 
  "messengerWebhookProxySecret": "secret_messenger" 
}
```
