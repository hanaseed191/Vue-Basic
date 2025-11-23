<script setup>
import { ref, watch, reactive, watchEffect } from "vue";
const formData = reactive({
  firstname: "",
  lastname: "",
});
const fullname = ref("");

watchEffect(() => {
  console.log(`formData form watchEffect", ${formData}`);
  fullname.value = `${formData.firstname} ${formData.lastname}`;
});

watch(
  formData,
  (newForm, oldForm) => {
    console.log(`formData form watch", ${formData}`);
  },
  { immediate: true }
);
</script>

<template>
  <div>
    <div>Fullname: {{ fullname }}</div>
    <div>Firstname <input type="text" v-model="formData.firstname" /></div>
    <div>Lastname <input type="text" v-model="formData.lastname" /></div>
  </div>
</template>
