# YSP Live

央视频（YSP）直播 / 回看解析脚本，供 [mytv](https://github.com/mytv-android/mytv)（mytv-android）等支持 NanoTV 脚本声明的宿主使用。

- 来源：基于 YSP v9.5 Python 脚本（Gary's Club）改写为 JS
- 版本：v20261201（文件 `ysp-20261220.js`）
- 能力：直播（liveinfo / BK 时移窗口）、回看（bkliveinfo）、设备投屏协议、JCE 频道目录

## 订阅地址

推荐（走镜像，国内网络无需代理）：

```
https://ghproxy.net/https://raw.githubusercontent.com/shitou6s/ysp-live/main/ysp-20261220.js
```

官方源（需能直连 GitHub，或自备代理）：

```
https://raw.githubusercontent.com/shitou6s/ysp-live/main/ysp-20261220.js
```

## 使用方法

1. 打开 mytv App → 设置 → 脚本 / 订阅管理（不同版本入口名称略有差异）。
2. 新增订阅，粘贴上面的**订阅地址**，保存。
3. 返回频道列表刷新，出现「央视频」频道分组即成功；点开即可看直播，有节目单的频道支持回看。
4. 节目单（EPG）由脚本声明的外部 XMLTV 源提供，首次加载可能稍慢，属正常现象。

## 更新脚本

- 脚本有新版本时**同名覆盖** `ysp-20261220.js` 后推送，订阅地址保持不变。
- 电视端在订阅管理里执行「更新 / 刷新」，或重启 App 重新拉取即可。
- 镜像站为第三方公共服务，偶发限流或缓存延迟（几分钟内自动刷新）；若长期拉不到，可换其他镜像前缀或临时改用官方源地址。

## 免责声明

本脚本仅供学习研究、功能验证与测试，请勿用于其他用途；频道与播放地址来自第三方服务，请在取得必要授权并遵守第三方服务规则的前提下使用。原脚本及相关第三方内容的权利归各自权利人所有。
