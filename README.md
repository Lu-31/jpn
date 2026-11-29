# JAPAN // FIELD NOTES — 2026

一个深色科技风、手机适配的日本旅行行程网站。使用原生 HTML/CSS/JavaScript，无需框架、数据库或构建步骤。

## 文件结构

- `index.html`：网页结构
- `style.css`：视觉样式与手机适配
- `script.js`：日期切换、打卡、进度条、地图链接、导出打卡记录
- `data/itinerary.json`：全部行程、航班、酒店数据
- `assets/images/`：放置你自己的图片

## 修改行程

只需要编辑 `data/itinerary.json`。每天的 `items` 是时间轴条目，`places` 是地图快捷链接。请保持 JSON 格式正确（双引号、逗号）。

## 添加图片

把照片放到对应目录，并使用以下文件名（或同步修改 `index.html` 中的路径）：

- `assets/images/osaka/day-1210.jpg`
- `assets/images/kyoto/day-1209.jpg`
- `assets/images/tokyo/day-1212.jpg`

还可以继续添加酒店照片或每天的照片。当前项目没有收到 Notion 原图，因此图片墙暂时显示占位效果；你上传原图后再放入这些位置即可。

## 部署到 GitHub + Vercel

1. 在 GitHub 新建一个 Public Repository，例如 `japan-travel-2026`。
2. 解压本项目 ZIP，把其中所有文件和文件夹上传到仓库根目录（不要只上传 ZIP）。
3. 登录 https://vercel.com/ ，选择 **Add New → Project**。
4. Import 刚创建的 GitHub Repository。
5. Framework Preset 选择 **Other**；Build Command 留空，Output Directory 使用 `.`（或保持 Vercel 自动识别的静态输出设置）。
6. 点击 Deploy。部署完成后会获得 `*.vercel.app` 网址。
7. 以后修改 `data/itinerary.json` 或替换图片并 push 到 GitHub，Vercel 会自动重新部署。

## 手机查看

打开 Vercel 网址即可。iPhone Safari 可用“分享 → 添加到主屏幕”；Android Chrome 可用菜单中的“添加到主屏幕”。

## 重要说明

- 打卡数据保存在当前浏览器的 Local Storage，不会自动跨设备同步。换手机或清理浏览器数据后，打卡状态不会自动跟过去。
- 网站是公开访问的。不要把订单号、护照信息、个人电话或其他敏感信息放进公开仓库。
- 浏览器访问 Google Maps 需要网络。
- 当前项目按你给出的行程建立。酒店地址和交通细节有待你对照订单/当天运营信息核实。
