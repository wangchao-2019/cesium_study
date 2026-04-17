# KmlDataSource 就是 Cesium 里专门用来加载、显示 KML/KMZ 文件的 “加载器”和 GeoJsonDataSource 几乎一模一样，只是加载的文件格式不同！

## 你平时可能会从 谷歌地球（Google Earth）、奥维互动地图、ArcGIS 里导出文件，这些文件格式就是：
.kml<br>
.kmz（压缩版 kml）<br>
KmlDataSource 的作用：把这些 KML/KMZ 文件 → 直接在 Cesium 地球上显示出来（点、线、面、图标、标签、样式…… 全部自动还原）


# 核心功能
加载 KML / KMZ 文件<br>
自动解析里面的点、线、面、图标、文字<br>
自动渲染成 Cesium 实体（Entity）<br>
保留原有样式（颜色、宽度、图片图标）<br>
支持 贴地形