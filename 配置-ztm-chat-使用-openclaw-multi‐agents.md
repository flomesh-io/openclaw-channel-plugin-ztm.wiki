在 openclaw 中使用多个agent，可以带来诸多好处：
* 减少 prompt 复杂度
* 提升稳定性
* 提升回答质量
* 避免一个 agent 做所有事导致 hallucination
* 降低token消耗

并且不同的agent可能需要使用不同的LLM，比如我用来执行基本操作的就是本地 ollama qwen 32B模型；编程、图片、视频，都有专用的LLM。

这个文档记录了在 openclaw 中如何使用 多 agent，以及如何为每个agent配置不同的 ztm-chat channel binding，也就是在ztm-chat里边，每个不同的对话，对应了 openclaw 中不同的 agent。

相比于其他的 chat channel，比如 telegram bot，ztm-chat采用纯私有化部署，支持无限量的 bot，每个bot 没有限速，没有内容过滤等公开 chat service所带来的开销。采用ztm-chat 和多个 openclaw agent 对话，具有更灵活、更安全、成本低、效率高等诸多优点。

如下是配置的过程记录：
1. 安装openclaw
~~~
curl -fsSL https://openclaw.ai/install.sh | bash
~~~

2. 配置一个LLM（我用的是本地 ollama 的 qwen2.5:32B)
~~~
openclaw configure
~~~

3. 在 openclaw 里添加一个 agent
~~~
openclaw agents add demo-agent  --workspace ~/.openclaw/workspace-demo  --model ollama/qwen2.5:32b
~~~

**Tip** :也可以直接在 chat里说“帮我创建一个名字是 demo-agent 的agent，使用ollama:qwen2.5:32B的LLM” 

然后看下有几个agent:
~~~
openclaw agents list
~~~

比如我这里的输出是这样的：
~~~
caishu@MacBook-Pro ztmdb % openclaw agents list

🦞 OpenClaw 2026.2.21-2 (35a57bc) — We ship features faster than Apple ships calculator updates.

Agents:
- main (default)
  Workspace: ~/.openclaw/workspace
  Agent dir: ~/.openclaw/agents/main/agent
  Model: ollama/qwen2.5:32b
  Routing rules: 1
  Routing: default (no explicit rules)
- video-agent
  Identity: 🎬 Video Agent (IDENTITY.md)
  Workspace: ~/.openclaw/workspace/video-agent
  Agent dir: ~/.openclaw/agents/video-agent/agent
  Model: ollama/qwen2.5:32b
  Routing rules: 1
Routing rules map channel/account/peer to an agent. Use --bindings for full rules.
Channel status reflects local config/creds. For live health: openclaw channels status --probe.
~~~

4. 安装和运行 ztm

4.1 首先我们使用brew 安装ztm:
~~~
brew install flomesh-io/ztm/ztm
~~~

**Tip** :也可以在github的release 页面下载 ztm 安装文件：https://github.com/flomesh-io/ztm/releases/tag/v2.0.0 **

安装后确认一下 ztm 版本：
~~~
caishu@MacBook-Pro ~ % ztm version
ZTM:
  Edition: Community
  Tag    : v2.0.0
  Commit : d34b3bf0bc34b27fb68d028476f5d192caca13e1
  Date   : Fri, 13 Feb 2026 09:41:21 +0800
Pipy:
  Tag    : 2.0.0-alpha.4
  Commit : f57b471a635cc02caaa9676fe73201cb3dc60c91
  Date   : Tue, 6 Jan 2026 21:33:02 +0800
~~~

4.2 启动3个ztm agent，分别使用端口 7777、7778、7779。其中7777端口的 ztm agent 用于我自己聊天（在浏览器里），另外两个分别对应 openclaw 的两个 agent

~~~
ztm run agent -l 0.0.0.0:7777 -d ~/ztmdb
~~~

~~~
ztm run agent -l 0.0.0.0:7778 -d ~/ztmdb2
~~~

~~~
ztm run agent -l 0.0.0.0:7779 -d ~/ztmdb3
~~~

**Tip** :ztm agent运行在本地，openclaw的chat channel plugin通过 本地 REST 接口和 ztm agent 交互，完成 chat 消息的收发

4.3 在 ztm agent(端口7777) 上创建用户

