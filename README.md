# luci-app-vnt2

项目地址：https://github.com/vnt-dev/vnt

非专业，编写自用，保留1版操作方式

新版OpenWrt的APK包管理器安装后编译的APK包，由于签名证书不一致了，可能需要使用跳过证书验证的命令才能安装
```
apk add --allow-untrusted luci-app-vnt.apk
```
