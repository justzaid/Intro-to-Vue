<script setup>
  import MyComponent from './components/MyComponent.vue';
  import MySecondComponent from './components/MySecondComponent.vue';
  import MyThirdComponent from './components/MyThirdComponent.vue';
</script>

<template>
  <div>
    <h1>My New Vue App</h1>
    <MyComponent msg="Hello world!"/>
    <MySecondComponent value="100"/>
    <MyThirdComponent message="Keep going, you did great!" nextMessage="Next ->"/>
  </div>
</template>

<style scoped>

</style>