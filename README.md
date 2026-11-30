# QX-ZDY

自用的 Quantumult X 分流补充列表。

## custom.list

规则行自带 policy（direct / reject / 策略组名），引用时**不要**再设 `force-policy`。

### 在配置里引用

写在 `[filter_remote]` 段：

```
https://raw.githubusercontent.com/lllllllay/QX-ZDY/main/custom.list, tag=自定义分流, update-interval=172800, opt-parser=true, enabled=true
```

### 规则说明

- `qq.com` / `tencent.com` / `gtimg.cn` / `qpic.cn` / `baidu.com` / `51.la` 全域直连：这些国内服务的子域名经常解析到境外 CDN，命中不了 GEOIP CN，否则会落到 FINAL 走节点
- `langge.uk` 直连
- `hanime1.me` 走「狮城节点」策略组
- `gs-loc.apple.com` / `gs-loc-cn.apple.com` 拦截
- `sdk.beizi.biz` / `stat.youpin.mi.com` / `stats.jpush.cn` / `beats.be.mi.com` 统计上报直连
