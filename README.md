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

## 相关

- [TVBox-X](https://github.com/andrownzfz-momo/TVBox-X)
