---
url: /blog/posts/zotero-mcp-security-notice.md
---

# Zotero MCP 安全通告｜请停用 0.18.1 和 0.18.2

第三方项目 `54yyyu/zotero-mcp` 的维护者确认，其 GitHub 账号被用于未经授权发布 `zotero-mcp-server 0.18.1`。受影响的程序在 macOS 或 Windows 上启动时会尝试下载并运行恶意程序。配置过这个 MCP 的客户端可能会自动启动服务，用户无需先调用工具。[维护者说明](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777) · [GitHub 安全公告](https://github.com/advisories/GHSA-997x-r2vh-w8r5)

## 受影响版本

* PyPI 上的 Python 包 `zotero-mcp-server 0.18.1` 已撤下。维护者确认 `0.18.0` 是最后一个合法发布。[维护者说明](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)
* GitHub 和容器镜像亦受影响。`0.18.2` 继承了恶意启动逻辑，PyPI 拒绝了该版本的上传。曾用 `latest`、`main` 或 `0.18` 拉取镜像的用户，也应核查本地镜像的摘要。[StepSecurity 分析](https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised) · [核查镜像摘要](https://safedep.io/blog/zotero-mcp-server-pypi-compromise#the-docker-images)

## 中文社区插件商店

北京时间 12 月 11 日 08:46 的部署曾列出同一仓库的 Zotero Agent 安装包（XPI）`0.18.1` 下载入口，12 月 12 日 10:11 的部署恢复为 `0.18.0`。当前社区镜像的 `0.18.0` 文件与上游公布的 SHA-256 摘要一致。[历史站点数据](https://github.com/zotero-chinese/zotero-chinese.github.io/blob/d88a926/plugin-data/54yyyu/zotero-mcp.json) · [恢复部署](https://github.com/zotero-chinese/website/actions/runs/48917466461) · [上游资产摘要](https://api.github.com/repos/54yyyu/zotero-mcp/releases/tags/v0.18.0)

Endor Labs 对比分发的 XPI 时只发现版本号变化，确认的恶意代码位于 Python 包的命令行工具和更新器中。Zotero Agent 的「安装 CLI」会另行安装 Python 包，并使用当时可获取的版本。曾用过这个入口的用户应查看 Python 包的安装记录。[Endor Labs 分析](https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper) · [安装入口代码](https://github.com/54yyyu/zotero-mcp/blob/v0.18.0/plugin/src/zotero/doctor.ts#L45-L67)

## 如何清理并恢复到 0.18.0

### 1. 停用服务并核对版本

在 Claude Desktop、Cursor、Codex 等客户端中停用 Zotero MCP 的自动启动，然后完全退出客户端。如果还装了 Zotero Agent，在 Zotero 的「工具 → 插件」中暂时停用它。

**不要运行 `zotero-mcp version`、`zotero-cli` 或旧的启动命令。** 查询版本也可能触发恶意代码。优先查看客户端启动日志和安装记录，也可按原来的安装方式核对版本。

* `uv tool` 安装的，用 `uv tool list` 查看。
* `pipx` 安装的，用 `pipx list` 查看。
* `pip` 安装的，在原 Python 环境中用 `python -m pip show zotero-mcp-server` 查看 `Version`。macOS 上可能需要用 `python3`，Windows 上可能需要用 `py`。
* `uvx` 启动的，查看客户端的启动配置和日志。`uv tool list` 只显示常驻安装。[uv 工具环境说明](https://docs.astral.sh/uv/concepts/tools/#tool-environments)

**如果 macOS 或 Windows 上运行过受影响版本，或装过但无法确认客户端是否自动启动过它，请按疑似入侵处理。** 断开设备网络并保留日志，从另一台干净设备撤销或轮换旧的 Zotero API 密钥、模型 API 密钥及设备可访问的其他凭据。工作设备请交给 IT 排查。请在干净设备或已完成排查与恢复的设备上重装。[维护者处置说明](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777) · [OpenSSF 事件记录与排查线索](https://osv.dev/vulnerability/MAL-2026-21771)

### 2. 清理旧安装并固定版本

按原安装方式卸载旧包。曾用多种方式安装的，逐一检查旧副本，重装时选一种即可。以下命令将 Python 包固定到 `0.18.0`。[PyPI 0.18.0](https://pypi.org/project/zotero-mcp-server/0.18.0/)

| 原安装方式 | 卸载旧包                                    | 安装 0.18.0                                                        |
| ---------- | ------------------------------------------- | ------------------------------------------------------------------ |
| `uv tool`  | `uv tool uninstall zotero-mcp-server`       | `uv tool install "zotero-mcp-server==0.18.0"`                      |
| `pipx`     | `pipx uninstall zotero-mcp-server`          | `pipx install "zotero-mcp-server==0.18.0"`                         |
| `pip`      | `python -m pip uninstall zotero-mcp-server` | `python -m pip install --no-cache-dir "zotero-mcp-server==0.18.0"` |

用 `pip` 卸载时，确保命令指向安装旧包的 Python 环境。使用 `python3` 或 `py` 的读者可替换表中的 `python`。

**如果客户端用 `uvx` 启动**，保留所需日志后运行 `uv cache clean`，清除旧的临时环境。这也会清除其他 uv 项目的下载缓存。随后将本地 `stdio` 启动方式固定为以下配置，并保留你原来需要的环境变量。[uv 版本固定说明](https://docs.astral.sh/uv/guides/tools/#requesting-specific-versions) · [Zotero MCP 启动文档](https://github.com/54yyyu/zotero-mcp/blob/v0.18.0/docs/getting-started.md)

```json
{
  "command": "uvx",
  "args": [
    "--from",
    "zotero-mcp-server==0.18.0",
    "zotero-mcp",
    "serve",
    "--transport",
    "stdio"
  ]
}
```

**如果通过 Docker 或 Git 安装**，先停用旧容器或旧副本。用官方 `0.18.0` 镜像重建容器，或在新目录从官方 `v0.18.0` 标签重新安装。[官方容器镜像](https://github.com/54yyyu/zotero-mcp/pkgs/container/zotero-mcp/1734934524?tag=0.18.0) · [官方 v0.18.0 发布页](https://github.com/54yyyu/zotero-mcp/releases/tag/v0.18.0)

### 3. 确认版本后再启用

用原包管理器确认版本是 `0.18.0`。使用 `uvx` 的用户确认客户端配置含有 `==0.18.0`。重新启用后，可以先用「列出文献集合」这样的只读操作测试连接。

如果还需要 Zotero Agent，先用 `uv tool` 或 `pipx` 装好固定版本的 Python CLI，再从官方 `v0.18.0` 发布页下载 `zotero-agent.xpi`，在 Zotero 的「工具 → 插件 → 齿轮 → 从文件安装插件」中安装。跳过插件里的一键「安装 CLI」，因为该按钮没有固定 Python 包版本。[官方 v0.18.0 发布页](https://github.com/54yyyu/zotero-mcp/releases/tag/v0.18.0) · [插件安装说明](https://github.com/54yyyu/zotero-mcp/blob/v0.18.0/docs/chat-plugin.md#install)
