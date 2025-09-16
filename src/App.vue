<script setup lang="ts">
import * as Cesium from 'cesium'
import { onMounted } from "vue";
import {Color} from "cesium";

let viewer

onMounted(() => {
  Cesium.Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJmYTg0MDVlYi1jZjlmLTRlNjYtODMyMy0zYjk2M2ExMmU4NGIiLCJpZCI6MzQxNDUwLCJpYXQiOjE3NTc5Mjk4MzN9.P5F5ogwBcVEquoYT9zhtEvF90fzz_xXEPtB-7fh_BvQ';

  // CallbackProperty 生成一个动态实体
  let lon,lat,num = 0
  let isPositionFixed = false; // 添加标志位

  viewer = new Cesium.Viewer("cesiumContainer", {})

  let line = viewer.entities.add({
    polyline: {
      positions: new Cesium.CallbackProperty(() => {
        // if (isPositionFixed) {
          // 如果已经固定位置，返回最后一次计算的值
        //   return Cesium.Cartesian3.fromDegreesArray([120, 30, 121, 31]);
        //   }
        console.log(1)
        num += 0.005
        lon= 120 + num
        lat = 30 + num
        if (lon < 121) {
          return Cesium.Cartesian3.fromDegreesArray([120, 30, lon, lat]) //121，31
        } else {
          // 给positions赋值一个新的对象，不再需要CallbackProperty重新提供
          // isPositionFixed = true;
          // return Cesium.Cartesian3.fromDegreesArray([120, 30, 121, 31]);
          line.polyline.positions = Cesium.Cartesian3.fromDegreesArray([120, 30, 121,31])
        }
      },false),
      width: 5,
      material: Cesium.Color.YELLOW,
    }
  })

  // viewer.zoomTo(line)

})



const toDel = () =>{

}
</script>

<template>
  <div id="cesiumContainer">
  </div>
  <button>删除</button>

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
