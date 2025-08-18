<template>
  <div class="container">
    <h1>用户信息展示</h1>
    <h2 v-if="!userlist.length">正在加载，请稍后</h2>
    <ul class="main" v-else>
      <li v-for="user in userlist" :key="user.id">
        <div class="inf">
          <div class="avatar">
            <img :src="user.avatar" alt="">
          </div>
          <div class="name">{{ user.name }}</div>
          <div class="email">{{ user.email }}</div>
        </div>
      </li>
    </ul>
  </div>
</template>
<script setup>
import { reactive, onMounted } from 'vue';
let userlist = reactive([])
onMounted(() => {
  fetch("https://m1.apifoxmock.com/m1/3943841-3579246-default/user-list")
    .then((response) => {
      if (!response.ok) {
        throw new Error(`响应失败，状态码: ${response.status}`);
      }
      return response.json()
    })
    .then((data) => {
      Object.assign(userlist, data.data.users)
    }).catch(error => {
      console.error('请求失败:', error);
    })
})


</script>

<style scoped>
.container {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.h1 {
  margin: 0 auto;
}

.main {
  display: flex;
  justify-content: space-between;
  margin-top: 20px;
  justify-content: center;
  align-items: center;
}

.inf {
  width: 300px;
  height: 200px;
  border-radius: 10px;
  border: 2px solid gainsboro;
  margin-left: 20px;
  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
  align-items: center;
  background-color: #fff;
}

.avatar {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  overflow: hidden;
}

.avatar img {
  width: 100%;
  height: 100%;
}

.name {
  font-weight: bold;
}
</style>
