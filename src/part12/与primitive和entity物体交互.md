# 创建一个【鼠标 / 键盘事件监听器】，
用来监听 Cesium 画布上的点击、移动、滚轮等操作 new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas)
配合 pick 实现点击拾取实体

# setInputAction
给 Cesium 绑定鼠标 / 键盘交互事件，相当于浏览器里的 addEventListener，但专门用于地球画布
LEFT_CLICK 左键单击
LEFT_DOUBLE_CLICK 左键双击
RIGHT_CLICK 右键单击
MOUSE_MOVE 鼠标移动
WHEEL 鼠标滚轮
LEFT_UP / LEFT_DOWN 左键抬起 / 按下

```
var handler = new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas);
  handler.setInputAction(function (movement) {
    // console.log(movement);
    // scene.pick选中物体
    var pickedObject = viewer.scene.pick(movement.position);
    console.log(pickedObject);
    if (Cesium.defined(pickedObject) && typeof pickedObject.id == "string") {
      // console.log(pickedObject.id);
      let attributes = primitive.getGeometryInstanceAttributes(pickedObject.id);
      attributes.color = Cesium.ColorGeometryInstanceAttribute.toValue(
        Cesium.Color.YELLOW.withAlpha(0.5)
      );
    }
  }, Cesium.ScreenSpaceEventType.LEFT_CLICK);
```
# 重要注意点
同一个事件类型只能绑定一个回调，后设置的会覆盖前面的
不用时一定要销毁：
handler.destroy()
不要和原生 addEventListener 混用，容易冲突