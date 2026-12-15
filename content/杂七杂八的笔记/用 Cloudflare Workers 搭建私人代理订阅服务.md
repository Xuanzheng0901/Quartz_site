---
date: 2026-12-15
tags:
  - 网络
  - 代理
  - Cloudflare
  - Workers
---
> [!info] 需要强调的是
> 本文由codex蒸馏本人笔记生成, codex学习的语言风格不代表本人真实的语言风格, 不能仅凭一篇笔记确定我的笔记习惯

接着上篇[[杂七杂八的笔记/在 GCP 免费层搭建 sing-box 双协议服务器]]继续薅cloudflare的羊毛。

之前给自己搭好节点, 让codex生成个二维码, 拿小火箭扫一下就可以用了。

然后把gcp的网络层级从Premium改成了Standard, 公网IP也跟着换了, 于是又要改一遍电脑上的配置, 再给手机扫一遍码。

这时候我就想, 平时买的机场动辄几十上百个节点, 也没见哪个机场给我发一百个二维码让我挨个扫的。能不能自己也弄个订阅链接?

## 订阅链接里有什么?

拿小火箭举例, 把之前生成二维码用的分享链接一行写一个, 然后把这一堆字符串做一次Base64编码, 放到一个能通过https访问的地址上, 这个地址就可以拿来订阅了。

那Clash Verge怎么办? 之前在vps上生成节点的时候顺带生成了一份`mihomo.yaml`, 把这个文件的内容返回给它就行了。

所以只要看一下来请求的客户端的User-Agent, 就可以给电脑和手机用同一个订阅链接了。刚好cf有免费的Workers可以用。

前置条件: cf账号、一个托管在cf上的域名、之前在vps上生成的`mihomo.yaml`和`nodes.txt`

我这里aws新加坡和gcp俄勒冈各有一台vps, 每台上跑了hy2和VLESS + Reality, 一共4个节点。平时挂代理的时候电脑和手机直接连vps, 只有更新订阅和vps上报流量的时候会用到Worker。

```mermaid
flowchart LR
    C[Clash Verge / Shadowrocket] -->|更新订阅| W[Cloudflare Worker]
    W -->|读取流量和最近 IP| K[(Workers KV)]
    G[GCP VPS] -->|每小时上报| W
    G -->|每两分钟检查 IP| D[Cloudflare DNS]
    W -->|上报地址过期时查询| D
    C -->|TCP 或 UDP 443| G
    C -->|TCP 或 UDP 443| A[AWS VPS]
```

## 先给gcp做个ddns 

 > 如果没有自己的域名可以去cloudns等服务商领个免费的, 或者跳过这一步

既然gcp分配的是临时公网IP, 那下次IP换了我怎么知道该往哪ssh?

进入cf控制台, 选择自己的域名, 在DNS-记录里添加一条A记录, 名称填`gcp-vps`, IPv4地址填gcp的公网IP, TTL设为2分钟。

> 注意把旁边那个橙色的云点灰, 选择仅DNS。后面给Worker用的`sub.example.com`和这里给vps用的`gcp-vps.example.com`分开。

在vps上执行`ip a`看到的是内网IP, 好在gcp有提供查询自己公网IP的接口, 在vps上执行下面这条命令就可以拿到。

```bash
curl --noproxy '*' -fsS -H 'Metadata-Flavor: Google' \
  http://169.254.169.254/computeMetadata/v1/instance/network-interfaces/0/access-configs/0/external-ip
```

然后在cf里创建一个API Token, 权限给区域-DNS-编辑, 区域资源选自己的域名即可。记一下域名概述页面的区域ID, 后面调接口要用。

我这里让codex写了个脚本放在`/usr/local/bin/gcp-ddns`, 用`gcp-ddns.timer`开机后跑一次, 之后每两分钟查一次公网IP。token放在`/etc/gcp-ddns/token`, 属主设为root, 权限600, 在systemd里用`LoadCredential=token:/etc/gcp-ddns/token`读出来。

