# [sonder123i.github.io](https://sonder123i.github.io/)

我的个人主页，集中展示 Android 和 Windows 工具。更多项目见 [GitHub 公开仓库](https://github.com/sonder123i?tab=repositories)。

| 项目与源码 | 平台 | 用途 | 入口 |
| --- | --- | --- | --- |
| [微光下载器 Luma](https://github.com/sonder123i/luma-downloader) | Windows · Android | 粘贴链接，预览后再加入下载队列 | [查看版本](https://github.com/sonder123i/luma-downloader/releases) |
| [云迹 CloudTrace](https://github.com/sonder123i/CloudTrace) | Android | 在地图上选点模拟定位，或沿设定的路线自动巡航 | [项目主页](https://sonder123i.github.io/CloudTrace/) |
| [卡皮巴拉教务助手](https://github.com/sonder123i/capybara-course-helper) | Android | 在手机上选课、抢课，随时查看课表和成绩 | [下载与详情](https://sonder123i.github.io/capybara-course-helper/#install) |
| [钥湾 Keyhaven](https://github.com/sonder123i/keyhaven) | Windows | 为 Claude Code 等客户端提供本地 AI 网关 | [下载与详情](https://sonder123i.github.io/keyhaven/#install) |

## 本地预览

在仓库根目录运行 `python -m http.server 8000 --bind 127.0.0.1`，打开 [本地主页](http://127.0.0.1:8000/)。页面无需构建，也不依赖远程字体或运行时 API。

## 更新项目

- 在 `index.html` 的 `.grid` 中维护项目卡片，同步更新页面摘要和上表。图标来自对应项目，保存在 `assets/`。
- 在手机和桌面宽度下检查换行、图标和下载链接。主题默认跟随系统，手动切换后通过 `cch-theme` 与同源项目页共享偏好。
- GitHub Pages 直接提供静态文件，保留根目录的 `.nojekyll`。
