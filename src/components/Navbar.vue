<script setup>

</script>


<template>
<div class="kinds-box">
<div class="kinds"><strong>分类</strong></div>
<div class="kinds">家用电器</div>
<div class="kinds">手机 / 运营商 / 数码</div>
<div class="kinds">电脑 / 办公 / 文具用品</div>
<div class="kinds">家居 / 家具 / 家装 / 厨具</div>
<div class="kinds">男装 / 女装 / 童装 / 内衣</div>
<div class="kinds">美妆 / 个护清洁 / 宠物</div>
<div class="kinds">女鞋 / 箱包 / 钟表 / 珠宝</div>
<div class="kinds">男鞋 / 运动 / 户外</div>
<div class="kinds">房产 / 汽车 / 汽车用品</div>
<div class="kinds">母婴 / 玩具乐器</div>
<div class="kinds">食品 / 酒类 / 生鲜 / 特产</div>
</div>
</template>


<style scoped>  
.kinds-box {
    height: 95%;
    display: flex;
    flex-direction: column;
    background-color: #f5f5f5;  
    border-radius: 18px;
    flex: 1;
    margin: 24px ;          /* 与四周保持间距 */
    align-self: center;
}
.kinds{
    flex: 1;
}
</style>