<script setup>


</script>

<template>
<div class="recommend">为你推荐</div>
<div class="product-box">
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
    <div class="product-kinds"></div>
</div>
</template>


<style>
.recommend{
    height: 30px;
    margin-top: 0;
    border-radius: 18px; 
    font-weight: 500; 
    font-size: 25px;
    color: red;
}

.product-box {
    display: grid;                    /* // 使用 CSS Grid 布局 */
    grid-template-columns: repeat(6, 1fr); /* // 创建 6 列，每列等宽 */
    gap: 16px;                        /* // 网格项之间保持 16px 间距 */
    margin: 10px;                 /* // 与上方内容拉开 16px 间距 */
    
}

.product-kinds {
    height: 120px;                    /* // 每个商品块高度 120px */
    border: 1px solid #ddd;         /*   // 1px 灰色描边 */
    border-radius: 12px;             /*  // 四角圆角 12px */
    background: #fafafa;              /* // 背景色浅灰 #fafafa */
}

</style>