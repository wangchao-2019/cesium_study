# Primitive 与 Entities 核心区别

Entity（实体）
高层封装，基于 Primitive 实现，给业务开发用。直接改属性就自动更新。
Primitive（图元）
底层渲染对象，直接和 WebGL 交互，给性能优化用。需要手动创建几何、外观、实例，代码量大。性能更优，支持十万、百万级几何数据流畅渲染，支持批量绘制（Batch），需要手动更新数组、重新上传 geometry


```
 let primitive = new Cesium.Primitive({
    // 创建几何体实例
    geometryInstances: new Cesium.GeometryInstance({
      geometry: rectGeometry,
      attributes: {
        color: Cesium.ColorGeometryInstanceAttribute.fromColor(
            Cesium.Color.RED.withAlpha(0.5)
        ),
      },
    }),
    // 设置外观
    appearance: new Cesium.PerInstanceColorAppearance({
      // 开启 “扁平着色”，几何体不计算光照，没有明暗、没有阴影，就是纯纯的纯色。
      flat: true,
    }),
  });
  // 添加到viewer
  viewer.scene.primitives.add(primitive);
});
```

# 多个实体在同一个primitive
只需要将创建的多个实体在geometryInstances参数以数组方式传值
```
 let primitive = new Cesium.Primitive({
    geometryInstances: [instance, instance2],
    appearance: appearance,
  });
```