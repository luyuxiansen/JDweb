<script setup>
import { useRouter } from 'vue-router'
import { ref } from 'vue'


const router = useRouter()
const username = ref('')
const password = ref('')

function handleLoginSuccess() {
  // 登录成功后跳转到主页面（比如首页）
  router.push({ name: 'home' }) // 或 router.push('/')
}

function handleLogin() {
  // 这里只做简单演示，实际开发中请加上表单校验和安全处理
  if (username.value && password.value) {
    handleLoginSuccess();
    alert(`恭喜你登陆成功！\n用户名：${username.value}\n密码：${password.value}`)
    // 这里可以调用接口进行登录
  }
}
</script>

<template>
  <form class="login-form" @submit.prevent="handleLogin">
    <h2>登录</h2>
    <div>
      <label for="username">用户名：</label>
      <input id="username" v-model="username" type="text" required />
    </div>
    <div>
      <label for="password">密码：</label>
      <input id="password" v-model="password" type="password" required />
    </div>
    <button type="submit">登录</button>
  </form>
</template>

<style>
.login-form {
  max-width: 300px;
  margin: 80px auto;
  padding: 24px;
  border: 1px solid red;
  border-radius: 8px;
  background: white;
}
.login-form h2 {
  text-align: center;
  margin-bottom: 16px;
}
.login-form div {
  margin-bottom: 12px;
}
.login-form label {
  display: inline-block;
  width: 60px;
}
.login-form input {
  width: 200px;
  padding: 6px;
  border: 1px solid white;
  border-radius: 4px;
}
.login-form button {
  width: 100%;
  padding: 8px;
  background: red;
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: 16px;
}

</style>