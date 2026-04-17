# Entity 所有材质都通过 material 属性配置，支持：颜色、图片、纹理、内置材质

## 1. 纯色材质（最简单）

```
material: Cesium.Color.RED
// 或带透明度
material: Cesium.Color.fromCssColorString('#ff000088')
```

## 2. 图片材质（贴图）

```
material: '/images/texture.png' // 本地/网络图片
```

## 3. 棋盘格材质（Checkerboard）

```
material: Cesium.CheckerboardMaterialProperty.fromMaterialProperty({
  evenColor: Cesium.Color.WHITE,
  oddColor: Cesium.Color.BLACK,
  repeat: new Cesium.Cartesian2(10, 10) // 重复次数
})
```

## 4. 条纹材质（Stripe）

```
material: Cesium.StripeMaterialProperty.fromMaterialProperty({
  evenColor: Cesium.Color.RED,
  oddColor: Cesium.Color.WHITE,
  repeat: 10,
  orientation: Cesium.StripeOrientation.VERTICAL // 水平/垂直
})
```

## 5. 网格材质（Grid）

```
material: Cesium.GridMaterialProperty.fromMaterialProperty({
  color: Cesium.Color.BLUE,
  cellAlpha: 0.1,
  lineCount: new Cesium.Cartesian2(8, 8),
  lineThickness: new Cesium.Cartesian2(2, 2)
})
```

## 6. 渐变线 / 面材质

```
material: new Cesium.ColorMaterialProperty(
  Cesium.Color.fromCssColorString('rgba(0, 255, 255, 0.5)')
)
```

## 7. 圆形扩散 / 雷达材质（常用效果）

```
material: Cesium.RadarCircleMaterialProperty.fromMaterialProperty({
  color: Cesium.Color.CYAN.withAlpha(0.5),
  speed: 10
})
```

## 8. 动态闪烁材质

```
material: Cesium.FadeMaterialProperty.fromMaterialProperty({
  color: Cesium.Color.RED,
  duration: 1000
})
```

# 支持的 Entity 类型
这些材质可以用在：<br>
polygon 面 <br>
polyline 线（线是材质 + 轮廓）<br>
ellipse 椭圆<br>
rectangle 矩形<br>
corridor 走廊<br>
cylinder 圆柱<br>
wall 墙<br>