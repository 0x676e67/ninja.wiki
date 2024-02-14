

#### 公开接口, `*` 表示任意`URL`后缀

- ChatGPT-API
  - `/public-api/*`
  - `/backend-api/*`
  
- OpenAI-API
  - `/v1/*`

- Platform-API
  - `/dashboard/*`
  
- ChatGPT-To-API
  - `/v1/chat/completions`
  > 关于`ChatGPT`转`API`使用方法，`AceessToken`当`API Key`使用

- Files-API
  - `/files/*`
  > 图片和文件上下传API代理，`/backend-api/files`接口返回的API已经转为`/files/*`

- Arkose-API
  - `/auth/arkose_token/:pk`
  > 其中pk为arkose类型的ID，比如请求GPT4的Arkose，`/auth/arkose_token/35536E1E-65B4-4D96-9D97-6ADB7EFF8147`，若`GPT-4`开始强制blob参数，需要带上`AccessToken` -> `/auth/arkose_token/35536E1E-65B4-4D96-9D97-6ADB7EFF8147?blob=your_access_token`

- Authorization

  > 除了登录，都使用`Authorization: Bearer xxxx`，[Python Example](https://github.com/gngpp/ninja/blob/main/doc/authorization.md)

  - 登录: `/auth/token`，表单`option`可选参数，默认为`web`登录，返回`AccessToken`与`Session`；参数为`apple`/`platform`，返回`AccessToken`与`RefreshToken`。其中`Apple`平台`ChatGPT App`登录方式，需要提供`preauth_cookie`端点，启动参数设置`--preauth-endpoint https://example.com/api`，推荐使用[xyhelper](https://github.com/xyhelper)提供的免费端点: `https://tcr9i.xyhelper.cn/auth/preauth`
  - 刷新 `RefreshToken`: `POST /auth/refresh_token`，支持`platform`/`apple`撤销
  - 撤销 `RefreshToken`: `POST /auth/revoke_token`, 支持`platform`/`apple`撤销
  - 刷新 `Session`: `POST /auth/refresh_session`，使用`web`登录返回的`Session`刷新
  - 获取 `Sess token`: `POST /auth/sess_token`，使用`platform`的`AccessToken`获取
  - 获取 `Billing`: `GET /auth/billing`，使用`sess token`获取

#### API文档

- Platfrom API [doc](https://platform.openai.com/docs/api-reference)
- Backend API [doc1](https://github.com/gngpp/ninja/blob/main/doc/rest.http) or [doc2](https://github.com/gngpp/ninja/blob/main/doc/python-requests.ipynb)
  > 例子只是部分，根据`/backend-api/*`代理了官方`API`

#### 基本服务

- ChatGPT WebUI
- 公开`ChatGPT-API`/`OpenAI-API`代理
- `API`前缀与官方一致
- `ChatGPT` 转 `API`
- 可接入第三方客户端
- 可接入IP代理池，提高并发
- 支持获取RefreshToken
- 支持以HAR格式文件特征池

#### 参数说明

> **默认工作目录`~/.ninja`**

- `--level`，环境变量 `LOG`，日志级别: 默认info
- `--bind`，环境变量 `BIND`， 服务监听地址: 默认0.0.0.0:7999，
- `--tls-cert`，环境变量 `TLS_CERT`，TLS证书公钥，支持格式: EC/PKCS8/RSA
- `--tls-key`，环境变量 `TLS_KEY`，TLS证书私钥
- `--enable-webui`, 默认关闭自带的WebUI，使用此参数开启，必须设置`--arkose-endpoint`，如果你的出口访问域名是`example.com`，那么你需要设置`--arkose-endpoint https://example.com`
- `--enable-file-proxy`，环境变量`ENABLE_FILE_PROXY`，开启文件上下传API代理
- `--enable-arkose-proxy`，开启获取`Arkose Token`端点
- `--enable-direct`，开启直连，将绑定`interface`出口的IP的加入代理池
- `--proxies`，代理，支持代理池，多个代理使用`,`隔开，格式: protocol://user:pass@ip:port
- `--no-keepalive` 关闭Http Client Tcp保活
- `--fastest-dns` 使用内置最快DNS组
- `--visitor-email-whitelist`，白名单限制，限制针对AccessToken，参数为邮箱，多个邮箱用`,`隔开
- `--cookie-store`，开启Cookie Store
- `--cf-site-key`，Cloudflare turnstile captcha site key
- `--cf-secret-key`，Cloudflare turnstile captcha secret key
- `--arkose-endpoint`，ArkoseLabs endpoint，例如: <https://client-api.arkoselabs.com>
- `--arkose-har-dir`，ArkoseLabs HAR特征文件目录路径，例如: `~/har`，不指定路径则使用默认路径`~/.ninja`
- `--arkose-solver`，ArkoseLabs solver platform，例如: yescaptcha
- `--arkose-solver-key`，ArkoseLabs solver client key
- `--arkose-gpt3-experiment`，开启GPT-3.5 ArkoseLabs实验
- `--arkose-gpt3-experiment-solver`，开启GPT-3.5 ArkoseLabs实验，需要上传HAR特征文件，并且会校验ArkoseToken正确性
- `--impersonate-uas`，可选随机模拟UA，多个使用`,`隔开，详细请看命令手册
- `--auth-key`，`登录`/`HAR Manager`/`Arkose`的`API`认证`Key`，使用`Authorization Bearer`格式发送
- `--preauth-endpoint`, 启用`Apple`平台`ChatGPT App`登录的`preauth_cookie`端点

##### 代理高阶用法

分代理内置协议和代理类型，内置协议: `all/api/auth/arkose`，其中`all`针对所有客户端，`api`针对所有`OpenAI API`，`auth`针对授权/登录，`arkose`针对ArkoseLabs；代理类型: `interface/proxy/ipv6_subnet`，其中`interface`表示绑定的出口`IP`地址，`proxy`表示上游代理协议: `http/https/socks5/socks5h`，`ipv6_subnet`表示用Ipv6子网段内随机IP地址作为代理。格式为`proto|proxy`，例子: **`all|socks5://192.168.1.1:1080, api|10.0.0.1, auth|2001:db8::/32, http://192.168.1.1:1081`**，不带内置协议，协议默认为`all`。

> 关于代理`http/https/socks5/socks5h`，只有使用`socks5h`协议时，DNS解析才会走代理解析，否则将使用`本地`/`内置`DNS解析

##### 代理使用规则

1) 存在`interface` \ `proxy` \ `ipv6_subnet`

当开启`--enable-direct`，那么将使用`proxy` + `interface`作为代理池；未开启`--enable-direct`，只有`proxy`数量大于等于2才使用`proxy`，否则将使用 `ipv6_subnet`作为代理池，`interface`作为fallback地址。

2) 存在`interface` \ `proxy`

当开启`--enable-direct`，那么将使用`proxy` + `interface`作为代理池；未开启`--enable-direct`，只使用`proxy`作为代理池。
  
3) 存在`proxy` \ `ipv6_subnet`

规则同(1)，只是没有`interface`作为fallback地址。

4) 存在`interface` \ `ipv6_subnet`
当开启`--enable-direct`，同时`interface`数量大于等于2似，`interface`作为代理池；未开启`--enable-direct`，将使用 `ipv6_subnet`作为代理池，`interface`作为fallback地址。

5) 存在`proxy`

当开启`--enable-direct`,使用`proxy` + 默认直连作为代理池；未开启`--enable-direct`，只使用`proxy`作为代理池

6) 存在`ipv6_subnet`

无论是否开启`--enable-direct`，都将使用`ipv6_subnet`作为代理池
