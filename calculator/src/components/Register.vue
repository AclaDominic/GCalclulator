<script setup>
import { ref } from "vue";
import { register } from "../auth";

const email = ref("");
const password = ref("");
const error = ref("");

function submit() {
  try {
    register(email.value, password.value);
    alert("Registered successfully!");
    email.value = "";
    password.value = "";
    error.value = "";
  } catch (err) {
    error.value = err.message;
  }
}
</script>

<template>
  <div class="auth-container">
    <h3>Register</h3>
    <input v-model="email" placeholder="Email" type="email" />
    <input v-model="password" type="password" placeholder="Password" />
    <button @click="submit">Register</button>
    <p class="error-msg">{{ error }}</p>
  </div>
</template>

<style scoped>
.auth-container {
  max-width: 400px;
  margin: 20px auto;
  padding: 24px;
  border-radius: 8px;
  background: linear-gradient(90deg, #ffd700, #ffc107);
  box-shadow: 0 4px 8px rgba(255, 215, 0, 0.3);
  color: #4b2e00;
  font-family: Arial, sans-serif;
  text-align: center;
}

.auth-container h3 {
  margin-bottom: 20px;
  font-weight: 700;
  font-size: 1.8rem;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.2);
}

.auth-container input {
  width: 100%;
  padding: 10px 12px;
  margin-bottom: 16px;
  font-size: 1rem;
  border: 1px solid #bfa600;
  border-radius: 4px;
  box-sizing: border-box;
  outline-color: #ffd700;
  transition: border-color 0.3s ease;
}

.auth-container input:focus {
  border-color: #ffec3d;
  box-shadow: 0 0 8px #ffec3d;
}

.auth-container button {
  width: 100%;
  padding: 10px 0;
  background: #8b6508;
  border: none;
  border-radius: 6px;
  color: white;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
  transition: background-color 0.3s ease;
}

.auth-container button:hover {
  background: #6b4d06;
}

.error-msg {
  margin-top: 12px;
  color: #a12b2b;
  font-weight: 600;
  min-height: 1.2em;
}
</style>
