# AI 对话 — 更新分发仓库

这个仓库只放安装包和版本清单，**源码在私有仓库**。

App 每次启动读取：

```
https://raw.githubusercontent.com/5unny400/my_agent_app_releases/main/version.json
```

有比当前版本新的 `versionCode` 时，聊天页顶部会弹提示，点「更新」下载、点「安装」拉起系统安装器。