每次用`GET /zones/{zone_id}/dns_records?name=gcp-vps.example.com`查一下cf上的记录, 和拿到的公网IP对比一下。有变化再PATCH, 顺带检查一下TTL和`proxied: false`这两个配置。没有记录就POST新建一条, 所以前面那条A记录也可以让脚本自己建。

如果没拿到公网IPv4, 或者同名的A记录有好几条, 又或者有冲突的AAAA、CNAME记录, 就报错退出。

## 创建Worker

进入cf控制台, 找到Workers & Pages, 创建一个Worker, 我这里取名叫`personal-vps-sub`。

另外我还想在订阅里看一下gcp每个月的流量用了多少, 所以又去Workers KV里建了一个同名的命名空间。回到刚刚创建的Worker, 点击Bindings, 添加一个KV绑定, 选择刚刚建的命名空间, 变量名填`USAGE`。这样在js里就可以通过`env.USAGE`读写这个KV了。

节点的配置放在Settings里的Variables and Secrets, 添加一个类型为Secret的变量, 名字填`CONFIG`, 值填下面这一段json。这里拿gcp的VLESS节点举例, 其余几个照着往`nodes`里加即可。

```json
{
  "tokens": {"s": "<ALL_TOKEN>", "aws": "<AWS_TOKEN>", "gcp": "<GCP_TOKEN>"},
  "report": {"gcp": "<GCP_REPORT_TOKEN>", "aws": "<AWS_REPORT_TOKEN>"},
  "nodes": [
    {
      "id": "gcp",
      "proxy": {
        "name": "GCP-US-West-VLESS-Reality", "type": "vless",
        "server": "gcp-vps.example.com", "port": 443,
        "uuid": "<UUID>", "udp": true, "tls": true,
        "flow": "xtls-rprx-vision", "servername": "www.microsoft.com",
        "client-fingerprint": "chrome",
        "reality-opts": {"public-key": "<PUBLIC_KEY>", "short-id": "<SHORT_ID>"}
      },
      "uri": "vless://<UUID>@gcp-vps.example.com:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.microsoft.com&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp"
    }
  ]
}
```

看着一大堆, 实际上`proxy`就是从`mihomo.yaml`的`proxies`里复制出来的一项, `uri`就是`nodes.txt`里对应的那一行, 把末尾的`#节点名`删掉, 后面要往名字上加剩余流量。我这里直接让部署脚本读这两个文件, 对一下数量、协议和主机地址再配对。

hy2要把`password`、`obfs: salamander`、`obfs-password`、`sni`、`fingerprint`和`alpn: [h3]`一起带上。前一篇用的自签证书, sni填的是`vps-proxy`, 分享链接里用`pinSHA256`固定证书指纹, 导入后看一下客户端有没有保留这个指纹。链接里的参数值记得做URL编码。

`tokens`里的三个值分别用在下面三个订阅链接里, `report`里的给vps上报流量用。每个值单独跑一次`python -c "import secrets; print(secrets.token_urlsafe(32))"`生成。

> 注意订阅链接给别人就相当于把这几个节点的密码都给别人了, Base64随便找个工具就能解出来。链接泄露了除了换订阅token, 已经发出去的节点密码、UUID也要换。Reality私钥留在vps上, 这里只填公钥。实际用的配置、二维码和部署脚本里的密钥别一起传到笔记仓库里。

## 怎么让电脑和手机用同一个链接?

我给自己留了三个链接, 方便单独测某一台vps。

| 订阅地址 | 能拿到的节点 |
| --- | --- |
| `https://sub.example.com/s/<ALL_TOKEN>` | 全部4个 |
| `https://sub.example.com/aws/<AWS_TOKEN>` | 新加坡的2个 |
| `https://sub.example.com/gcp/<GCP_TOKEN>` | 俄勒冈的2个, 可以看总流量和已用流量 |

