```shell
$ ninja --help
Reverse engineered ChatGPT proxy

Usage: ninja [COMMAND]

Commands:
  run      Run the HTTP server
  stop     Stop the HTTP server daemon
  start    Start the HTTP server daemon
  restart  Restart the HTTP server daemon
  ps       Http server running process information
  log      Show the Http server daemon log
  ua       Generate MITM CA certificate
  gt       Generate config template file (toml format file)
  update   Update the application
  help     Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version

$ ninja run --help
Run the HTTP server

Usage: ninja run [OPTIONS]

Options:
  -L, --level <LEVEL>
          Log level (info/debug/warn/trace/error) [env: LOG=] [default: info]
  -C, --config <CONFIG>
          Configuration file path (toml format file) [env: CONFIG=]
  -b, --bind <BIND>
          Server bind address [env: BIND=] [default: 0.0.0.0:7999]
      --concurrent-limit <CONCURRENT_LIMIT>
          Server Enforces a limit on the concurrent number of requests the underlying [default: 1024]
      --timeout <TIMEOUT>
          Server/Client timeout (seconds) [default: 360]
      --connect-timeout <CONNECT_TIMEOUT>
          Server/Client connect timeout (seconds) [default: 5]
      --tcp-keepalive <TCP_KEEPALIVE>
          Server/Client TCP keepalive (seconds) [default: 60]
  -H, --no-keepalive
          No TCP keepalive (Client) [env: NO_TCP_KEEPALIVE=]
      --pool-idle-timeout <POOL_IDLE_TIMEOUT>
          Keep the client alive on an idle socket with an optional timeout set [default: 90]
  -x, --proxies <PROXIES>
          Client proxy, support multiple proxy, use ',' to separate, Format: proto|type
          Proto: all/api/auth/arkose, default: all
          Type: interface/proxy/ipv6 subnet，proxy type only support: socks5/http/https
          e.g. all|socks5://192.168.1.1:1080, api|10.0.0.1, auth|2001:db8::/32, http://192.168.1.1:1081 [env: PROXIES=]
      --enable-direct
          Enable direct connection [env: ENABLE_DIRECT=]
  -I, --impersonate-uas <IMPERSONATE_UAS>
          Impersonate User-Agent, separate multiple ones with "," [env: IMPERSONATE_UA=]
      --cookie-store
          Enabled Cookie Store [env: COOKIE_STORE=]
      --fastest-dns
          Use fastest DNS resolver [env: FASTEST_DNS=]
      --tls-cert <TLS_CERT>
          TLS certificate file path [env: TLS_CERT=]
      --tls-key <TLS_KEY>
          TLS private key file path (EC/PKCS8/RSA) [env: TLS_KEY=]
      --cf-site-key <CF_SITE_KEY>
          Cloudflare turnstile captcha site key [env: CF_SECRET_KEY=]
      --cf-secret-key <CF_SECRET_KEY>
          Cloudflare turnstile captcha secret key [env: CF_SITE_KEY=]
  -A, --auth-key <AUTH_KEY>
          Login/Arkose/HAR Authentication Key [env: AUTH_KEY=]
  -P, --preauth-endpoint <PREAUTH_ENDPOINT>
          PreAuth cookie endpoint by Login [env: PREAUTH_ENDPOINT=]
      --enable-webui
          Enable WebUI [env: ENABLE_WEBUI=]
  -F, --enable-file-proxy
          Enable file endpoint proxy [env: ENABLE_FILE_PROXY=]
  -G, --enable-arkose-proxy
          Enable arkose token endpoint proxy [env: ENABLE_ARKOSE_PROXY=]
  -W, --visitor-email-whitelist <VISITOR_EMAIL_WHITELIST>
          Visitor email whitelist [env: VISITOR_EMAIL_WHITELIST=]
      --arkose-endpoint <ARKOSE_ENDPOINT>
          Arkose endpoint, e.g. https://client-api.arkoselabs.com
  -E, --arkose-gpt3-experiment
          Enable Arkose GPT-3.5 experiment
  -S, --arkose-gpt3-experiment-solver
          Enable Arkose GPT-3.5 experiment solver
      --arkose-har-dir <ARKOSE_HAR_DIR>
          About the browser HAR directory path requested by ArkoseLabs
  -s, --arkose-solver <ARKOSE_SOLVER>
          About ArkoseLabs solver platform [default: fcsrv]
  -k, --arkose-solver-key <ARKOSE_SOLVER_KEY>
          About the solver client key by ArkoseLabs
      --arkose-solver-endpoint <ARKOSE_SOLVER_ENDPOINT>
          About the solver client endpoint by ArkoseLabs
      --arkose-solver-limit <ARKOSE_SOLVER_LIMIT>
          About the solver submit multiple image limit by ArkoseLabs [default: 1]
      --arkose-solver-tguess-endpoint <ARKOSE_SOLVER_TGUESS_ENDPOINT>
          About the solver tguess endpoint by ArkoseLabs
      --arkose-solver-image-dir <ARKOSE_SOLVER_IMAGE_DIR>
          About the solver image store directory by ArkoseLabs
  -T, --tb-enable
          Enable token bucket flow limitation
      --tb-strategy <TB_STRATEGY>
          Token bucket store strategy (mem/redb) [default: mem]
      --tb-capacity <TB_CAPACITY>
          Token bucket capacity [default: 60]
      --tb-fill-rate <TB_FILL_RATE>
          Token bucket fill rate [default: 1]
      --tb-expired <TB_EXPIRED>
          Token bucket expired (seconds) [default: 86400]
  -h, --help
          Print help
```
