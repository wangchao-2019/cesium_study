<template>
  <div id="cesiumContainer" ref="cesiumContainer"></div>
</template>

<script setup>
// yarn add cesium
// 将cesium目录下的Build/Cesium4个目录拷贝到public，然后将widgets目录拷贝一份到src下
import * as Cesium from "cesium";
import "../Widgets/widgets.css";
import { onMounted } from "vue";

// 设置cesium token
Cesium.Ion.defaultAccessToken =
  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiI0ODE2NjI3My03N2Y3LTQ3M2QtOTQ2ZS0wN2Q3MTVjNmRkYjQiLCJpZCI6NDE4NTQ0LCJpYXQiOjE3NzYyNDk0NDF9.57-OKxZuNUROPwA7Q35HkiyRzO0UKrB3NeyfmL9-tKU";

// 设置cesium静态资源路径
window.CESIUM_BASE_URL = "/";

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
    // 设置地形
    // terrainProvider: Cesium.createWorldTerrain({
    //   requestVertexNormals: true,
    //   requestWaterMask: true,
    // }),

    terrainProvider: new Cesium.CesiumTerrainProvider({
      url: "./terrains/gz",
    }),
  });

  // 隐藏logo
  viewer.cesiumWidget.creditContainer.style.display = "none";

  /*// 多个地形需要用到API-》fromCutoutRegions，代码实例如下
  // 1. 初始化 Cesium Viewer
  const viewer = new Cesium.Viewer("cesiumContainer", {
    terrain: false, // 先关闭默认地形，后续手动设置
  });

// 2. 创建多个地形提供者（示例：全球地形 + 局部高精度地形）
// 地形1：全球低精度地形（基础底图）
  const globalTerrain = Cesium.createWorldTerrain({
    requestVertexNormals: true,
  });

// 地形2：局部高精度地形（比如某山区/城市）
  const localTerrain = new Cesium.CesiumTerrainProvider({
    url: "https://your-local-terrain-server/terrain", // 替换为你的本地地形服务
    requestVertexNormals: true,
  });

// 地形3：第二个局部高精度地形（可无限添加）
  const localTerrain2 = new Cesium.CesiumTerrainProvider({
    url: "https://your-second-terrain/terrain",
    requestVertexNormals: true,
  });

// 3. 定义地形对应的裁剪区域（经纬度范围：西、南、东、北）
// 区域1：局部地形1覆盖的范围（示例：北京区域）
  const beijingRegion = new Cesium.Rectangle.fromDegrees(115.0, 39.0, 117.0, 41.0);
// 区域2：局部地形2覆盖的范围（示例：上海区域）
  const shanghaiRegion = new Cesium.Rectangle.fromDegrees(120.0, 30.0, 122.0, 32.0);

// 4. 组合多地形 + 对应区域（核心 API）
// 格式：[{cutout:区域, terrainProvider:地形}, ...]
  const mixedTerrain = Cesium.TerrainProvider.fromCutoutRegions([
    {
      cutout: beijingRegion,
      terrainProvider: localTerrain, // 北京用高精度地形
    },
    {
      cutout: shanghaiRegion,
      terrainProvider: localTerrain2, // 上海用高精度地形
    },
  ]);

// 5. 最终设置混合地形（全球基础 + 多个局部高精度）
  viewer.terrainProvider = mixedTerrain;*/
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
