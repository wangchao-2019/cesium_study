# Appearance 定义 图元长什么样：颜色、贴图、是否透明、是否发光、怎么着色

## 它和 Geometry 是一对：

控制 Primitive 的渲染外观：颜色、贴图、透明度、是否光照、是否闭合等。
必须和下面三个一起用：
Geometry（形状）
GeometryInstance（实例）
Primitive（图元）
Geometry：决定形状（点、线、面、盒子）<br>   
Appearance：决定外观（颜色、纹理、材质、光照）

# 通用使用步骤（固定 4 步）

定义 Geometry，并指定对应 vertexFormat
包装成 GeometryInstance
创建 Appearance（设置外观）
组合成 Primitive 加入场景

# Cesium 四大常用 Appearance

# 1. PerInstanceColorAppearance<br>

每个 GeometryInstance 独立颜色
无贴图、无材质
vertexFormat：POSITION + COLOR
必须配：flat: true
适合：海量面、海量区域，高性能纯色渲染

# 2. MaterialAppearance<br>

支持贴图、材质（图片、棋盘、网格、条纹）
支持光照
vertexFormat：POSITION + NORMAL + ST
适合：需要纹理、真实感渲染

# 3. EllipsoidSurfaceAppearance<br>

专门用于贴地几何（面、矩形、多边形）
自动适配地形高度
性能比 MaterialAppearance 更好

# 4. PolylineMaterialAppearance / PolylineColorAppearance<br>

专门用于 线（Polyline）
线不能用面的 Appearance

## Geometry 的 vertexFormat 必须与 Appearance 匹配 <br> 一个 Primitive 只能对应 一种 Appearance