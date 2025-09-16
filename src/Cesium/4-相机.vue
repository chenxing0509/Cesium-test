<script setup lang="ts">
import * as Cesium from 'cesium'
import { onMounted } from "vue";

console.log(Cesium)

onMounted(() => {
  Cesium.Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJmYTg0MDVlYi1jZjlmLTRlNjYtODMyMy0zYjk2M2ExMmU4NGIiLCJpZCI6MzQxNDUwLCJpYXQiOjE3NTc5Mjk4MzN9.P5F5ogwBcVEquoYT9zhtEvF90fzz_xXEPtB-7fh_BvQ';

  const viewer = new Cesium.Viewer("cesiumContainer",{})

  const position = Cesium.Cartesian3.fromDegrees(110,20,20000)

  /*
  // 1、setView通过定义相机目的地（方向），直接跳转到目的地
  viewer.camera.setView({
    destination: position, //定相机坐标位置
    orientation:{
      //默认（0，-90，0）
      heading:Cesium.Math.toDegrees(0), //y
      pitch:Cesium.Math.toDegrees(0), //x
     roll:Cesium.Math.toDegrees(0)  //z
    }
  }) //传入笛卡尔坐标
  */

  /*
  // 2、flyTo快速切换视角，带飞行动画，可修改飞行时长
  viewer.camera.flyTo({
    destination: position,
      orientation:{
        //默认（0，-90，0）
        heading:Cesium.Math.toDegrees(0), //y
        pitch:Cesium.Math.toDegrees(0), //x
       roll:Cesium.Math.toDegrees(0)  //z
    },
    duration: 3, //飞行时间,单位s
  })
  */

  // 3、lookAt将视角固定在设置的点位上面，无法改变位置
  const position2 = Cesium.Cartesian3.fromDegrees(110,20)
  viewer.camera.lookAt(
      position2,
      new Cesium.HeadingPitchRange(
          Cesium.Math.toDegrees(0),
          Cesium.Math.toDegrees(-90),
          20000 //高度
      )
  )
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
