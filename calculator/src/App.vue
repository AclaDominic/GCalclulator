<script setup>
import { ref } from "vue";
import Login from "./components/Login.vue";
import Register from "./components/Register.vue";
import Dashboard from "./components/Dashboard.vue";
import { getCurrentUser } from "./auth";

const user = ref(getCurrentUser());
const view = ref("login");

function refreshUser() {
  user.value = getCurrentUser();
}
</script>

<template>
  <div class="app-wrapper">
    <div class="app-container">
      <h2 class="app-title">Gold Calculator Demo</h2>

      <Dashboard v-if="user" @logout="refreshUser" />

      <template v-else>
        <Login v-if="view === 'login'" @success="refreshUser" />
        <Register v-if="view === 'register'" />

        <button class="switch-btn" @click="view = view === 'login' ? 'register' : 'login'">
          Switch to {{ view === "login" ? "Register" : "Login" }}
        </button>
      </template>
    </div>
  </div>
</template>

<style scoped>
/* Full page wrapper */
.app-wrapper {
  width: 100%;
  min-height: 100vh;
  background: #fff8dc; /* light gold background */
  display: flex;
  justify-content: center;
  align-items: flex-start; /* align content at top but still centered horizontally */
  padding: 20px 0;
  box-sizing: border-box;
}

/* Container uses 100% width now */
.app-container {
  width: 100%;
  padding: 24px;
  border-radius: 0; /* remove rounded corners since full width */
  background: linear-gradient(90deg, #ffd700, #ffc107);
  box-shadow: 0 4px 12px rgba(255, 215, 0, 0.3);
  text-align: center;
  color: #4b2e00;
  font-family: Arial, sans-serif;
}

/* Title styling */
.app-title {
  margin-bottom: 24px;
  font-size: 2rem;
  font-weight: 700;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.25);
}

/* Switch button styling */
.switch-btn {
  margin-top: 20px;
  padding: 10px 16px;
  background: #8b6508;
  border: none;
  border-radius: 0; /* flat for full width feel */
  color: white;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
  transition: background-color 0.3s ease;
  width: 100%; /* full width button */
}

.switch-btn:hover {
  background: #6b4d06;
}
</style>
