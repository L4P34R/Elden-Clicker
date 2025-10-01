<template>
  <section id = "app">
    <MainPage/>
  </section>
</template>

<script>
import MainPage from '@/components/MainPage.vue'

export default {
  name: 'App',
  components: {
    MainPage
  }
}
</script>

<style>
/* Global font and background */
body, html, #app {
  height: 100%;
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
  background-attachment: fixed;
  background-size: cover;
  color: #333;
}
</style>
