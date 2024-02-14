

#### Public interface, `*` represents any `URL` suffix

- ChatGPT-API
  - `/public-api/*`
  - `/backend-api/*`
  
- OpenAI-API
  - `/v1/*`

- Platform-API
  - `/dashboard/*`

- ChatGPT-To-API
  - `/v1/chat/completions`
  > About using `ChatGPT` to `API`, use `AceessToken` directly as `API Key`

- Files-API
  - `/files/*`
  > Image and file upload and download API proxy, the API returned by the `/backend-api/files` interface has been converted to `/files/*`

- Arkose-API
  - `/auth/arkose_token/:pk`
  > where pk is the arkose type ID, such as requesting Arkose for GPT4, `/auth/arkose_token/35536E1E-65B4-4D96-9D97-6ADB7EFF8147`. If `GPT-4` starts to force blob parameters, you need to bring `AccessToken` -> `/auth/arkose_token/35536E1E-65B4-4D96-9D97-6ADB7EFF8147?blob=your_access_token`

- Authorization
  > Except for login, use `Authorization: Bearer xxxx`, [Python Example](https://github.com/gngpp/ninja/blob/main/doc/authorization.md)
  
  - Login: `/auth/token`, optional parameter of form `option`, defaults to `web` login, returns `AccessToken` and `Session`; parameter is `apple`/`platform`, returns `AccessToken` and `RefreshToken`. Among them, the `ChatGPT App` login method for the `Apple` platform requires the `preauth_cookie` endpoint and the startup parameter setting `--preauth-endpoint https://example.com/api`. It is recommended to use [xyhelper](https:/ /github.com/xyhelper) Provided free endpoint: `https://tcr9i.xyhelper.cn/auth/preauth`
  - Refresh `RefreshToken`: `POST /auth/refresh_token`, support `platform`/`apple` revocation
  - Revoke `RefreshToken`: `POST /auth/revoke_token`, supports `platform`/`apple` revocation
  - Refresh `Session`: `POST /auth/refresh_session`, use the `Session` returned by `web` login to refresh
  - Obtain `Sess token`: `POST /auth/sess_token`, use `AccessToken` of `platform` to obtain
  - Obtain `Billing`: `GET /auth/billing`, use `sess token` to obtain
  
  ```shell
  # Generate certificate
  ninja genca

  ninja run --pbind 0.0.0.0:8888

  # Set the network on your mobile phone to set your proxy listening address, for example: http://192.168.1.1:8888
  # Then open the browser http://192.168.1.1:8888/preauth/cert, download the certificate, install it and trust it, then open iOS ChatGPT and you can play happily
   ```

#### API documentation

- Platfrom API [doc](https://platform.openai.com/docs/api-reference)
- Backend API [doc1](https://github.com/gngpp/ninja/blob/main/doc/rest.http) or [doc2](https://github.com/gngpp/ninja/blob/main/doc/python-requests.ipynb)
  > The example is only part of it, the official `API` is proxied according to `/backend-api/*`

#### Basic services

- ChatGPT WebUI
- Expose `ChatGPT-API`/`OpenAI-API` proxies
- `API` prefix is consistent with the official one
- `ChatGPT` to `API`
- Can access third-party clients
- Can access IP proxy pool to improve concurrency
- Supports obtaining RefreshToken
- Support file feature pooling in HAR format

#### Parameter Description

> **Default working directory `~/.ninja`**

- `--level`, environment variable `LOG`, log level: default info
- `--bind`, environment variable `BIND`, service listening address: default 0.0.0.0:7999,
- `--tls-cert`, environment variable `TLS_CERT`', TLS certificate public key. Supported format: EC/PKCS8/RSA
- `--tls-key`, environment variable `TLS_KEY`, TLS certificate private key
- `--enable-webui`, the built-in WebUI is turned off by default. Use this parameter to enable it. You must set `--arkose-endpoint`. If your exit access domain name is `example.com`, then you need to set `--arkose-endpoint https://example.com`
- `--enable-file-proxy`, environment variable `ENABLE_FILE_PROXY`, turns on the file upload and download API proxy
- `--enable-arkose-proxy`, enable obtaining `Arkose Token` endpoint
- `--enable-direct`, enable direct connection, add the IP bound to the `interface` export to the proxy pool
- `--proxies`, proxy, supports proxy pool, multiple proxies are separated by `,`, format: protocol://user:pass@ip:port
- `--no-keepalive` turns off Http Client Tcp keepalive
- `--fastest-dns` Use the built-in fastest DNS group
- `--visitor-email-whitelist`, whitelist restriction, the restriction is for AccessToken, the parameter is the email address, multiple email addresses are separated by `,`
- `--cookie-store`, enable Cookie Store
- `--cf-site-key`, Cloudflare turnstile captcha site key
- `--cf-secret-key`, Cloudflare turnstile captcha secret key
- `--arkose-endpoint`, ArkoseLabs endpoint, for example: <https://client-api.arkoselabs.com>
- `--arkose-har-dir`, ArkoseLabs HAR feature file directory path, for example: `~/har`, if the path is not specified, the default path `~/.ninja` will be used
- `--arkose-solver`, ArkoseLabs solver platform, for example: yescaptcha
- `--arkose-solver-key`, ArkoseLabs solver client key
- `--arkose-gpt3-experiment`, to enable GPT-3.5 ArkoseLabs experiment
- `--arkose-gpt3-experiment-solver`, to open the GPT-3.5 ArkoseLabs experiment, you need to upload the HAR feature file, and the correctness of the ArkoseToken will be verified
- `--impersonate-uas`, you can optionally simulate UA randomly. Use `,` to separate multiple ones. Please see the command manual for details.
- `--auth-key`, `API` authentication `Key` of `Login`/`HAR Manager`/`Arkose`, sent using `Authorization Bearer` format
- `--preauth-endpoint`, enable the `preauth_cookie` endpoint for `Apple` platform `ChatGPT App` login

##### Advanced proxy usage

The built-in protocols and proxy types of agents are divided into built-in protocols: `all/api/auth/arkose`, where `all` is for all clients, `api` is for all `OpenAI API`, `auth` is for authorization/login, `arkose` For ArkoseLabs; proxy type: `interface/proxy/ipv6_subnet`, where `interface` represents the bound export `IP` address, `proxy` represents the upstream proxy protocol: `http/https/socks5/socks5h`, `ipv6_subnet` represents the A random IP address within the IPv6 subnet acts as a proxy. The format is `proto|proxy`, example: **`all|socks5://192.168.1.1:1080, api|10.0.0.1, auth|2001:db8::/32, http://192.168.1.1:1081`**, without built-in protocol, the protocol defaults to `all`.

> Regarding the proxy `http/https/socks5/socks5h`, only when the `socks5h` protocol is used, the DNS resolution will go through the proxy resolution, otherwise the `local`/`built-in` DNS resolution will be used

##### Agent usage rules

1) The existence of `interface` \ `proxy` \ `ipv6_subnet`

When `--enable-direct` is turned on, `proxy` + `interface` will be used as the proxy pool; if `--enable-direct` is not turned on, `proxy` will be used only if the number of `proxy` is greater than or equal to 2, otherwise it will Use `ipv6_subnet` as the proxy pool and `interface` as the fallback address.

2) The existence of `interface` \ `proxy`

When `--enable-direct` is turned on, `proxy` + `interface` will be used as the proxy pool; if `--enable-direct` is not turned on, only `proxy` will be used as the proxy pool.
  
3) The existence of `proxy` \ `ipv6_subnet`

The rules are the same as (1), except that there is no `interface` as the fallback address.

4) The existence of `interface` \ `ipv6_subnet`
When `--enable-direct` is turned on and the number of `interface` is greater than or equal to 2, `interface` will be used as the proxy pool; if `--enable-direct` is not turned on, `ipv6_subnet` will be used as the proxy pool and `interface` will be used as the proxy pool. fallback address.

5) The existence of `proxy`

When `--enable-direct` is enabled, `proxy` + default direct connection is used as the proxy pool; when `--enable-direct` is not enabled, only `proxy` is used as the proxy pool

6) The existence of `ipv6_subnet`

Regardless of whether `--enable-direct` is turned on, `ipv6_subnet` will be used as the proxy pool
