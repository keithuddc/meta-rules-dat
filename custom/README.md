# keithuddc 自定义分流规则

本目录保存基于 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 的个人定制规则，供 OpenClash 直接以本仓库 `meta` 分支作为 Rule-Provider 源。

| 文件 | 类型 | 用途 |
| --- | --- | --- |
| `keith-direct.yaml` | `classical` / `yaml` | 手动维护的直连规则（如 `agent2api.dev`） |
| `keith-reject.yaml` | `classical` / `yaml` | 手动维护的广告与跟踪域名拦截规则 |
| `proxylite.list` | `classical` / `text` | 取自 `qichiyuhub/rule` 的代理补充清单快照 |
| `fakeip-filter.mrs` | `domain` / `mrs` | 取自 `wwqgtxx/clash-rules` 的 Fake-IP 过滤清单快照 |

OpenClash 中的对应规则：

- `keith_direct` → `RULE-SET,keith_direct,直连`
- `keith_reject` → `RULE-SET,keith_reject,REJECT`
- `proxylite` → `RULE-SET,proxylite,🚀 默认代理`
- `fakeipfilter_domain` → DNS `fake-ip-filter`

`proxylite.list` 与 `fakeip-filter.mrs` 是从上游复制到本仓库的固定版本；如需跟随上游更新，重新拉取后覆盖这两个文件即可。