在这个例子里，我们使用 ztm 的测试服务器，用户可以使用 `ztm try openclaw` 命令在测试服务器上注册用户。在实际中，用户需要自己部署服务器，运行“完全自主掌握”的 ztm 网络。

~~~
ZTM_AGENT=127.0.0.1:7777 ztm try openclaw  --mesh-name openclaw-mesh --user-name caiair --ep-name caibook --pass-key 123456
~~~

**Tip** :这里的 `--pass-key` 是第一次使用 `ztm try openclaw` 时候创建的，第一次创建时候需要记住这个 passkey。后续为同一个用户的不同设备（ep=End Point）注册时需要提供正确的passkey

加入ztm 测试服务器后，可以用如下命令来查看当前的状态：
~~~
ZTM_AGENT=127.0.0.1:7777 ztm get mesh
ZTM_AGENT=127.0.0.1:7777 ztm get hub
ZTM_AGENT=127.0.0.1:7777 ztm get ep
~~~

**Tip** :我们并不需要为另外的两个 ztm agent (端口7778和7779)运行这个注册程序，openclaw ztm-chat channel plugin 会自动完成注册工作

5. 安装 openclaw ztm-chat channel plugin

安装参考这个文档：https://github.com/flomesh-io/openclaw-channel-plugin-ztm 。 简单的过程分成如下几个步骤：

5.1 获取plugin

~~~
git clone https://github.com/flomesh-io/openclaw-channel-plugin-ztm.git
cd openclaw-channel-plugin-ztm
npm install
~~~

5.2 安装plugin

~~~
openclaw plugins install -l .
openclaw gateway restart
~~~

5.3 运行 ztm-chat-wizard

~~~
openclaw ztm-chat-wizard
~~~

**Tip** :在填写 'ZTM Agent URL' 的时候，需要使用 'http://localhost:7778'，而不是默认的 'http://localhost:7777'

保存好配置之后，手动编辑 ~/.openclaw/openclaw.json，其中的 channels 部分看起来是这样的（注意有两个 accounts）:
~~~json
  "channels": {
    "ztm-chat": {
      "accounts": {
        "openclaw-bot-caibook1": {
          "agentUrl": "http://localhost:7778",
          "permitSource": "server",
          "permitUrl": "https://ztm-portal.flomesh.io:7779/permit",
          "meshName": "openclaw-mesh",
          "username": "openclaw-bot-caibook1",
          "enableGroups": true,
          "dmPolicy": "pairing",
          "groupPolicy": "open",
          "requireMention": true
        },
        "openclaw-bot-caibook2": {
          "agentUrl": "http://localhost:7779",
          "permitSource": "server",
          "permitUrl": "https://ztm-portal.flomesh.io:7779/permit",
          "meshName": "openclaw-mesh",
          "username": "openclaw-bot-caibook2",
          "enableGroups": true,
          "dmPolicy": "pairing",
          "groupPolicy": "open",
          "requireMention": true
        }
      }
    }
  },
~~~

编辑后保存，然后重启 openclaw gateway:
~~~
openclaw gateway restart
~~~

**Tip** :重启 gateway 以后，openclaw 会自动为两个 chat bots 完成 ztm 的注册和连接。可以用如下的办法验证注册和连接是否正确完成：
~~~
ZTM_AGENT=127.0.0.1:7778 ztm get ep
ZTM_AGENT=127.0.0.1:7779 ztm get ep
~~~

