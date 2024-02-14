发送`GPT-4/GPT-3.5/创建API-Key`对话需要`Arkose Token`作为参数发送

1) 使用HAR

- 支持HAR特征池化，可同时上传多个HAR，使用轮训策略，下面是获取HAR文件的方法
  - 先登录到 `ChatGPT` 的 `GPT4` 提问界面，按下 `F12` 键，此时会打开浏览器的控制台，找到 `network` （如果你的控制台为中文，则显示为 `网络` ）并左键点击，此时会切换到浏览器的网络抓包界面
  - 在控制台打开的情况下，发送一次 `GPT-4` 会话消息，然后在抓包界面找到 `filter` （如果你的控制台为中文，则显示为 `过滤` ），输入这个地址进行过滤 `https://tcr9i.chat.openai.com/fc/gt2/public_key/35536E1E-65B4-4D96-9D97-6ADB7EFF8147`
  - 过滤出来的至少会有一条记录，随机选择一条，然后下载这个接口的HAR日志记录文件，具体操作是：右键点击这条记录，然后找到 `Save all as HAR with content` （如果你的控制台为中文，则显示为 `以 HAR 格式保存所有内容` ）
  - 使用启动参数 `--arkose-har-dir` 指定HAR目录路径使用（不指定路径则使用默认路径`~/.ninja`，可直接上传更新HAR），如果你使用docker，并且不指定目录，只需要映射`~/.ninja`工作目录，支持WebUI上传更新HAR，请求路径:`/har/upload`，可选上传身份验证参数:`--auth-key`


1) 使用 [Fcsrv](https://github.com/gngpp/fcsrv) / [YesCaptcha](https://yescaptcha.com/i/1Cc5i4) / [CapSolver](https://dashboard.capsolver.com/passport/register?inviteCode=y7CtB_a-3X6d)

- `Fcsrv` / `YesCaptcha` / `CapSolver`推荐搭配HAR使用，出验证码则调用解析器处理

平台进行验证码解析，启动参数`--arkose-solver`选择平台（默认使用`Fcsrv`），`--arkose-solver-key` 填写`Client Key`，选择自定义的提交节点URL，例如：`--arkose-solver-endpoint http://localhost:8000/task`，`Fcsrv`/`YesCaptcha`/`CapSolver`都支持，`Fcsrv`/`YesCaptcha`/`CapSolver`都支持，`Fcsrv`/`YesCaptcha`/`CapSolver`都支持，重要的事情说三遍。

目前OpenAI已经更新`登录`需要验证`Arkose Token`，解决方式同`GPT-4`，填写启动参数指定HAR文件`--arkose-auth-har-dir`。创建API-Key需要上传Platform相关的HAR特征文件，获取方式同上。

`OpenAI`取消对`GPT-3.5`进行`Arkose`验证，可以不上传HAR特征文件使用（已上传的不影响），兼容后续可能会再次开启`Arkose`验证，需要加上启动参数`--arkose-gpt3-experiment`进行开启`GPT-3.5`模型`Arkose`验证处理，WebUI不受影响。如果遇到`418 I'm a teapot`，可以开启`--arkose-gpt3-experiment`，同时需要上传`HAR`特征，如果没有`GPT-3.5`的特征，`GPT-4`的特征也可以使用，如果还不行，则尝试开启`--arkose-gpt3-experiment-solver`，可能会使用第三方平台解决验证码。

> 以上是使用`API`的前提，使用`WebUI`不需要考虑