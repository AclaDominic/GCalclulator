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
  <div style="max-width: 100%; margin: auto">
    <h2>Gold Calculator Demo</h2>

    <Dashboard v-if="user" @logout="refreshUser" />

    <template v-else>
      <Login v-if="view === 'login'" @success="refreshUser" />
      <Register v-if="view === 'register'" />

      <button @click="view = view === 'login' ? 'register' : 'login'">
        Switch to {{ view === "login" ? "Register" : "Login" }}
      </button>
    </template>
  </div>
</template>
