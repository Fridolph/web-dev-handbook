# HTTP

## HTTP Headers

### 请说一下 HTTP 常用的状态码

::: details 查看提示

- 1XX 信息响应，如 100 继续响应
- 2XX 请求成功
  - 200 成功
  - 204 成功但没拿到内容
- 3XX 重定向
  - 301 永久重定向
  - 302 临时重定向
  - 304 从缓存拿
- 4XX 客户端错误
  - 400 坏请求
  - 401 客户端未验证
  - 403 无权限
  - 404 未找到
  - 405 方法未被许可
- 5XX 服务端错误
  - 500 服务器错误
    :::

### 请说一下 HTTP 常见请求头

::: details

- `Accept` 浏览器能够处理的内容类型
- `Accept-Charset` 浏览器能够显示的字符集
- `Accept-Encoding` 浏览器能够处理的压缩编码
- `Accept-Language` 浏览器当前设置的语言
- `Connection` 浏览器与服务器之间连接的类型
- `Cookie` 当前页面设置的任何 Cookie
- `Host` 发出请求的页面所在的域
- `Referer` 发出请求的页面的 URL
- `User-Agent` 浏览器的用户代理字符串

:::

### 请说一下 HTTP 常见响应头

::: details

- `Date` 表示消息发送的时间，时间的描述格式由 rfc822 定义
- `server` 服务器名称
- `Connection` 浏览器与服务器之间连接的类型
- `Cache-Control` 控制 HTTP 缓存

:::

### 常见 Content-Type 类型有哪些

::: details

- `application/x-www-form-urlencoded`：用于 URL 编码的表单数据，数据以键值对的形式发送。
- `multipart/form-data`：用于发送带有文件上传的表单数据，可以包含文本字段和文件字段。
- `application/json`：用于发送 JSON 格式的数据。
- `text/plain`：用于发送纯文本数据。
- `application/xml`：用于发送 XML 格式的数据。
- `text/xml`：用于发送 XML 格式的数据，与 application/xml 类似，但将数据视为纯文本。
- `application/octet-stream` 用于发送任意的二进制数据
  
::: tip
`Content-Type` 用于指定请求中的主体数据的类型。根据你要发送的数据类型，选择合适的 `Content-Type`。在 `Fetch API` 中，你可以通过设置请求头部中的 `Content-Type` 字段来指定 `Content-Type`
:::



## Restful API

### 说下对 Restful API 的理解

::: details 查看提示

- 一种 API 的设计方法（约定）
- 传统 API 把每个 URL 当做一个功能
- 而 Restful API 设计 把每个 URL 当做一个唯一的资源
  :::

### GET 和 POST 请求的区别

::: details

| 特性 | GET | POST |
| --- | --- | --- |
| 方法语义 | 获取资源，按 HTTP 定义具有安全性和幂等性 | 提交数据供资源处理，可创建资源或执行业务操作 |
| 请求数据 | 一般用路径和查询参数，请求体没有通用语义 | 常用请求体，格式由接口和 Content-Type 约定 |
| 响应缓存 | 可按 HTTP 缓存策略存储和复用 | 满足明确的响应缓存条件时也可缓存，实际较少使用 |

浏览器、代理和服务器各有 URL 与请求体大小限制。敏感数据要避免出现在易被记录的 URL 中，传输使用 HTTPS，请求体也要按服务端日志策略脱敏。参见 [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)。

:::

### PUT、POST 和 PATCH 怎么选？

::: details

- `PUT` 用客户端给出的完整表示替换指定资源，具体接口也可允许在该地址创建资源。
- `POST` 让目标资源处理请求，常用于创建下级资源或提交业务操作。
- `PATCH` 按媒体类型或业务契约局部修改。继续复习 [API 幂等、分页与字段语义](/学习自测/18nestjs/q_nestjs_8-api_engineering)。

:::

### SSE 和 WebSocket 如何选择？

::: details

任务进度、通知和模型输出多由服务端推向客户端，可以用 SSE。聊天室、实时协作等双方频繁推送的场景可以考虑 WebSocket。两种方式都要设计鉴权、断线后的恢复、超时和连接关闭。SSE 自动重连时，是否能从上次事件继续取决于服务端是否支持按事件 ID 重放。参见 [NestJS 全栈实践](/概念与原理/18nestjs/s_nestjs_10-fullstack)。

:::

### Cookie、Session 和 Token 各管什么？

::: details

Cookie 是浏览器的存储和携带机制，Session 是服务端管理的会话状态，Token 是可用于认证或授权的凭证。浏览器可以用 Cookie 携带 Session ID，也可以按接口约定用请求头携带 Token。HTTPS 保护传输的机密性与完整性，并验证服务器身份。应用还需要自己的身份校验、授权、输入处理和凭证管理。参见 [跨域与认证](/概念与原理/04http/s_http_8-cors_identity)。

:::

## 回顾

[http status code](../../概念与原理/04http/s_http_2-http_status_code.md)
