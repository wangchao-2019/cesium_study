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

onMounted(() => {
  var viewer = new Cesium.Viewer("cesiumContainer", {
    // 是否显示信息窗口
    infoBox: false,
    // terrainProvider: Cesium.createWorldTerrain(),
  });

  // 隐藏logo
  viewer.cesiumWidget.creditContainer.style.display = "none";
// 1. 几何体 + 对应顶点格式
  const rectangle = Cesium.Rectangle.fromDegrees(110, 30, 115, 35);
  const geometry = new Cesium.RectangleGeometry({
    rectangle: rectangle,
    vertexFormat: Cesium.PerInstanceColorAppearance.VERTEX_FORMAT
  });

  //PerInstanceColorAppearance：每个实例独立颜色，高性能纯色渲染
  //EllipsoidSurfaceAppearance：贴地表面专用，优化版的 MaterialAppearance
// 2. 实例（在这里设置颜色）
  const instance = new Cesium.GeometryInstance({
    geometry: geometry,
    attributes: {
      color: Cesium.ColorGeometryInstanceAttribute.fromColor(
          Cesium.Color.RED.withAlpha(0.5)
      )
    }
  });
  // 1. 创建自定义材质
// 👉 着色器
 const customMaterial =  new Cesium.Material({
   fabric: {
     uniforms: {
       uTime: 0,
     },
     source: `
        czm_material czm_getMaterial(czm_materialInput materialInput)
        {
          // 生成默认的基础材质
          czm_material material = czm_getDefaultMaterial(materialInput);
          // material.diffuse = vec3(materialInput.st+uTime, 0.0);
          float strength = mod((materialInput.s-uTime) * 10.0, 1.0);
          material.diffuse = vec3(strength, 0.0, 0.0);
          return material;
        }
      `,
   },
  });


// 3. 外观
//   const appearance = new Cesium.PerInstanceColorAppearance({
//     flat: true,    // 关闭光照（必须）
//     translucent: true
//   });

  let appearance = new Cesium.EllipsoidSurfaceAppearance({
    material: customMaterial,
    aboveGround: false,
    translucent: true,
  });

// 4. 创建图元并添加
  const primitive = new Cesium.Primitive({
    geometryInstances: instance,
    appearance: appearance
  });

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
