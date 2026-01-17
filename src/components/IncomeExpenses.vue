<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  income: {
    type: Number,
    required: true,
  },
  expenses: {
    type: Number,
    required: true,
  },
});
</script>

<template>
  <div class="card inc-exp-container">
    <div>
      <label>INCOME</label>
      <p id="money-plus" class="money text-income">+${{ props.income.toFixed(2) }}</p>
    </div>
    <div class="separator"></div>
    <div>
      <label>EXPENSE</label>
      <p id="money-minus" class="money text-expense">-${{ Math.abs(props.expenses).toFixed(2) }}</p>
    </div>
  </div>
</template>

<style scoped>
.inc-exp-container {
  display: flex;
  justify-content: space-around;
  text-align: center;
  align-items: center;
}

.money {
  font-size: 1.25rem;
  font-weight: 600;
  margin: 0.25rem 0;
}

.separator {
  width: 1px;
  height: 40px;
  background: var(--glass-border);
}

label {
  margin-bottom: 0.25rem;
}
</style>
