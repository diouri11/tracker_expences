<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  total: {
    type: Number,
    required: true,
  },
});
</script>

<template>
  <div class="balance-container">
    <label>YOUR BALANCE</label>
    <h1 id="balance" :class="{ 'text-expense': props.total < 0 }">${{ props.total.toFixed(2) }}</h1>
  </div>
</template>

<style scoped>
.balance-container {
  margin-bottom: 1.5rem;
}

h1 {
  font-size: 2.5rem;
  margin: 0.25rem 0;
  transition: color 0.3s ease;
}

label {
  letter-spacing: 0.1em;
}
</style>
