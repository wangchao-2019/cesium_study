# 这是本人在学习cesium的时候一些总结
如需要对cesium有一个基本的了解，可clone本仓库并npm install && npm run dev

项目中的cesium是最新版本的

项目跑起来后试着切换每一个vue文件对对照代码对cesium有一个直观的感受，代码中都有注释

完整看下来后应该会对cesium里面的几大核心概念有了解

## 1，Viewer（地球容器）
整个 3D 地球的根对象
## 2. Scene（场景）
真正的 3D 渲染环境 <br>
viewer.scene 就是渲染层<br>
所有 3D 物体都放在这里<br>
## 3. Entity（实体）
简单的地理对象<br>
点、线、面、标注、模型<br>
写法简单，适合少量物体<br>
## 3. Primitive / 3DTileset（高性能图元）
大批量 3D 数据<br>
3D 建筑、倾斜摄影、城市模型<br>
## 4.Style（样式）
给 3D 建筑按条件改颜色、显隐

这里只是了解一些基本的概念，具体的可通过官方api文档查询，https://cesium.com/learn/cesiumjs/ref-doc/

