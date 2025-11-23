<script setup>
import { ref, computed, onMounted, watch } from "vue";
const isLoading = ref(false);
const isUpdate = ref(false);
const isValid = ref(false);
const firstName = ref("");
const lastName = ref("");
const email = ref("");
const error = ref({});

const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`;
});

const updateProfile = async () => {
  isLoading.value = true;
  await new Promise((resolve) => setTimeout(resolve, 2000));
  isLoading.value = false;
  isUpdate.value = true;
};

const validateName = (name) => {
  const re = /\d/;
  return !re.test(name);
};

const validateEmail = (email) => {
  return email.includes("@");
};

watch([firstName, lastName, email], () => {
  isValid.value = true;
  isUpdate.value = false;
  error.value = {};

  if (!validateName(firstName.value)) {
    isValid.value = false;
    error.value.firstName = "First name is invalid";
  }
  if (!validateName(lastName.value)) {
    isValid.value = false;
    error.value.lastName = "Last name is invalid";
  }
  if (!validateEmail(email.value)) {
    isValid.value = false;
    error.value.email = "Email is invalid";
  }
});

onMounted(() => {
  firstName.value = "John";
  lastName.value = "Doe";
  email.value = "test@gmail.com";
});
</script>

<template>
  <div class="container">
    <div>
      <div>Full Name : {{ fullName }}</div>
      <div>Email : {{ email }}</div>
    </div>
    <br />
    <div>
      <div>Firstname :</div>
      <div><input type="text" v-model="firstName" /></div>
      <div class="error">{{ error.firstName }}</div>
    </div>
    <div>
      <div>Lastname :</div>
      <div><input type="text" v-model="lastName" /></div>
      <div class="error">{{ error.lastName }}</div>
    </div>
    <div>
      <div>Email :</div>
      <div><input type="text" v-model="email" /></div>
      <div class="error">{{ error.email }}</div>
    </div>
    <div v-if="isLoading" class="loading">Loding...</div>
    <br />
    <div>
      <button :disabled="!isValid" @click="updateProfile()">
        Update Profile
      </button>
    </div>
    <div v-if="isUpdate" class="loading">Update Profile Success</div>
  </div>
</template>

<style>
.container {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  max-width: 320px;
  margin: 0 auto;
}
.container > div {
  width: 100%;
}
button {
  width: 100%;
  height: 25px;
}
input {
  width: 100%;
  height: 30px;
}
.loading {
  background-color: aliceblue;
  width: 100%;
  padding: 20px;
  box-sizing: border-box;
  margin: 10px 0;
}
.error {
  color: red;
}
</style>
