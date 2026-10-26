# API 接口文档

**统一返回格式**

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {}
}
```

## 通用状态码

|code|说明|
| ------| ----------------------------------------------|
|200|成功|
|400|参数校验失败|
|401|未登录 / Token 无效 / Token 已登出（黑名单）|
|403|权限不足|
|500|服务器异常|

## 通用说明

* BaseURL：`http://localhost:8080`​
* Content-Type：`application/json`​
* 认证方式：Bearer JWT
* Token 有效期：30 分钟
* 认证规则：登录、注册、激活、登出接口无需认证；其余接口请求头携带 `Authorization: Bearer {accessToken}`​

---

## 认证模块 `/api/auth`​

### 1. 用户注册

* 请求地址：`POST /api/auth/register`​
* 权限：无需认证
* 请求体

```
{
  "username": "test001",
  "password": "123456",
  "email": "test@163.com"
}
```

* 成功响应

```
{
  "code": 200,
  "msg": "操作成功",
  "data": null
}
```

> 业务说明：注册成功后向邮箱发送激活链接，未激活账号无法登录

### 2. 邮箱账号激活

* 请求地址：`GET /api/auth/activate`​
* 权限：无需认证
* Query 参数：`uuid`​ 用户激活唯一标识
* 请求示例：`GET /api/auth/activate?token=xxxxxxxxx`​
* 成功响应

```
{
  "code": 200,
  "msg": "激活成功，请前往登录",
  "data": null
}
```

> 业务说明：激活成功，更新用户表 `activated = true`​

### 3. 账号密码登录

* 请求地址：`POST /api/auth/login`​
* 权限：无需认证
* 请求体

```
{
  "username": "test001",
  "password": "123456"
}
```

* 成功响应

```
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "accessToken": "eyJraWQiOiIzMzhiMjgyMi1lYmY1LTQyMWItYjFhYS05OTM4MmFlMWQ3NjQiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidGVzdDAwMSIsImV4cCI6MTc5MzAyMDAzMywiaWF0IjoxNzkzMDE4MjMzLCJhdXRob3JpdGllcyI6WyJVU0VSIiwiRkFDVE9SX1BBU1NXT1JEIl19.CsRi4k8EWrvz5XPvfQEh9jExcWXhOgOrdjk2GqdtRQYSGPTmbgCpwF2OmMVpelwbSVKIt39SUiLpjzig8ZLntzkOWHrAkV5D02rHg-P7uluU7VSB8AK_PmO-JeqCiQyQ9KeubxNyBcdT8mnxo0CHNDB-RI4zZncnXYQbrAaTdsAIUOChBCwBWzIyenzvCCGTnIQqFNvgBf5LOPnMG-9TyAxF5Do8e2-PFhKicVL2z7CamdKgrD-erFjNiQy8vWS6Njc15y0YHxtFx48nFL_5u7e948bec9w59WfN_pfVEaZ784nuJ6r-FpfFCkTj8N9zBCEDlmvI1Gb1DE9v4DE8sA",
    "expiresIn": 1800,
    "refreshToken": null,
    "tokenType": "Bearer"
  }
}
```

> 业务说明：校验账号密码、账号激活状态、账号启用状态；返回 JWT，有效期 30 分钟

### 4. 登出（JSON 传参）

* 请求地址：`POST /api/auth/logout`​
* 权限：无需认证
* 请求体

```
{
  "token": "Bearer eyJraWQiOiIzMzhiMjgyMi1lYmY1LTQyMWItYjFhYS05OTM4MmFlMWQ3NjQiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJzZWxmIiwic3ViIjoidGVzdDAwMSIsImV4cCI6MTc5MzAyMDAzMywiaWF0IjoxNzkzMDE4MjMzLCJhdXRob3JpdGllcyI6WyJVU0VSIiwiRkFDVE9SX1BBU1NXT1JEIl19.CsRi4k8EWrvz5XPvfQEh9jExcWXhOgOrdjk2GqdtRQYSGPTmbgCpwF2OmMVpelwbSVKIt39SUiLpjzig8ZLntzkOWHrAkV5D02rHg-P7uluU7VSB8AK_PmO-JeqCiQyQ9KeubxNyBcdT8mnxo0CHNDB-RI4zZncnXYQbrAaTdsAIUOChBCwBWzIyenzvCCGTnIQqFNvgBf5LOPnMG-9TyAxF5Do8e2-PFhKicVL2z7CamdKgrD-erFjNiQy8vWS6Njc15y0YHxtFx48nFL_5u7e948bec9w59WfN_pfVEaZ784nuJ6r-FpfFCkTj8N9zBCEDlmvI1Gb1DE9v4DE8sA"
}
```

* 成功响应

```
{
  "code": 200,
  "msg": "操作成功",
  "data": null
}
```

> 业务说明：将 token 存入 Redis 黑名单，随剩余有效期自动过期；前端收到成功后清除本地 token 并跳转登录页

---

## 管理员接口 `/api/auth/admin`​

> 需要权限：`ADMIN`​，请求头携带 Bearer Token

### 1. 启用 / 禁用用户

* 请求地址：`POST /api/auth/admin/user/enabled`​
* 请求体

```json
{
  "userUuid": 1,
  "enabled": false
}
```

* 成功响应

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": null
}
```

> 业务说明：控制账户启用 / 禁用，禁用后账号无法登录

‍
