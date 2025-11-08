<script setup>
import { Input, Textarea } from "ant-design-vue";
import Select from "ant-design-vue/es/vc-select";
import { createApp, ref } from "vue";
const obj = ref({
  nested: { count: 0 },
  arr: ["foo", "bar"],
});
function mutateDeeply() {
  obj.value.nested.count++;
  obj.value.arr.push("foo");
}
import { reactive } from "vue";
const state = reactive({ count: 0 });
</script>
<template>
  <button @click="increment">count is:{{ count }}</button>
  <button @click="state.count++">{{ state.count }}</button>
</template>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
}
</style>
