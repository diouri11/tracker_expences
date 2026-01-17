<script setup>
import { defineProps, defineEmits } from 'vue';

const props = defineProps({
  transactions: {
    type: Array,
    required: true,
  },
});

const emit = defineEmits(['transactionDeleted']);

const deleteTransaction = (id) => {
  emit('transactionDeleted', id);
};
</script>

<template>
  <div class="transactions">
    <h3>History</h3>
    <div class="divider"></div>
    
    <ul id="list" class="list">
      <li 
        v-for="transaction in props.transactions" 
        :key="transaction.id" 
        :class="transaction.amount < 0 ? 'minus' : 'plus'"
      >
        <div class="transaction-info">
          <span class="text">{{ transaction.text }}</span>
          <span class="amount">
            {{ transaction.amount < 0 ? '-' : '+' }}${{ Math.abs(transaction.amount).toFixed(2) }}
          </span>
        </div>
        <button class="delete-btn" @click="deleteTransaction(transaction.id)">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"></path><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"></path><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"></path><line x1="10" y1="11" x2="10" y2="17"></line><line x1="14" y1="11" x2="14" y2="17"></line></svg>
        </button>
      </li>
      <li v-if="props.transactions.length === 0" class="empty">
        No transactions yet
      </li>
    </ul>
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
  margin-bottom: 1rem;
}

.list {
  list-style-type: none;
  padding: 0;
  margin-bottom: 40px;
}

.list li {
  background: var(--glass);
  border: 1px solid var(--glass-border);
  color: var(--text-main);
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: relative;
  padding: 0.875rem 1rem;
  margin: 0.75rem 0;
  border-radius: 12px;
  transition: all 0.3s ease;
  overflow: hidden;
}

.list li:hover {
  background: rgba(255, 255, 255, 0.05);
}

.list li.plus {
  border-right: 4px solid var(--income);
}

.list li.minus {
  border-right: 4px solid var(--expense);
}

.transaction-info {
  display: flex;
  flex-direction: column;
}

.text {
  font-weight: 500;
  font-size: 1rem;
}

.amount {
  font-size: 0.8125rem;
  color: var(--text-muted);
}

.delete-btn {
  background: transparent;
  border: 0;
  color: var(--text-muted);
  cursor: pointer;
  padding: 0.5rem;
  line-height: 0;
  transition: all 0.2s;
  border-radius: 8px;
}

.delete-btn:hover {
  background: rgba(239, 68, 68, 0.1);
  color: var(--expense);
}

.empty {
  text-align: center;
  color: var(--text-muted);
  font-size: 0.875rem;
  padding: 2rem 0 !important;
  border-style: dashed !important;
}
</style>
