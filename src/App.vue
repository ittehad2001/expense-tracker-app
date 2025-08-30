<script setup>
import { ref, onMounted } from 'vue';
import AddTransaction from './components/AddTransaction.vue';
import TransactionList from './components/TransactionList.vue';

const transactions = ref([]);

// Load from localStorage
onMounted(() => {
  const saved = localStorage.getItem('transactions');
  if (saved) transactions.value = JSON.parse(saved);
});

const addTransaction = (transaction) => {
  transactions.value.push(transaction);
  localStorage.setItem('transactions', JSON.stringify(transactions.value));
};

const deleteTransaction = (index) => {
  transactions.value.splice(index, 1);
  localStorage.setItem('transactions', JSON.stringify(transactions.value));
};
</script>

<template>
  <div class="container mt-5">
    <h2 class="text-center mb-4">Expense Tracker</h2>
    <AddTransaction @add-transaction="addTransaction" />
    <TransactionList :transactions="transactions" @delete-transaction="deleteTransaction" />
  </div>
</template>

<style scoped>
.container {
  max-width: 800px;
}
</style>
