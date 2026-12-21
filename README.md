# 全球消息地球（GitHub Pages 静态版）

3D 地球上看全球新闻消息：昼夜地球、真实星空/月球/卫星轨道、六个视角（世界/科技/金融/商品/能源/乐观）、分组图层目录、右侧态势面板、新闻巡游、地点搜索定位到街道级、详情卡。界面与 Muse 里的「全球消息地球」空间是同一份客户端打包，不是简化版。

## 部署

- GitHub Pages：Fork 或下载本仓 → Settings → Pages → Source 选 `main` 分支 `/ (root)` → 打开生成的链接即玩。
- 本地：`python -m http.server` 后打开 `http://localhost:8000`。

## 数据怎么来

没有后台服务器：抓取、分类、落点逻辑与原空间服务端同一份代码，改在每位访客自己的浏览器运行，新闻缓存与设置存浏览器 localStorage，互不影响。数据源为免费公开源直连：GDELT、USGS 地震、NASA EONET/GIBS、GDACS、CelesTrak TLE、MET Norway、Photon/Nominatim/Open-Meteo 地点搜索、Yahoo/CoinGecko/Frankfurter 行情、Polymarket、adsb.lol/adsb.fi 航班、Open Waters 船舶 AIS、TeleGeography 海底光缆、abuse.ch、IODA 等，逐层在图层目录标注来源与数据时间，取不到如实标注不造假。

## 与原空间的差（说清，不冒充完全一致）

- 中文翻译与今日简报：原空间用云端模型生成；静态版没有模型，新闻保留英文原文、简报不生成（界面会如实提示本轮失败）。
- 新闻 RSS：BBC/卫报等 RSS 不允许浏览器跨域直连，静态版这几个源会失败并在数据源状态里标注；GDELT/USGS/EONET/GDACS 等允许跨域的源照常刷新。
- 2D 街道地图：原空间用 Muse 平台自带 Meta 地图；静态版在平台外打开时该地图可能不可用，会显示静态兜底地图与发光落点（可点），3D 地球与全部面板图层不受影响。
- 定时刷新：原空间后台每 15 分钟抓源；静态版只在页面打开时刷新（打开自动抓、页面内定时轮询），关掉页面不抓。
- 设置与缓存：原空间存服务端；静态版存访客浏览器 localStorage，清浏览器数据即重置。
- 卫星影像/台风云图：原空间存服务端自有存储；静态版每次在浏览器内取图显示，不跨会话缓存。

## 说明

只存新闻标题与摘要，点原文回原站。落点为新闻提及地，可能不是事发地。地球纹理 NASA Blue/Black Marble 与 Solar System Scope（CC BY），星表 HYG（CC BY-SA），地图数据 © OpenStreetMap contributors。

- 降水层：MET Norway 模型格点（未来 1 小时 mm），2D/3D 叠加显示。
