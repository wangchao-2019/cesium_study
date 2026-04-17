# CzmlDataSource 就是 Cesium 专门用来加载、播放 .czml 格式数据的数据源

## 简单说：它是用来做动态、时序、带时间轴动画的专用格式加载器。

CZML 是 Cesium 官方自己搞的一种 JSON 格式，专门用来描述：<br>
一个东西在什么时间、在哪里、长什么样、怎么动<br>
飞机航线、卫星轨道、车辆行驶、人物移动<br>
随时间变化的颜色、大小、姿态、显示隐藏<br>

CzmlDataSource 的工作：<br>
把一段 CZML 数据 → 自动在地球上生成会按时间动起来的实体配合时间轴，自动播放动画。



| 数据源 | 格式 | 主要用途 |特点 |
|---|---|---|---|
| GeoJsonDataSource | GeoJSON | 静态边界、地块、点线面 |不会动，纯静态 |
| KmlDataSource | KML/KMZ | 谷歌地球 / 奥维数据 |基本静态，简单动画 |
| CzmlDataSource | CZML | 卫星、飞机、车、动态轨迹、时序动画 |超强时间动画 |
