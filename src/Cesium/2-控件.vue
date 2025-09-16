<script setup lang="ts">
import * as Cesium from 'cesium'
import { onMounted } from "vue";

console.log(Cesium)

onMounted(() => {
  Cesium.Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJmYTg0MDVlYi1jZjlmLTRlNjYtODMyMy0zYjk2M2ExMmU4NGIiLCJpZCI6MzQxNDUwLCJpYXQiOjE3NTc5Mjk4MzN9.P5F5ogwBcVEquoYT9zhtEvF90fzz_xXEPtB-7fh_BvQ';

  const viewer = new Cesium.Viewer("cesiumContainer",{
    timeline: false, // 时间轴控件
    animation: false, // 动画控件
    geocoder: false, // 搜索按钮
    homeButton: false, // 主页按钮
    sceneModePicker: false, // 投影方式按钮
    baseLayerPicker: false, // 图层选择按钮
    navigationHelpButton: false, // 帮助手势按钮
    fullscreenButton: false, // 全屏按钮
    infoBox: false, // 右侧选中信息框
    selectionIndicator: false, // 隐藏选中状态

  })
})
</script>

<template>
  <div id="cesiumContainer">

  </div>

</template>

<style scoped>  /*scoped会给每个标签加一个随机的字符串*/
#cesiumContainer{
  width: 100%;
  height: 100%;
  overflow: hidden;
}

/*使用时需要去掉scoped或者直接在index.html的style标签中使用*/
.cesium-viewer-bottom{ /*屏蔽页面左下角的icon*/
  display: none;
}
</style>