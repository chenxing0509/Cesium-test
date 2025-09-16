<script setup lang="ts">
import * as Cesium from 'cesium'
import { onMounted } from "vue";

console.log(Cesium)

onMounted(() => {
  Cesium.Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJmYTg0MDVlYi1jZjlmLTRlNjYtODMyMy0zYjk2M2ExMmU4NGIiLCJpZCI6MzQxNDUwLCJpYXQiOjE3NTc5Mjk4MzN9.P5F5ogwBcVEquoYT9zhtEvF90fzz_xXEPtB-7fh_BvQ';

  const viewer = new Cesium.Viewer("cesiumContainer",{

  })


  //经纬度转笛卡尔
  //返回一个笛卡尔坐标，cesium使用笛卡尔坐标（z轴不是高度）
  const cartesian1 = Cesium.Cartesian3.fromDegrees(110,20,20) //经度 纬度 高度
  const cartesian2 = Cesium.Cartesian3.fromDegrees(110,20,30) //经度 纬度 高度
  console.log(cartesian1,cartesian2)


  //笛卡尔转经纬度
  //1、笛卡尔转弧度坐标
  let cartographic = Cesium.Cartographic.fromCartesian(cartesian1)
  console.log(cartographic)
  //2、弧度转角度（js小数位计算存在误差，精度问题，例如0.1 + 0.2 != 0.3）
  //let lon = 180/Math.PI*cartographic.longitude;
  //let lat = 180/Math.PI*cartographic.latitude;
  let lon = Cesium.Math.toDegrees(cartographic.longitude)
  let lat = Cesium.Math.toDegrees(cartographic.latitude)
  console.log(lon,lat,cartographic.height)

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

</style>