<script setup lang="ts">
import Login from '../components/Login.vue'
</script>


<template>
  <div class="login-box">
<!-- 标语开始 -->   
<div class="login-welcome">
  <h1>欢迎登录京东购物平台</h1>
  <h3>发现更多，享受购物乐趣！</h3>
</div>
<!-- 标语结束 -->
 
<!-- 登录表单开始 -->
<div class="form">
  <Login />
  </div>
 <!-- 登录表单结束 -->
  </div>
</template>


<style scoped>
/* 弹性盒子模型布局一分为二 */
.login-box {
  background-color: white;
  display: flex;
  border: red solid 1px;
  width: 70%;
  height: 450px;
  margin: 120px auto;
  margin-left: 200px;
  border-radius: 18px; 
  box-shadow: 0 8px 24px rgba(176, 116, 116, 0.92); /* 阴影 */
}

.login-welcome {
  flex: 1;
  color: red;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.form {
  flex: 1;
}
/* 登录界面的样式 */

</style>