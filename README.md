# QX-ZDY ｜ Quantumult X 自定义分流

个人自用的补充规则仓库，配合 [legendary-parakeet](https://github.com/lllllllay/legendary-parakeet) 的 `lt.conf` 使用。

## 用法

在 `lt.conf` 的 `[filter_remote]` 里**作为最后一条**引用：

```
https://raw.githubusercontent.com/lllllllay/QX-ZDY/main/custom.list, tag=自定义分流, img-url=https://github.com/Koolson/Qure/raw/master/IconSet/mini/Airport.png, update-interval=172800, opt-parser=true, enabled=true
```

## 内容（107 条）

| 分类 | 覆盖 |
|---|---|
| 腾讯/微信 | qq.com、tencent.com、gtimg.cn、qpic.cn、tencent-cloud.net、qqmail、tenpay、酷狗、酷我 |
| 阿里/蚂蚁 | taobao、tmall、alipay、alicdn、aliyun、dingtalk、alibabachengdun、高德、飞猪、饿了么、优酷、UC |
| 字节 | douyin、snssdk、toutiao、ixigua、feishu、volces、xiaohongshu |
| 百度 / 电商 / 本地生活 / 出行 | baidu、jd、pinduoduo、meituan、58、贝壳、携程、12306 |
| 手机 / 内容 / 办公 / 政务 / 运营商 / 银行 | 小米、华为、网易、微博、知乎、B站除外、WPS、gov.cn、三大运营商、银联与五家银行 |

另含：`langge.uk` 直连、`hanime1.me` 走节点、`stats.jpush.cn` 与 `beats.be.mi.com` 直连。

## 为什么用 host-suffix

广告库（Cats-Team AdRules，21.6 万条）**全部是 `host-suffix ... reject`，且没有任何父域级拉黑**。QX 开启「分流匹配优化」时按类型优先级匹配（`host > host-suffix > host-keyword > geoip = ip-cidr`），同类型内按规则顺序。

所以：

- 本列表的 `host-suffix, xxx, direct` 对**库中未列出的子域**全部生效（这正是补齐长尾的目的）
- 库中已列出的广告/统计子域**仍走 reject**，广告拦截不受影响
- 若某个域名必须压过库里的 reject（例如 `appcfg.v.qq.com` 拦了会导致 App 异常），只能改用 `host, 精确域名, direct` 并写进 `lt.conf` 的 `[filter_local]`

## 维护提示

- 新增域名直接在本文件加一行，提交后手机端「长按风车 → 🔁」更新资源即可
- 不要在这里加 `bilibili.com`（走独立的「哔哩哔哩」分组）
