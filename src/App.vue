<template>
  <div id="app">
    <nav>
      <router-link to="/incomes">Доходы</router-link> |
      <router-link to="/orders">Заказы</router-link> |
      <router-link to="/sales">Продажи</router-link> |
      <router-link to="/stocks">Акции</router-link>
    </nav>

    <router-view /> <!-- сюда подгружается текущая страница -->
  </div>
</template>

<script setup>
// Ничего не нужно импортировать, кроме стилей, если надо
</script>

<style scoped>
nav {
  padding: 1em;
  background-color: #f5f5f5;
  margin-bottom: 1em;
}
nav a {
  margin-right: 1em;
  text-decoration: none;
  color: #42b883;
}
nav a.router-link-active {
  font-weight: bold;
  color: #35495e;
}
</style>
