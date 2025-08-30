<script setup>
import { ref, computed } from 'vue';
const emit = defineEmits(['delete-transaction']);


const props = defineProps({
  transactions: Array
});

const filterType = ref('All');

const filteredTransactions = computed(() => {
  if (filterType.value === 'All') return props.transactions;
  return props.transactions.filter(t => t.type === filterType.value);
});

const deleteTransaction = (index) => {
  emit('delete-transaction', index);
};
</script>

<template>
  <div>
    <h5 class="mb-3">Transactions</h5>

    <div class="mb-3">
      <button class="btn btn-outline-primary me-2" @click="filterType='All'">All</button>
      <button class="btn btn-outline-success me-2" @click="filterType='Income'">Income</button>
      <button class="btn btn-outline-danger" @click="filterType='Expense'">Expense</button>
    </div>

    <table class="table table-bordered text-center">
      <thead class="table-light">
        <tr>
          <th>#</th>
          <th>Title</th>
          <th>Amount</th>
          <th>Type</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-if="filteredTransactions.length === 0">
          <td colspan="5">No transactions recorded yet.</td>
        </tr>
        <tr v-for="(transaction, index) in filteredTransactions" :key="index">
          <td>{{ index + 1 }}</td>
          <td>{{ transaction.title }}</td>
          <td :class="{
                'text-success': transaction.type==='Income',
                'text-danger fw-bold': transaction.type==='Expense' && transaction.amount>=500,
                'text-danger': transaction.type==='Expense' && transaction.amount<500
              }">
            {{ transaction.amount }}
          </td>
          <td>{{ transaction.type.toUpperCase() }}</td>
          <td>
            <button class="btn btn-sm btn-danger" @click="deleteTransaction(index)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
