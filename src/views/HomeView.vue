<script setup>
  import Search from '@/components/Search.vue';
  import Navbar from '@/components/Navbar.vue';
  import Carousel from '@/components/Carousel.vue';
  import Featured from '@/components/Featured.vue';
  import Product from '@/components/Product.vue';
</script>


<template>
<!-- 搜索栏开始 -->
<div class="search-bar">
  <Search />
</div>
<!-- 搜索栏结束 -->

<!-- 导航栏-轮播图-精选栏开始 -->
  <div class="my-box">
      <Navbar />
      <Carousel />
      <Featured />
  </div>
<!-- 导航栏-轮播图-精选栏结束 -->

 <!-- 商品栏开始 -->
  <div class="product">
    <Product />
  </div>
 <!-- 商品栏结束 -->
</template>


<style scoped>
/* 搜索栏盒子 */
.search-bar {
  border: red solid 1px;
  position: fixed;
  top: 0;   /* 向上移动300px */
  left: 0;  /* 向右移动100px */
  height: 100px;
  width: 100vw;
  z-index: 100;            /* 保证在最上层 */
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: white;
  box-shadow: 0 8px 24px rgba(176, 116, 116, 0.92); /* 阴影 */
}
/* 搜索栏下方弹性盒子样式 */
.my-box {
    display: flex;
    width: 1400px;
    height: 500px;
    margin-top: 140px; /* 与搜索栏间距 */
    margin-left: auto;
    margin-right: auto; /* 水平居中 */
    border: red solid 1px;
    border-radius: 18px;           /* 圆角 */
    box-shadow: 0 8px 24px rgba(176, 116, 116, 0.92); /* 阴影 */
    background: #fff;
}

/* 商品栏盒子样式 */
.product {
    display: flex;
    width: 1400px;
    height: 1200px;
    margin-top: 40px; /* 与搜索栏下方盒子间距 */
    margin-left: auto;
    margin-right: auto; /* 水平居中 */
    border: red solid 1px;
    border-radius: 18px;           /* 圆角 */
    box-shadow: 0 8px 24px rgba(176, 116, 116, 0.92); /* 阴影 */
    background: #fff;
    flex-direction: column;
}
</style>