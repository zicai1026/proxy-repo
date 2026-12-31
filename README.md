# proxy-repo

> proxy rules

# cfw

`Settings` -> `Profiles` -> `Parsers`添加以下配置

```
parsers:
  # ====== 远程配置 ======
  # 删除服务商提供的策略组和规则
  - reg: ^.*$
    remote:
      url: https://raw.githubusercontent.com/zicai1026/proxy-repo/main/clash/parser/clear.js
      cache: true
  # 建立自己的配置
  - reg: ^.*$
    remote:
      url: https://raw.githubusercontent.com/zicai1026/proxy-repo/main/clash/parser/parser-Loyalsoldier.yaml
      cache: true
```

# convert url

* 订阅转换地址    <a href="https://acl4ssr-sub.github.io/" target="_blank">https://acl4ssr-sub.github.io/</a>

* 订阅转换地址    <a href="https://sub.xeton.dev" target="_blank">https://sub.xeton.dev</a>
* 订阅转换地址    <a href="https://nexconvert.com" target="_blank">https://nexconvert.com</a>
* 订阅转换地址    <a href="https://acl4ssr.netlify.app" target="_blank">https://acl4ssr.netlify.app</a>
* 订阅转换地址    <a href="https://sub-web.wcc.best/" target="_blank">https://sub-web.wcc.best/</a>
* 远程配置(安卓-在线规则)

```
https://raw.githubusercontent.com/zicai1026/proxy-repo/main/config/convert-phone.ini
```

```
https://gitlab.com/zicai1026/proxy-repo/raw/main/config/convert-phone.ini
```

```
https://codeberg.org/zicai1026/proxy-repo/raw/branch/main/config/convert-phone.ini
```
* 远程配置(桌面-在线规则)

```
https://raw.githubusercontent.com/zicai1026/proxy-repo/main/config/convert-cfw-online.ini
```

```
https://gitlab.com/zicai1026/proxy-repo/raw/main/config/convert-cfw-online.ini
```

```
https://codeberg.org/zicai1026/proxy-repo/raw/branch/main/config/convert-cfw-online.ini
```

* 远程配置(桌面-本地规则)

```
https://raw.githubusercontent.com/zicai1026/proxy-repo/main/config/convert-cfw-ruleset.ini
```

```
https://gitlab.com/zicai1026/proxy-repo/raw/main/config/convert-cfw-ruleset.ini
```

```
https://codeberg.org/zicai1026/proxy-repo/raw/branch/main/config/convert-cfw-ruleset.ini
```