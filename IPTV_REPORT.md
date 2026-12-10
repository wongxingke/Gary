# 全球 IPTV 实际播放域名采集、地区访问限制分析及 Stash 分流规则库报告

- 生成日期：2026-12-10（基于 2026-12-10 最新 `iptv-org/iptv` 快照增量刷新）
- 目标仓库：`wongxingke/Gary`
- 核心原则：只收录经跨地区实测或有明确官方/项目标记的域名；不按频道名称、所属国家或域名后缀推断地域限制。

## 1. 调查规模统计

| 指标 | 数值 |
|---|---:|
| 调查的 GitHub 项目数量 | 12 |
| 调查的专业 IPTV/OTT/FAST 服务商数量 | 51 |
| M3U 文件数量 | 326 |
| 采集的频道-流条目数量 | 18,900 |
| 去重频道数量 | 16,558 |
| 采集的实际域名总数（按主机去重） | 6,451 |
| 本轮新增播放 URL / 新增主机 | 21 / 10 |
| 本轮重新验证的目标主机 | 537（371 条既有规则 + 10 新主机 + 156 高价值候选） |
| 美国规则数量 | 336 |
| 欧洲大陆规则数量 | 8 |
| 英国规则数量 | 15 |
| 三库去重后规则域名总数 | 359 |
| 未验证域名数量（CSV） | 822 |

## 2. 数据来源与调查方法

### 2.1 GitHub 开源项目

- `iptv-org/iptv`：146k stars，每日更新，326 个分国家/服务商 M3U
- `iptv-org/database`：频道元数据数据库
- `iptv-org/epg`：XMLTV 节目单抓取
- `iptv-org/api`：频道查询 API
- `streamline-iptv/iptv-playlists`：Python 维护的 M3U 播放列表
- `imDazui/Tvlist-awesome-m3u-m3u8`：30k stars，直播源汇总
- `fanmingming/live`：29k stars，图标库与直连源
- `Guovin/iptv-api`：26k stars，采集/测速/生成 M3U
- `HerbertHe/iptv-sources`：9k stars，自动更新源
- `m3ue/m3u-editor`：M3U/EPG 管理与流代理
- `4gray/iptvnator`：7.9k stars，IPTV 播放器（验证参考）
- `mytv-android/mytv-android`：3.3k stars，Android IPTV 播放器（验证参考）

深入解析 `iptv-org/iptv` 的 `streams/*.m3u`（326 个文件），提取每条 `#EXTINF` 频道名与后续播放 URL，解析主机名、路径和服务商标记；不仅读取 README。

### 2.2 专业服务商

调查范围：YouTube TV、Sling TV、Fubo、Hulu + Live TV、DIRECTV、Philo、Pluto TV、Tubi、Xumo Play、The Roku Channel、Samsung TV Plus、Plex、Peacock、BBC iPlayer、ITVX、Channel 4、My5、Zattoo、waipu.tv、Joyn、Rakuten TV、Vizio、STIRR、DistroTV、Fire TV Channels、Local Now、CBS News、ABC News、PBS、CGTN 等 51 家。需要登录/订阅/DRM 的服务只记录公开可观测域名，未尝试绕过访问控制。

### 2.3 地域验证方法

- 美国出口：本机直连，ipinfo 实测 23.19.230.202（Los Angeles, US）。
- 欧洲出口：DE `47.91.65.23:3128` 本轮实测可用（Frankfurt）；FR 观测沿用上轮已验证结果。NL 出口 `85.137.90.190:80` 虽 IP 属地正确，但 537 个目标中 525 个请求失败，本轮不作为判定依据。
- 英国出口：`52.56.143.248:3128` ipinfo 实测 London；高并发下连接被大量重置，已对 371 条既有规则主机降并发复测；英国“正向可播放”证据仍以上轮住宅/代理实测为准。
- 判定：同一 URL 在一个地区返回 2xx 且内容为真 M3U8/MPD，在其他地区返回 403/451 地域拒绝，才判为“必须该地区”。多地 2xx 判为多地区可用，不写入规则。
- 辅助证据：`iptv-org/iptv` 的 `[Geo-blocked]` 标记、BBC 官方“iPlayer 仅限英国”声明。
- 增量刷新：与上轮快照逐 URL 对比，仅 21 条 URL / 10 个主机为新增；既有 371 条规则主机全部仍在最新播放列表中，并执行复测。