我这里看到的结果是这样的，可以作为参考：
~~~
caishu@MacBook-Pro ztmdb % ZTM_AGENT=127.0.0.1:7778 ztm get ep                                             
NAME                              USER                       IP               PORT   STATUS   PING   ID                                    EDITION     VERSION         LABELS  
openclaw-bot-2-ep                 openclaw-bot-25519         219.78.251.142   6945   Online   427ms  56f2e123-1676-4df1-9d58-1564cb5d3397  Community   v2.0.0                  
openclaw-bot-1-ep                 openclaw-bot-13558         219.78.251.142   4863   Online   428ms  efb7b967-efde-4b8b-8696-15006f2842c5  Community   v2.0.0                  
openclaw-bot-caibook1-ep (local)  openclaw-bot-caibook15692  175.162.1.209    55767  Online   148ms  ec775e04-88f1-490a-aa46-68be469c6dd2  n/a         n/a                     
openclaw-bot-kevein-ep            openclaw-bot-kevein        111.197.39.53    29464  Online   159ms  ce42e869-14d9-4781-86f3-6c7e43d4487e  Enterprise  v1.0.4-rc4              
ttt                               ttt                        219.78.251.142   17701  Online   399ms  3fdc1eee-7249-4a71-a9a3-b2b01f8c0869  Community   n/a                     
openclaw-bot-caibook2-ep          openclaw-bot-caibook23172  175.162.1.209    9833   Online   262ms  3de0b635-a459-49b2-9bde-9789911fc5f1  n/a         n/a                     
caiair-macbook8056                caiair                     175.162.1.209    57164  Online   148ms  216e7af4-5a82-4748-9aff-1fedcaa04800  n/a         n/a                     
ubuntu-sg                         caiair                     43.156.0.122     49060  Online   186ms  978efb1f-3e22-4530-9f6b-a4902ca99ee0  Community   v1.0.4-rc4              
megatron                          kevein                     123.117.178.218  4850   Online   262ms  cd1c4df9-3897-4255-94fc-b55dd314d77b  Enterprise  v1.0.0-pro-rc3          
cai-mini                          cai-mini                   123.117.178.218  4856   Online   263ms  df31119e-f7ff-40c2-8775-f2d852904967  Community   v1.0.4-rc4              
root-us                           root                       3.101.69.231     50214  Online   n/a    df0c2f25-552e-475c-95a4-1dd157c05af4  Enterprise  v2.0.0                  
root                              root                       13.231.143.109   42886  Online   n/a    b59afd2d-8648-4d7e-af09-b02813e7fc09  Enterprise  v2.0.0                  
liuyang3                          liuyang3                   112.46.215.77    48375  Offline  n/a    83a65bc0-193e-4960-98fd-3f282e493cc6  Enterprise  v1.0.4           
~~~

6. 使用 ztm chat

使用 ztm chat 非常简单，在浏览器中访问 http://localhost:7777/#/mesh/chat 就可以。点右上角的 '+' ，然后选择对应的 openclaw bot 开始聊天。注意openclaw bot 的名字可能是像这样 'openclaw-bot-caibook15692'，其中最后的4个数字是 ztm 测试环境自动生成的。当我们第一次向 openclaw bot 发送信息后，会看不到任何回复，这是因为 在 plugin 中我们配置了需要手动 pairing approve，类似这样：

~~~
openclaw pairing list ztm-chat
openclaw pairing approve ztm-chat 8R5DUVZY
~~~

当pairing approve 成功后，需要进一步使用 openclaw agent bind 命令来绑定 ztm chat channel 和 openclaw agent。事实上，我是在 openclaw web ui 的 chat 里用自然语言完成这个操作的，我 chat 的内容是“帮我把openclaw-bot-caibook15692 和 video-agent bind 在一起”，成功后，可以用这个命令来检查结果：
~~~
caishu@MacBook-Pro ~ % openclaw agents list --bindings

🦞 OpenClaw 2026.2.21-2 (35a57bc) — Chat APIs that don't require a Senate hearing.

Agents:
- main (default)
  Workspace: ~/.openclaw/workspace
  Agent dir: ~/.openclaw/agents/main/agent
  Model: ollama/qwen2.5:32b
  Routing rules: 1
  Routing: default (no explicit rules)
  Routing rules:
    - ztm-chat accountId=openclaw-bot-caibook1
- video-agent
  Identity: 🎬 Video Agent (IDENTITY.md)
  Workspace: ~/.openclaw/workspace/video-agent
  Agent dir: ~/.openclaw/agents/video-agent/agent
  Model: ollama/qwen2.5:32b
  Routing rules: 1
  Routing rules:
    - ztm-chat accountId=openclaw-bot-caibook2
Routing rules map channel/account/peer to an agent. Use --bindings for full rules.
Channel status reflects local config/creds. For live health: openclaw channels status --probe.
~~~

除了使用 openclaw 命令来确认 binding 成功，还可以在 ztm chat 窗口里直接问 bot "你是哪个agent"，chat bot 的回复类似“我是 main agent 🎯”，cheers~