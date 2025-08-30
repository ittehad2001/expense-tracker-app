<script setup>
import { ref } from 'vue';
const emit = defineEmits(['add-transaction']);


const title = ref('');
const amount = ref(null);
const type = ref('');

const errorTitle = ref('');
const errorAmount = ref('');
const errorType = ref('');

const handleSubmit = () => {
  errorTitle.value = !title.value ? 'Title is required' : '';
  errorAmount.value = !amount.value || amount.value <= 0 ? 'Amount must be greater than 0' : '';
  errorType.value = !type.value ? 'Select transaction type' : '';

  if (!errorTitle.value && !errorAmount.value && !errorType.value) {
    emit('add-transaction', {
      title: title.value,
      amount: amount.value,
      type: type.value
    });
    title.value = '';
    amount.value = null;
    type.value = '';
  }
};
</script>

<template>
  <div class="card mb-4 p-3">
    <h5>Add New Transaction</h5>
    <form @submit.prevent="handleSubmit">
      <div class="mb-3">
        <label class="form-label">Title</label>
        <input v-model="title" type="text" class="form-control" />
        <small v-if="errorTitle" class="text-danger">{{ errorTitle }}</small>
      </div>
      <div class="mb-3">
        <label class="form-label">Amount</label>
        <input v-model.number="amount" type="number" class="form-control" />
        <small v-if="errorAmount" class="text-danger">{{ errorAmount }}</small>
      </div>
      <div class="mb-3">
        <label class="form-label">Type</label>
        <select v-model="type" class="form-select">
          <option value="">Select Type</option>
          <option value="Income">Income</option>
          <option value="Expense">Expense</option>
        </select>
        <small v-if="errorType" class="text-danger">{{ errorType }}</small>
      </div>
      <button type="submit" class="btn btn-primary">Add</button>
    </form>
  </div>
</template>
