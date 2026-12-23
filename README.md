# iptv-sources

TVBox-X 用的 IPTV 台单合集。

## 文件

- `merged.m3u`：合并台单（200 台，去重）
  - 来源：FreeTV 直连台单、iptv-org 台湾 / 香港 / 澳门
  - 分组：凤凰卫视为独立分组；台湾/香港/澳门条目按地区前缀分组
  - EPG：`x-tvg-url="https://freetv.us.ci/epg.xml"`

## 用法

TVBox「设置 → 配置地址 → 直播」填：

`
https://raw.githubusercontent.com/andrownzfz-momo/iptv-sources/main/merged.m3u
`

## 国内访问 GitHub 加速

实测环境：Redmi 23049RAD8C，2026-12-23，读取 `merged.m3u`。

| 通道 | 地址形式 | 实测 |
|---|---|
| 可访问时直连 | `https://raw.githubusercontent.com/<user>/<repo>/main/<file>` | ✅ 200 |
| jsDelivr | `https://cdn.jsdelivr.net/gh/<user>/<repo>@main/<file>` | ✅ 200 |
| gh-proxy.com | `https://gh-proxy.com/https://raw.githubusercontent.com/...` | ✅ 200 |
| ghproxy.net | `https://ghproxy.net/https://raw.githubusercontent.com/...` | ✅ 200（较慢） |
| ghfast.top / moeyy / gitmirror / bgithub / kkgithub | 同类镜像 | ❌ 本次不通 |

镜像地址会变动，不通就换一个；jsDelivr 有缓存，仓库更新后可能滞后。

其他常用方法：

- **代理**：系统代理或路由器代理访问 github.com / raw.githubusercontent.com
- **hosts 加速**：[GitHub520](https://github.com/521xueweihan/GitHub520) 的 hosts 条目写入系统 hosts
- **加速工具**：Watt Toolkit（Steam++）、dev-sidecar
- **克隆加速**：`git clone https://gitclone.com/github.com/<user>/<repo>`
- **导入 Gitee**：Gitee 新建仓库 → 从 GitHub 导入

## 相关

- [TVBox-X](https://github.com/andrownzfz-momo/TVBox-X)
