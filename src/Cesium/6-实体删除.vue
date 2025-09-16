<script setup lang="ts">
import * as Cesium from 'cesium'
import { onMounted } from "vue";
import {Color} from "cesium";

let viewer,point,point1,point2,blueList = []

onMounted(() => {
  Cesium.Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJmYTg0MDVlYi1jZjlmLTRlNjYtODMyMy0zYjk2M2ExMmU4NGIiLCJpZCI6MzQxNDUwLCJpYXQiOjE3NTc5Mjk4MzN9.P5F5ogwBcVEquoYT9zhtEvF90fzz_xXEPtB-7fh_BvQ';

  viewer = new Cesium.Viewer("cesiumContainer", {})

  point = viewer.entities.add({
    id: 'point',
    position: Cesium.Cartesian3.fromDegrees(121,30),
    point: {
      color: Cesium.Color.BLUE,
      pixelSize:20,
    }
  })

  blueList.push(point)

  point1 = viewer.entities.add({
    position: Cesium.Cartesian3.fromDegrees(121.0001,30),
    point: {
      color: Cesium.Color.BLUE,
      pixelSize:20,
    }
  })

  blueList.push(point1)

  point2 = viewer.entities.add({
    position: Cesium.Cartesian3.fromDegrees(121.0002,30),
    point: {
      color: Cesium.Color.RED,
      pixelSize:20,
    }
  })
  viewer.zoomTo(point)

})

const toDel = () =>{
  // 直接删除
  // viewer.entities.remove(point)

  // 删除所有
  // viewer.entities.removeAll()

  // 通过id删除
  // viewer.entities.removeById('point')

  // 先拿后删
  // const entity = viewer.entities.getById('point') //通过id获取
  // viewer.entities.remove(entity)

  // 分类删除
  blueList.forEach(item=>{
    viewer.entities.remove(item)
  })
  blueList = [] // 清空数组
}
</script>

<template>
  <div id="cesiumContainer">
  </div>
  <button @click = "toDel">删除</button>

</template>

<style scoped>  /*scoped会给每个标签加一个随机的字符串*/
#cesiumContainer{
  width: 100%;
  height: 100%;
  overflow: hidden;
}

button{
  position: absolute;
  top: 50px;
  left: 50px;
  z-index: 999;
}
</style>
