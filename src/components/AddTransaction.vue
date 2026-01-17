<script setup>
import { ref, defineEmits } from 'vue';

const text = ref('');
const amount = ref('');

const emit = defineEmits(['transactionSubmitted']);

const onSubmit = () => {
  if (!text.value || !amount.value) {
    alert('Please add a text and amount');
    return;
  }

  const transactionData = {
    text: text.value,
    amount: parseFloat(amount.value),
  };

  emit('transactionSubmitted', transactionData);

  text.value = '';
  amount.value = '';
};
</script>

<template>
  <div class="add-transaction">
    <h3>Add New Transaction</h3>
    <div class="divider"></div>
    <form id="form" @submit.prevent="onSubmit">
      <div class="form-control">
        <label for="text">Description</label>
        <input type="text" id="text" v-model="text" placeholder="Enter description..." />
      </div>
      <div class="form-control">
        <label for="amount">
          Amount
          <span class="hint">(negative - expense, positive - income)</span>
        </label>
        <input type="number" step="0.01" id="amount" v-model="amount" placeholder="Enter amount..." />
      </div>
      <button class="btn">
        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
        Add Transaction
      </button>
    </form>
  </div>
</template>

<style scoped>
h3 {
  margin-bottom: 0.5rem;
  font-size: 1.1rem;
}

.divider {
  height: 1px;
  background: var(--glass-border);
  margin-bottom: 1.5rem;
}

.form-control {
  margin-bottom: 1.25rem;
}

.hint {
  font-weight: 400;
  font-size: 0.75rem;
  opacity: 0.7;
  margin-left: 0.25rem;
}

.btn {
  margin-top: 0.5rem;
}
</style>
