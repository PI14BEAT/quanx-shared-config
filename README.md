# Quantumult X Shared Config

公开共享的 Quantumult X 主配置仓库。

## Scope

- 基线来源：`~/Library/Group Containers/group.com.crossutility.quantumult-x/Documents/configuration/default.conf`
- 主配置文件：`main.conf`
- 公开仓库只放共享主配置，不包含任何订阅 token
- 节点订阅改为两端各自单独导入，不进入 GitHub

## Included Sections

`main.conf` 的共享有效内容保留这些段：

- `[general]`
- `[dns]`
- `[policy]`
- `[filter_local]`
- `[filter_remote]`
- `[rewrite_remote]`

以下段的私有内容已从公开共享配置中移除，但模块头会以空段形式保留，以满足 Quantumult X 配置解析要求：

- `[server_remote]`
- `[server_local]`
- `[task_local]`
- `[rewrite_local]`
- `[mitm]`

## Device Migration

两端分别导入并保留相同的 3 个私有订阅资源：

- `sntp` 主订阅
- `defence`
- `perlink`

设备侧切换步骤：

1. 把本仓库推到 GitHub，仓库名建议 `quanx-shared-config`。
2. 使用 Raw 地址导入 `main.conf`。
3. 在 Mac 和 iPhone 上都把远程配置自动更新间隔设为 `900` 秒。
4. 在两端分别单独导入 3 个私有订阅资源，不要把订阅 URL 放回 GitHub 版 `main.conf`。
5. 首次切换后手动统一运行时策略：
   - `Final = AUTO`
   - `HK0.2x = 当前低倍率 HK 节点`
   - `proxy = 当前美区节点`

Raw URL 样式：

`https://raw.githubusercontent.com/<github-user>/quanx-shared-config/main/main.conf`

说明：

- Quantumult X 对主配置下载的模块结构比较严格，因此 `main.conf` 会保留若干空模块头。
- 这些空模块头不包含任何订阅 token、证书或本地私有数据。

## Validation

- 修改 `main.conf` 任意注释，确认 Mac 和 iPhone 在下一个 900 秒周期都拉到同一版本
- 检查 Apple TV 普通剧集、F1 视频、F1 直播
- 确认 `tv.apple.com`、`sportskit-api.cdn-apple.com`、`vod-ap*-aoc.tv.apple.com`、`amp-api.videos.apple.com` 命中 `USA`
- 确认 Apple 其余普通域名多数仍命中 `direct`