Worker收到GET或HEAD请求后先看一下域名、https和路径里的token, token不对直接返回404。按路径挑出对应的节点, 更新一下IP和节点名, 然后根据User-Agent决定返回哪种格式。如果识别错了也可以直接在链接后面加`?format=clash`或者`?format=base64`。

下面截取生成订阅的部分简化了一下。

```js
function render(nodes, clash) {
  if (!clash) {
    const lines = nodes.map(n => n.uri + "#" + encodeURIComponent(n.proxy.name))
    return btoa(lines.join("\n"))
  }
  const group = {name: "VPS", type: "select", proxies: nodes.map(n => n.proxy.name)}
  return [
    "mixed-port: 7890", "allow-lan: false", "mode: rule", "proxies:",
    ...nodes.map(n => "  - " + JSON.stringify(n.proxy)),
    "proxy-groups:", "  - " + JSON.stringify(group),
    "rules:", "  - GEOIP,CN,DIRECT", "  - MATCH,VPS", ""
  ].join("\n")
}
```

这里偷了个懒, yaml支持行内写json, 所以每个节点直接`JSON.stringify`一下就行了。另外给节点改完名记得把策略组里的名字也改了, 否则Clash会找不到这个节点。

响应头加上`Cache-Control: private, no-store`和`Vary: User-Agent`, 再加个`Profile-Update-Interval: 6`建议客户端每6小时更新一次订阅。

把完整的`worker.mjs`作为ES Module部署, 进入Settings-Domains & Routes, 添加自定义域名`sub.example.com`。我这里把workers.dev和预览地址也关了。

