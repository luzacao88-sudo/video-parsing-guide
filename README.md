# 多平台视频解析与下载接入指南

面向要把视频播放或下载接入应用的开发者。覆盖抖音、快手、小红书、B 站、TikTok 等平台。

| 场景 | 接入时看什么 |
| --- | --- |
| 单视频 | 解析成功后读取 `data.video_url`。 |
| 一帖多个视频 | 遍历 `data.video_list`，读取各条的播放地址和封面。 |
| 视频地址失效 | 用原分享链接重新解析，并单独检查媒体请求的状态。 |

## 官网与接口

- 在线体验 [https://video.zacao.top](https://video.zacao.top)
- API 文档 [https://video.zacao.top/docs](https://video.zacao.top/docs)
- 购买或续费 API Key [https://video.zacao.top/buy](https://video.zacao.top/buy)
- 解析接口 `POST https://video.zacao.top/api/parse`
- 项目仓库 [Video Analysis](https://github.com/luzacao88-sudo/video_analysis)

<!-- daily-article:start -->
## 最新文章

- [2026-12-27 · 快手媒体直链过期了怎么办？重新解析恢复播放的完整思路（附抖音等平台通用做法）](articles/2026-12-27.md)
- [历史文章](articles/)
<!-- daily-article:end -->
