# securespace-addr

SecureSpace 的**调度服务器地址簿**。客户端不写死一个 IP：它定期拉这个仓库的 `addr.json`，按顺序试连，第一个回 `{"ok":true}` 的地址就是当前入口。板子换了 IP、隧道换了域名，只改这一个文件，客户端下次轮询就自动跟过去。

## 文件格式

```json
{
  "updated": "2026-12-31T17:40:33+08:00",
  "schema": 1,
  "note": "人读的备注，客户端可忽略",
  "endpoints": [
    { "url": "http://192.168.1.2:3000", "label": "板子·局域网", "scope": "lan" },
    { "url": "https://xxx.example.com", "label": "公网隧道", "scope": "wan" }
  ]
}
```

规则：

- `endpoints` **按优先级从上到下**排，客户依次试；把常驻的局域网地址放前面，把隧道放后面，隧道挂了也不会拖慢开局。
- 每条只需要 `url`；`label` 是给人看的，`scope` 标 `lan` / `wan`。
- `updated` 用 ISO 8601 带时区，改完记得同步改它——客户端可用它判断地址簿是否过期。
- 只放调度服务器地址，**不要放任何账号、令牌、房间口令**。

## 拉取地址

```
https://raw.githubusercontent.com/Hi1781/securespace-addr/main/addr.json
```

Gitee 镜像（如果哪天 GitHub 不好使）：把同一个 `addr.json` 放进去，用
`https://gitee.com/<空间地址>/securespace-addr/raw/master/addr.json`。

## 维护

手动改：网页上点开 `addr.json` → 铅笔图标 → 提交。
命令行：

```bash
git clone https://github.com/Hi1781/securespace-addr.git
cd securespace-addr
# 改 addr.json
git commit -am "更新入口" && git push
```

AGPL-3.0-or-later。
