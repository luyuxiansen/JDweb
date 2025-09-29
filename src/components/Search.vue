<script setup>

</script>


<template>
<div class="search1">
    <input
      type="text"
      placeholder="搜索商品、品牌、类目"
      class="search-input"
    />
    <button class="search-btn">搜索</button>
    </div>
    <div class="search-links">
  <a href="">煤气灶</a>&nbsp;
  <a href="">录音笔</a>&nbsp;
  <a href="">备件库</a>&nbsp;
  <a href="">安全座椅</a>&nbsp;
  <a href="">夺宝岛</a>&nbsp;
  <a href="">酸辣粉</a>&nbsp;
  <a href="">篮球服</a>&nbsp;
  <a href="">办公桌</a>&nbsp;
  <a href="">儿童水杯</a>&nbsp;
  <a href="">监控摄像头</a>&nbsp;
  <a href="">护目镜</a>
  </div>
</template>


<style scoped>  

/* 搜索栏的样式 */
.search1,
.search-links {
  flex: 1;            /* 上下等分 */
  display: flex;
  align-items: center;
  justify-content: center;
}
.search-input {
    
  width: 600px;
  height: 36px;
  border: 2px solid red;
  border-radius: 18px 0 0 18px;
  padding: 0 16px;
  font-size: 16px;
  outline: none;
}
.search-btn {
  height: 40px;
  border: 2px solid red;
  border-left: none;
  border-radius: 0 18px 18px 0;
  background: #e4393c;
  color: #fff;
  font-size: 16px;
  padding: 0 24px;
  cursor: pointer;
  transition: background 0.2s;
}
.search-btn:hover {
  background: #c40000;
}
</style>