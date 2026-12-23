### 一、Sing-box精装桶一键五协议共存脚本（VPS专用）

### 注：本项目分享订阅节点都为本地化生成，不使用节点转换、订阅器等第三方外链引用，无需担心节点订阅被外链作者查看

### 一、Sing-box精装桶小白专享一键五协议共存脚本（VPS专用）

* 支持人气最高的五大协议：Vless-reality-vision、Vmess-ws(tls)/Argo、Hysteria-2、Tuic-v5、Anytls

* 支持纯IPV6、纯IPV4、双栈VPS，支持amd与arm架构，支持alpine系统，推荐使用最新的Ubuntu系统

* 小白简单模式：无需域名证书，回车三次就安装完成，复制、扫描你要的节点配置

### VPS专用一键脚本如下：快捷方式：```sb```

```
bash <(wget -qO- https://raw.githubusercontent.com/gamefab-cn/sing-box-gf/main/sb.sh)
```
或者
```
bash <(curl -Ls https://raw.githubusercontent.com/gamefab-cn/sing-box-gf/main/sb.sh)
```

一键快捷命令现实本地IP订阅：```printf '3\n8\n1\n订阅密码' | sb```

一键快捷命令现实Argo临时隧道：```printf '3\n3\n1\n1' | sb```

一键快捷命令现实Argo固定隧道：```printf '3\n3\n2\n1\n固定密钥\n固定域名' | sb```

一键快捷命令现实域名分流：```printf '5\n2\n1\n后缀域名1 后缀域名2' | sb```

协议管理快捷命令：

```
# 查看已启用协议
sb protocol list

# 删除指定协议
sb protocol delete vless
sb protocol delete vmess
sb protocol delete hy2
sb protocol delete tuic
sb protocol delete anytls

# 编辑指定协议的端口
sb protocol edit vless port 8443
sb protocol edit vmess --port=8443

# 编辑UUID/密码、Vmess Path、Vless伪装域名
sb protocol edit vless uuid 你的UUID
sb protocol edit vmess path /你的路径
sb protocol edit vless domain apple.com
sb protocol edit hy2 password 你的密码
```


-----------------------------------------------------

### 二、Serv00/Hostuno一键三协议共存脚本（Serv00/Hostuno专用）：

```
bash <(curl -Ls https://raw.githubusercontent.com/gamefab-cn/sing-box-gf/main/serv00.sh)
```

-----------------------------------------------------

