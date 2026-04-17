<template>
  <div id="cesiumContainer" ref="cesiumContainer"></div>
</template>

<script setup>
// yarn add cesium

import * as Cesium from "cesium";

import {onMounted} from "vue";

// 设置cesium token
Cesium.Ion.defaultAccessToken =
    "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiI0ODE2NjI3My03N2Y3LTQ3M2QtOTQ2ZS0wN2Q3MTVjNmRkYjQiLCJpZCI6NDE4NTQ0LCJpYXQiOjE3NzYyNDk0NDF9.57-OKxZuNUROPwA7Q35HkiyRzO0UKrB3NeyfmL9-tKU";


// 设置cesium默认视角
// Cesium.Camera.DEFAULT_VIEW_RECTANGLE = Cesium.Rectangle.fromDegrees(
//   // 西边的经度
//   89.5,
//   // 南边维度
//   20.4,
//   // 东边经度
//   110.4,
//   // 北边维度
//   61.2
// );

onMounted(async () => {
  try{

    const viewer = new Cesium.Viewer("cesiumContainer", {
      // 是否显示信息窗口
      infoBox: false,

      shouldAnimate: true,
    });

    // 隐藏logo
    viewer.cesiumWidget.creditContainer.style.display = "none";

    const tileset = await Cesium.Cesium3DTileset.fromUrl(
        "./Assets/tileset.json"
    );
    /*tileset.style = new Cesium.Cesium3DTileStyle({
      // 颜色设置，颜色名称/16进制颜色值/rgba颜色值
      color: "color('yellow')",
      // color: "rgba(255, 255, 0, 0.5)",
      // color: "color('#f00')",
      show: true,
    });*/
    /*  tileset.style = new Cesium.Cesium3DTileStyle({
        color: {
          conditions: [
            // 1. 公寓 → 绿色
            [
              "${feature['building']} === 'apartments'",
              "color('rgba(50, 255, 0, 0.5)')"
            ],
            // 2. 办公楼 → 黄色
            [
              "${feature['building']} === 'office'",
              "color('rgba(255, 255, 0, 0.5)')"
            ],
            // 3. 先判断【高度存在】，再判断 >300
            [
              "${feature['cesium#estimatedHeight']} !== undefined && ${feature['cesium#estimatedHeight']} > 300",
              "color('rgba(200, 200, 255, 0.7)')"
            ],
            // 4. 高度存在 && >100
            [
              "${feature['cesium#estimatedHeight']} !== undefined && ${feature['cesium#estimatedHeight']} > 100",
              "color('rgba(100, 100, 255, 0.7)')"
            ],
            // 5. 高度存在 && >50
            [
              "${feature['cesium#estimatedHeight']} !== undefined && ${feature['cesium#estimatedHeight']} > 50",
              "color('rgba(50, 50, 150, 0.7)')"
            ],
            // 6. 默认白色
            ["true", "color('white')"]
          ]
        }
      });*/
    tileset.style = new Cesium.Cesium3DTileStyle({
      //定义一个可以重复使用的变量
      defines: {
        //定义变量 distance = 计算两个坐标点之间的距离
        // ${feature['Longitude']} → 当前建筑的经度
        // ${feature['Latitude']}  → 当前建筑的纬度
        // vec2(经度, 纬度)        → 把经纬度打包成一个“坐标点”
        // vec2(-1.31968, 0.69887) → 你指定的中心点坐标
        // distance(A, B)          → 计算 A点 到 B点 的直线距离
        distance:
            "distance(vec2(${feature['Longitude']}, ${feature['Latitude']}), vec2(-1.31968, 0.69887))",
      },
      color: {
        conditions: [
          // 距离 < 0.0001 → 深蓝、半透明 0.7
          ["${distance} < 0.0001", "color('rgba(0,0,50, 0.7)')"],
          ["${distance} < 0.0002", "color('rgba(0,0,50, 0.5)')"],
          ["${distance} < 0.0003", "color('rgba(0,0,50, 0.2)')"],
          ["true", "color('white')"],
        ],
      },
      show: "true",
    });
    viewer.scene.primitives.add(tileset);

    //镜头自动缩放到 3D 模型位置
    await viewer.zoomTo(tileset);

    // 开启 3DTiles 调试面板（调颜色、显隐等）
    viewer.extend(Cesium.viewerCesium3DTilesInspectorMixin);
  }catch(error){
  }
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
