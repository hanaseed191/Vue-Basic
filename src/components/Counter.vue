<script setup>
import { ref, defineProps, onMounted } from "vue";
const count = ref(0);
const incrementCounter = () => {
  count.value++;
};
const message = ref("");
defineProps({
  messageText: String,
  changeMessage: Function,
});

onMounted(() => {
  console.log("App Counter");
});
</script>

<template>
  <div>Hello, {{ messageText }}</div>
  <div>
    <input type="text" v-model="message" />
    <button @click="changeMessage(message)">Change Message</button>
  </div>
  <button @click="incrementCounter">Click {{ count }}</button>
</template>
