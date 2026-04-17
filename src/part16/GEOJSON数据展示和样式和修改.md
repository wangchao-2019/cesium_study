# GeoJsonDataSource 就是 Cesium 专门用来加载、显示、渲染 GeoJSON 数据的 “加载器 / 解析器”

## 它的作用只有一个：把你的 .geojson 文件 → 自动变成 Cesium 里的实体（点、线、面），直接显示在地球上。
它到底帮你做了什么？<br>
你给它一个 xxx.geojson 文件，它会自动：<br>
解析 里面的坐标（经纬度）<br>
自动生成 对应的图形<br>
点 → 变成 Point<br>
线 → 变成 Polyline<br>
面 → 变成 Polygon<br>
自动上色、描边、贴地<br>
直接添加到地球 显示出来<br>

# 工作流程
GeoJSON 文件 → GeoJsonDataSource 解析 → 生成一堆 Entity → 显示在地球