我实际是用[cf的API](https://developers.cloudflare.com/api/workers/legacy/scripts/methods/update/)部署的, 给部署用的token开了账号下的Workers Scripts编辑、Workers KV Storage编辑和对应区域的Zone读取权限。先查找或创建KV, 把命名空间ID和上面的配置分别作为`kv_namespace`和`secret_text`写进绑定, 然后用multipart一起上传metadata和js文件, 最后[绑定自定义域名](https://developers.cloudflare.com/api/workers/domains/methods/update/)。

Clash Verge进入订阅, 粘贴链接导入即可。小火箭点右上角的加号, 类型选Subscribe, 把同一个链接粘进去。这里小火箭只检查了返回的分享链接, 还没在手机上实际导入测试。

> 测完可以把临时部署用的token删了, 下次更新Worker再申请。前面给ddns的那个还得留着。

## 为什么换了个订阅QQ就登不上了?

本地配置能登, 换成订阅就登不上, 两边用的都是aws的hy2, 连分流规则都是一样的。我一开始还以为是把QQ的流量也给代理了, 翻了一下日志, `sz7.tencent.com:8000`明明已经匹配到了DIRECT, 后面却跟了句`can't resolve ip: context deadline exceeded`。

原来之前为了让节点域名绕开Fake-IP, 在订阅里写死了cf和google的DoH。在我电脑上直连1.1.1.1和8.8.8.8的TCP 443都会超时, 换成腾讯和阿里的DoH就能解析出来了。

既然已经用上了cf的Worker, 干脆就把解析这一步也放到了Worker里, 直接把IP填进`server`和分享链接里, sni和证书指纹照旧。然后把订阅里的整个`dns`字段删了, 直接用Clash Verge自己的dns配置。订阅里只留了上面两条基础规则, 国内外分流用本机的全局扩展脚本补上。

gcp上报流量的时候顺便把公网IP也带上, 70分钟内上报过就直接用这个IP, 超时了再用cf的DoH查前面ddns更新的A记录。还查不到就用KV里上次记下来的`gcp:last-ip`, 都没有才返回503。

这样做有个问题, 刚换IP的时候有可能ddns已经更新了, Worker还在用上次上报的IP。等Worker拿到新IP后还要在客户端更新一下订阅。

## 怎么在节点名上显示剩余流量?

gcp这两个节点用的是同一台vps, 平时两个协议换着用, 分开统计还得再加起来, 干脆直接读一下网卡的出站流量。

gcp上用`vps-usage.timer`每10秒执行一次`/usr/local/bin/vps-usage gcp`, 读一下`/sys/class/net/ens4/statistics/tx_bytes`, 减掉上次读到的值就是这10秒发出去的字节数。累加的结果存在`/var/lib/vps-usage/state.json`里。通过boot ID判断有没有重启过, 重启或者计数器回绕就从新的读数接着算。

我给自己设了195GiB的上限, 按`America/Los_Angeles`的时间换月。到了上限就创建`/var/lib/vps-usage/paused`并停掉sing-box, 顺带在systemd里加了个`ConditionPathExists=!/var/lib/vps-usage/paused`, 防止重启又把服务拉起来。下个月只恢复因为流量用完停掉的服务, ssh和ddns照常用。

> 这个数是我自己拿网卡统计的, 同一个结算账号下其他项目用的流量这里也看不到。具体花没花钱还得看gcp的账单。

vps带上独立的Bearer token往`/usage`发一个POST请求, 把月份、累计出站字节数和公网IP传过去。Worker检查一下月份和流量值(非负整数), 写入KV里的`gcp:YYYY-MM`, 保留40天, 成功返回204。上报的IP还得是公网IPv4并且和cf看到的请求来源一致。

更新订阅的时候用`max(0, 195 - tx / 1024³)`算一下还剩多少GiB, 两个gcp节点名后面加上同一个数。超过125分钟没收到上报就显示"剩余流量待更新"。

如果单独订阅gcp, 还可以在响应头里加上这么一行。假设这个月已经用了1GiB, 换算成字节填进去。

```http
Subscription-Userinfo: upload=0; download=1073741824; total=209379655680
```

这里网卡发出去的流量统一算在`download`里。全部节点的订阅里还混了台aws, 所以只在gcp的节点名上写剩余流量。

## 怎么我一个人用还能把cf的免费额度用掉一半?

12月15日早上5:24和8:13分别收到了cf发来的邮件, 提醒我KV操作数接近每日上限。看了一下, 活跃的Worker就这一个, 我寻思我也没一晚上更新几百次订阅啊。

翻了一下cf的统计, 12月14日(UTC)一共读了285次, 写了562次。怎么写的比读的还多?

之前让两台vps每5分钟各上报一次流量, 算一下, 一小时12次, 一天就是`2 × 12 × 24 = 576`次。再看一下[cf给的免费额度](https://developers.cloudflare.com/kv/platform/pricing/), 每天可以写1000次, 北京时间早上8点重置。一次订阅都没更新, 光两台vps自己在那报数就够给我发邮件了。

aws的流量我又没往节点名上写, 干脆把aws上报的定时器关了, 订阅照常用。gcp改成一小时上报一次, 这样一天正常写24次就够了。重启、换月和第一次达到上限的时候会提前上报, 失败了等5分钟再试。

> 每小时才往cf发一次, vps本地还是每10秒查一次流量, 流量用完了直接在本机停掉sing-box, 不用等cf。

在gcp上用下面几条命令看一下定时器、上报记录和sing-box的运行状态。一个小时内看到流量一直在涨, `sent`没变是正常的。

```bash
systemctl list-timers gcp-ddns.timer vps-usage.timer
sudo journalctl -u gcp-ddns -u vps-usage -n 20 --no-pager
sudo cat /var/lib/vps-usage/state.json
systemctl status sing-box-proxy --no-pager
```

## 笔记关联

- [[杂七杂八的笔记/在 GCP 免费层搭建 sing-box 双协议服务器]]
- [[杂七杂八的笔记/代理运行时序|代理运行时序]]
- [Workers Secrets](https://developers.cloudflare.com/workers/configuration/secrets/) · [KV 绑定](https://developers.cloudflare.com/kv/concepts/kv-bindings/) · [Workers 自定义域名](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
