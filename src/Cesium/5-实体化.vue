<script setup lang="ts">
import * as Cesium from 'cesium'
import { onMounted } from "vue";
import {Color} from "cesium";

console.log(Cesium)

onMounted(() => {
  Cesium.Ion.defaultAccessToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJmYTg0MDVlYi1jZjlmLTRlNjYtODMyMy0zYjk2M2ExMmU4NGIiLCJpZCI6MzQxNDUwLCJpYXQiOjE3NTc5Mjk4MzN9.P5F5ogwBcVEquoYT9zhtEvF90fzz_xXEPtB-7fh_BvQ';

  const viewer = new Cesium.Viewer("cesiumContainer", {
    infoBox: false, // 右侧选中信息框
    selectionIndicator: false, // 隐藏选中状态
  })

  // 实体 entity
  /*
  // 写法一
  const point = new Cesium.Entity({ //实体化
    position: Cesium.Cartesian3.fromDegrees(120, 30),
    point: {
      pixelSize:20, //像素点大小
      color:Cesium.Color.BLUE,
    }
  })

  viewer.entities.add(point) //添加一个点的实体
  viewer.zoomTo(point)
  */

  // 写法二（推荐）
  const point2 = viewer.entities.add({
    id:'point',
    position:Cesium.Cartesian3.fromDegrees(121,30),
    point: {
      pixelSize:20, //像素点大小
      color:Cesium.Color.BLUE,
    }
  })

  // 标注（广告牌）
  const billboard = viewer.entities.add({
    position:Cesium.Cartesian3.fromDegrees(116,40,10),
    billboard: {
      image: './src/assets/玉器_2.svg',
      scale: 0.3,
      color: Cesium.Color.YELLOW, // 改变标注颜色
    }
  })

  // 标题
  const label = viewer.entities.add({
    position: Cesium.Cartesian3.fromDegrees(112,30),
    label: {
      text: 'Cesium',
      fillColor: Cesium.Color.BLUE,
      showBackground: true, // 显示背景
      backgroundColor: new Cesium.Color(255,255,0),// 使用RGB实例化一个颜色
    }
  })

  // 线
  const polyline = viewer.entities.add({
    polyline:{
      //笛卡尔坐标系数组，这里是三个点
      positions: Cesium.Cartesian3.fromDegreesArray([120,20,121,20,121,20.5]),
      width: 10,
      material: Cesium.Color.YELLOW, //修改线的颜色
    }
  })
  console.log(Cesium.Cartesian3.fromDegreesArray([120,20,121,20,121,20.5]))

  // 多边形
  const polygon = viewer.entities.add({
    polygon: {
      hierarchy: {
        positions: Cesium.Cartesian3.fromDegreesArray([115,30,118,30,119,25,105,20]),
      },
      material: Cesium.Color.YELLOWGREEN,
      height: 100000, // 底面距离地面的距离
      extrudedHeight: 200000, // 顶面和底面之间的距离
      outline: true, // 外线显示
      outlineColor: Cesium.Color.WHITE, // 外线颜色
      fill: false, //是否填充（默认为true）
    }
  })

  // 盒子
  const box = viewer.entities.add({
    position: Cesium.Cartesian3.fromDegrees(119,30,3000),
    box: {
      dimensions:new Cesium.Cartesian3(2000,1000,3000), // 长宽高
      material: Cesium.Color.BISQUE,
    }
  })

  // 椭圆
  const ellipse = viewer.entities.add({
    position: Cesium.Cartesian3.fromDegrees(118,30),
    ellipse: {
      semiMajorAxis: 500, // 半长轴
      semiMinorAxis: 300, // 半短轴
      material: Cesium.Color.AQUA,
      rotation: Math.PI / 5, // 选择角度，从北方向逆时针旋转
    }
  })

  //
  const rectangle = viewer.entities.add({
    rectangle: {
      coordinates: Cesium.Rectangle.fromDegrees(120,40,123,45),
      extrudedHeight: 20000, //突出面距离地表高度
      material: './src/assets/vue.svg' //使用图片填充
    }
  })
  viewer.zoomTo(rectangle)

  //组合实体
  const entity = viewer.entities.add({
    position: Cesium.Cartesian3.fromDegrees(120,30,100),
    billboard: {
      image: "./src/assets/玉器_2.svg",
      scale: 0.3,
      color: Cesium.Color.RED,
    },
    polyline: {
      positions: Cesium.Cartesian3.fromDegreesArrayHeights([120,30,0,120,30,100]),
      material: Cesium.Color.AQUA,
    },
    label: {
      text:"xxxx",
      font:'13px',
      fillColor: Cesium.Color.BISQUE,
      pixelOffset: new Cesium.Cartesian2(0,-40)
    },

  })

  console.log(viewer.entities)
  console.log(entity)
  viewer.zoomTo(entity)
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