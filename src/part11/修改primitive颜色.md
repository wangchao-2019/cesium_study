# Primitive 与 Entities 核心区别

Entity（实体）
高层封装，基于 Primitive 实现，给业务开发用。直接改属性就自动更新。
Primitive（图元）
底层渲染对象，直接和 WebGL 交互，给性能优化用。需要手动创建几何、外观、实例，代码量大。性能更优，支持十万、百万级几何数据流畅渲染，支持批量绘制（Batch），需要手动更新数组、重新上传 geometry


# 创建GeometryInstance的时候可通过传递id在后期通过getGeometryInstanceAttributes获取到该实例
```
 let instance2 = new Cesium.GeometryInstance({
    id: "blueRect",
    geometry: rectGeometry1,
    attributes: {
      color: Cesium.ColorGeometryInstanceAttribute.fromColor(
        Cesium.Color.BLUE.withAlpha(0.5)
      ),
    },
  });
  let attributes = primitive.getGeometryInstanceAttributes("blueRect");
    attributes.color = Cesium.ColorGeometryInstanceAttribute.toValue(
      // Cesium.Color.YELLOW.withAlpha(0.5)
      Cesium.Color.fromRandom({
        alpha: 0.5,
      })
    );
```