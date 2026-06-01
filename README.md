# Skill_Agent Dify Offline Package Builder

这个仓库用于通过 GitHub Actions 调用 `junjiem/dify-plugin-repackaging`，把 Dify 插件 `Skill_Agent` 重打包成内网可上传的离线 `.difypkg`。

## 默认目标

- 插件仓库：`lfenghx/skill_agent`
- Release：`V0.0.3`
- Release 资产：`skill_agent-0.0.3.difypkg`
- 架构：可选 `amd64`、`arm64`、`both`

说明：`lfenghx/skill_agent` 源码里已有 `0.0.4`，但截至 2026-06-01，GitHub Release 和 Dify Marketplace 最新可下载包是 `0.0.3`。

## 使用方法

1. 新建一个 GitHub 仓库。
2. 把本目录内容推送到该仓库。
3. 打开仓库的 `Actions` 页面。
4. 选择 `Repackage Skill_Agent Offline`。
5. 点击 `Run workflow`。
6. `target_arch` 选择：
   - `amd64`：常见 x86_64 Linux 服务器。
   - `arm64`：ARM Linux 服务器。
   - `both`：两个架构都打包。
7. 运行完成后，在 workflow run 的 `Artifacts` 区域下载离线包。

## 内网 Dify 安装前配置

离线包通常会比较大。按 `dify-plugin-repackaging` 项目说明，内网 Dify 需要放开本地插件安装和上传大小限制：

```env
FORCE_VERIFYING_SIGNATURE=false
PLUGIN_MAX_PACKAGE_SIZE=524288000
NGINX_CLIENT_MAX_BODY_SIZE=500M
```

修改后重启 Dify，再进入插件管理页面，选择本地插件包上传生成的 `.difypkg`。

## 产物命名

Actions artifact 名称：

- `skill-agent-amd64-offline`
- `skill-agent-arm64-offline`

包文件名会带有 `offline-amd64` 或 `offline-arm64` 后缀。
