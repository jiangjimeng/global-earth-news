# 全球消息地球（GitHub Pages 静态版）

3D 地球上看全球新闻消息：昼夜地球、真实星空/月球/卫星轨道、六个视角（世界/科技/金融/商品/能源/乐观）、分组图层目录、右侧态势面板、新闻巡游、2D/3D 同步巡游、地点搜索、详情卡（点开常驻、不点自动消失）、降水/风场/温度层。界面与 Muse 里的「全球消息地球」空间是同一份客户端打包，不是简化版；抓取、分类、落点逻辑也是原空间服务端同一份代码，改在每位访客自己的浏览器运行。

## 部署

- GitHub Pages：Fork 或下载本仓 → Settings → Pages → Source 选 `main` 分支 `/ (root)` → 打开生成的链接即玩。
- 本地：`python -m http.server` 后打开 `http://localhost:8000`。

## 数据怎么来

没有后台服务器：真实免费公开源由访客浏览器直连刷新，新闻缓存、图层缓存与全部设置存浏览器 localStorage，访客之间互不影响。数据源：GDELT、BBC/卫报/半岛/DW/SCMP 等 RSS、USGS 地震、NASA EONET（野火/火山/风暴）与 GIBS 真彩影像、GDACS、NOAA NHC、CelesTrak TLE（及 tle.ivanstanojevic.me 镜像、wheretheiss.at 校验）、MET Norway 风场/气温/降水网格、Photon/Nominatim/Open-Meteo 地点搜索、Yahoo Finance/CoinGecko/Frankfurter 行情、Polymarket、adsb.fi/adsb.lol/OpenSky 航班与军机、Open Waters 船舶 AIS、TeleGeography 海底光缆、abuse.ch Feodo Tracker、Georgia Tech IODA。逐层在图层目录标注来源与数据时间，取不到如实标注、保留上次缓存，不造假。

## 与原空间的差（说清，不冒充完全一致）

- 中文翻译与今日简报：原空间用云端模型生成；静态版没有模型，新闻保留英文原文、简报不生成，界面按原逻辑如实提示本轮翻译/简报失败。
- 新闻 RSS 跨域：BBC/卫报等 RSS 不允许浏览器跨域直连，静态版这几个源会失败并在数据源状态里标注（红点）；GDELT/USGS/EONET/GDACS 等允许跨域的源照常刷新。个别源是否允许跨域随对方策略变化，状态面板逐源显示本轮成败。
- 2D 街道地图：原空间用 Muse 平台自带 Meta 地图（可放大到街道建筑）；静态版在平台外打开时该地图不可用，自动显示静态兜底地图与发光落点（可点开详情），3D 地球与全部面板图层不受影响。地点搜索仍可用（Photon/Nominatim/Open-Meteo 直连），落点在 3D 地球与兜底地图上显示。
- 定时刷新：原空间后台每 15 分钟抓源、打开即有缓存；静态版只在页面打开时刷新（打开自动抓、页面内按原间隔轮询），关掉页面不抓。首次打开无本地缓存，需等首轮抓取完成才有新闻。
- 设置与缓存：原空间存服务端数据库、跨设备一致；静态版存访客浏览器 localStorage，清浏览器数据即重置，换浏览器/设备不带过去。浏览器存储配额有限时，自动丢弃可重抓的大图层缓存（卫星 TLE、航班、光缆等）优先保住设置与新闻，下次打开自动重抓。
- 卫星影像/台风云图：原空间存服务端自有存储跨会话复用；静态版每次会话在浏览器内取图显示，不跨会话缓存，打开影像层时需重新下载。
- 限速额度按访客 IP 计：军机 adsb.lol 等免费源的额度原空间由服务端缓存统一守；静态版每位访客浏览器直连，额度按各自 IP 计算，缓存时长与原空间相同。

## 说明

只存新闻标题与摘要，点原文回原站。落点为新闻提及地，可能不是事发地。降水层为 MET Norway 模型格点（未来 1 小时 mm），2D/3D 叠加显示。地球纹理 NASA Blue/Black Marble 与 Solar System Scope（CC BY），星表 HYG（CC BY-SA），地图数据 © OpenStreetMap contributors。
