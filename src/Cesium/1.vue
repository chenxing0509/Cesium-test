<script setup lang="ts">
import * as Cesium from 'cesium'
import { onMounted } from "vue";

console.log(Cesium)

onMounted(() => {
  Cesium.Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJmYTg0MDVlYi1jZjlmLTRlNjYtODMyMy0zYjk2M2ExMmU4NGIiLCJpZCI6MzQxNDUwLCJpYXQiOjE3NTc5Mjk4MzN9.P5F5ogwBcVEquoYT9zhtEvF90fzz_xXEPtB-7fh_BvQ';

  //ArcGIS影像图层
  const esri = new Cesium.ArcGisMapServerImageryProvider({
    url:"https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer",
    enablePickFeatures: false,
  })
  //viewer是所有API的开始
  const viewer = new Cesium.Viewer("cesiumContainer",{
    imageryProvider: esri, //自定义，默认使用谷歌影像图层
    terrainProvider: Cesium.createWorldTerrain({
      requestVertexNormals: false,
      requestWaterMask: false, //水面特效
    }) //创建世界地形
  })
})
</script>

<template>
  <div id="cesiumContainer">

  </div>

</template>

<style scoped>
#cesiumContainer{
  width: 100%;
  height: 100%;
  overflow: hidden;
}
</style>