## 3. 规则分布

| 地区 | 规则数 | 主要服务商/频道 |
|---|---:|---|
| 美国 | 336 | Vizio(141)、Samsung TV Plus(110)、Fire TV(18)、Xumo Play(15)、Klow TV(11)、Cineverse TV(10) |
| 欧洲大陆 | 8 | 未标注(8) |
| 英国 | 15 | BBC(8)、Samsung TV Plus(5)、未标注(2) |

## 4. 重要判定说明

- **未纳入**：`jmp2.uk` 承载 2,251 条 Pluto TV 频道，但在 US/GB/DE/FR 均返回 200，属多地区可用。
- **未纳入**：Rakuten `*.rakuten.wurl.tv` 的多个 `-eu` 域名在 US/DE/FR 均可读清单，不满足“必须欧洲”。
- **BBC 世界服务**：`vs-cmaf-pushb-ww-live.akamaized.net` 等多地返回 206，未写入 UK 规则；仅 `-uk-` 专线域名进入 UK 库。
- **IP 规则**：未固化动态 IP / 共享 CDN IP；三套规则全部使用 `DOMAIN` 精确匹配。
- **共享 CDN**：`amagi.tv`、`akamaized.net`、`cloudfront.net` 等共享 CDN 只使用实测受限的完整主机名，不使用 `DOMAIN-SUFFIX` 泛化。
- **本轮移除的 16 条 EU 规则**：`s.ok54.de`、`artesimulcast.akamaized.net`、`mdrtvsahls.akamaized.net`、`zdf-hls-*` 等在本轮美国出口返回真实 M3U8（200/206），不再满足“必须欧洲”，已从 EU 库移除。
- **本轮限制**：GB/NL 公共代理连接不稳定；对应地区观测在可用时采用本轮数据，不可用时沿用上轮已验证观测并在验证依据中标注，未凭空推断；未将上轮未入选的历史观测直接提升为新规则。

## 5. 采集问题与数据缺失

- iptv-org/iptv 中大量频道为第三方转推或已失效，条目存在不等于可播放；仅以实测响应为准。
- 公共代理为数据中心 IP，部分服务（尤其 BBC UK）会拒绝数据中心出口；UK 规则由非英国多地一致拒绝 + 项目 Geo 标记 + 官方声明支撑。
- 部分代理返回 401/502/连接中断，相关域名进入 `IPTV_UNVERIFIED.csv`，未混入正式规则。
- 需要登录、订阅或 DRM 的服务（YouTube TV、Sling TV、Fubo、Hulu Live、Peacock、ITVX 等）无法观测最终视频分片域名，未虚构其播放域名。
- 美国规则中大量 `*.playouts.now.amagi.tv` 主机名是 FAST 服务商动态生成的独立 playout，使用精确 DOMAIN 规则可避免误伤其他业务。

## 6. 交付文件

| 文件 | 内容 |
|---|---|
| `IPTV_US.yaml` | 必须美国 IP 的规则（逐条注释：服务商/国家/频道/依据） |
| `IPTV_EU.yaml` | 必须欧洲大陆 IP 的规则（不含英国） |
| `IPTV_UK.yaml` | 必须英国 IP 的规则 |
| `IPTV_ALL_DOMAINS.csv` | 全部采集域名数据库（按主机去重） |
| `IPTV_UNVERIFIED.csv` | 未验证域名及原因 |
| `IPTV_REPORT.md` | 本报告 |

