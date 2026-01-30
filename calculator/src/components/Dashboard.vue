<script setup>
import { logout, getCurrentUser } from "../auth";
import GoldCalculator from "./GoldCalculator.vue";

const emit = defineEmits(["logout"]);
const user = getCurrentUser();

function signOut() {
  logout();
  emit("logout");
}
</script>

<template>
  <div class="dashboard">
    <!-- Header -->
    <header class="dashboard-header">
      <div>
        <h3>Gold Calculator</h3>
        <small>Logged in as {{ user.email }}</small>
      </div>

      <button class="logout-btn" @click="signOut">Logout</button>
    </header>

    <!-- Main Content -->
    <GoldCalculator />
  </div>
</template>

<style scoped>
.dashboard {
  padding: 16px;
}

/* Gold-themed header */
.dashboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;

  background: linear-gradient(
    90deg,
    #ffd700,
    #ffc107
  ); /* vibrant gold gradient */
  color: #4b2e00; /* dark brownish text for contrast */
  padding: 16px 24px;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(255, 215, 0, 0.3);
}

/* Title and subtitle styling */
.dashboard-header h3 {
  margin: 0;
  font-weight: 700;
  font-size: 1.5rem;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.2);
}

.dashboard-header small {
  font-weight: 500;
  font-size: 0.875rem;
  opacity: 0.85;
}

/* Logout button */
.logout-btn {
  padding: 8px 16px;
  border: none;
  background: #8b6508; /* dark gold/brown */
  color: #fff;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600;
  transition: background-color 0.3s ease;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
}

.logout-btn:hover {
  background: #6b4d06; /* darker on hover */
}
</style>
