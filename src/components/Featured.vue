<script setup>

</script>


<template>
    
<div class="featured-box">
<div class="featured">国家补贴<br>惠享正品</div>
<div class="featured">精致美妆<br>品质之选</div>
<div class="featured">超值百货<br>省心省钱</div>
<div class="featured">品质五金<br>超值特惠</div>
</div>
</template>


<style scoped>  
.featured-box {
    height: 95%;
    display: flex;
    flex-direction: column;
    margin:24px;
    flex: 1;  
    align-self: center;  
}
.featured{
    flex: 1;
    border: red solid 2px;
    background-color: white;
    border-radius: 18px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    font-weight: 600;
    font-size: 20px;
    margin: 7px ; 
}
</style>