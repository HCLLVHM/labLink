# LabLink

局域网文件传输与协作工具。**2.0.0** 完成 WebView 界面迁移：提供 hub / client 双角色、配对审批、Web 管理台与多语言界面，并发布 Windows 便携包。

## 下载

- [LabLink 2.0.0 便携包](https://github.com/HCLLVHM/labLink/releases/download/v2.0.0/LabLink-2.0.0-portable-20261219.zip)
- [v2.0.0 Release 页面](https://github.com/HCLLVHM/labLink/releases/tag/v2.0.0)
- [历史版本与归档](https://assets.labdrop.top/)

Release 附件同时提供 `SHA256SUMS.txt` 和文件 SHA-256 校验值。当前版本便携包 SHA-256：

```text
149a73164c9747d499f785d14e990fa9ddd1e103d33cf9177f48be88733178f1
```

## 相关链接

- 项目主页：[www.labdrop.top](https://www.labdrop.top/)
- 作者：[HCLLVHM](https://github.com/HCLLVHM)

## 发布

发布文件优先通过 GitHub Releases 分发。新版发布使用仓库中的预构建发布工作流：推送 `release-prebuilt/<tag>` 分支，在发布配置中提供标签、标题、更新说明以及源文件地址与 SHA-256；工作流会下载产物、校验哈希、生成校验文件并发布 Release，完成后删除触发分支。
