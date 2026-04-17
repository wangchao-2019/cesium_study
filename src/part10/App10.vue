<template>
  <div id="cesiumContainer" ref="cesiumContainer"></div>
</template>

<script setup>
// yarn add cesium

import * as Cesium from "cesium";

import { onMounted } from "vue";

// 设置cesium token
Cesium.Ion.defaultAccessToken =
  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiI0ODE2NjI3My03N2Y3LTQ3M2QtOTQ2ZS0wN2Q3MTVjNmRkYjQiLCJpZCI6NDE4NTQ0LCJpYXQiOjE3NzYyNDk0NDF9.57-OKxZuNUROPwA7Q35HkiyRzO0UKrB3NeyfmL9-tKU";



// 设置cesium默认视角
Cesium.Camera.DEFAULT_VIEW_RECTANGLE = Cesium.Rectangle.fromDegrees(
  // 西边的经度
  89.5,
  // 南边维度
  20.4,
  // 东边经度
  110.4,
  // 北边维度
  61.2
);

onMounted(async () => {
  var viewer = new Cesium.Viewer("cesiumContainer", {
    // 是否显示信息窗口
    infoBox: false,
    //加载【全球高精度地形】
    terrainProvider: await Cesium.createWorldTerrainAsync(),
  });

  // 隐藏logo
  viewer.cesiumWidget.creditContainer.style.display = "none";

  // 使用entity创建矩形
  var rectangle = viewer.entities.add({
    rectangle: {
      coordinates: Cesium.Rectangle.fromDegrees(
          // 西边的经度
          90,
          // 南边维度
          20,
          // 东边经度
          110,
          // 北边维度
          30
      ),
      material: Cesium.Color.RED.withAlpha(0.5),
    },
  });

  // primivite创建矩形
  let rectGeometry = new Cesium.RectangleGeometry({
    rectangle: Cesium.Rectangle.fromDegrees(
        // 西边的经度
        115,
        // 南边维度
        20,
        // 东边经度
        135,
        // 北边维度
        30
    ),
    // 距离表面高度
    height: 0,
    // VertexFormat 用来定义一个顶点包含哪些属性（位置、法向量、纹理坐标、颜色等），直接决定内存占用和渲染效果。
    vertexFormat: Cesium.PerInstanceColorAppearance.VERTEX_FORMAT,
  });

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
</script>

<style>
* {
  margin: 0;
  padding: 0;
}
#cesiumContainer {
  width: 100vw;
  height: 100vh;
}
</style>
