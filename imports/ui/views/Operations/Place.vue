<template>
  <section class="container px-2 mx-auto">
    <div class="flex items-center gap-x-3">
      <h2 class="text-lg font-medium text-gray-800 dark:text-white">Place Orders</h2>
      <span class="px-3 py-0 text-xs text-blue-600 bg-blue-100 rounded-full dark:bg-gray-800 dark:text-blue-400">
        {{ orders.length }} orders
      </span>
    </div>

    <!-- Add Order Button -->
    <div class="my-6 flex">
      <button @click="openModal"
        class="px-6 py-2 mx-auto tracking-wide text-white capitalize transition-colors duration-300 transform bg-blue-600 rounded-md hover:bg-blue-500 focus:outline-none focus:ring focus:ring-blue-300 focus:ring-opacity-80">
        Add Order
      </button>
    </div>

    <!-- Search Input -->
    <div class="my-4 flex flex-col sm:flex-row sm:justify-end sm:items-center gap-2">
      <div class="relative w-full sm:w-80">
        <input v-model="searchName" type="text" placeholder="Search by name..." class="block w-full pl-10 pr-4 py-2 text-sm text-gray-700 bg-white border border-gray-300 rounded-lg shadow-sm focus:border-blue-500 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:border-gray-700 dark:bg-gray-800 dark:text-gray-200 dark:focus:border-blue-400 transition" />
        <span class="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z" />
          </svg>
        </span>
      </div>
    </div>

    <!-- Alert -->
    <div v-if="alert.show" class="fixed top-6 right-6 z-50 flex w-full max-w-sm overflow-hidden bg-white rounded-lg shadow-md dark:bg-gray-800 my-4">
      <div :class="['flex items-center justify-center w-12', alert.bg]">
        <svg v-if="alert.type === 'success'" class="w-6 h-6 text-white fill-current" viewBox="0 0 40 40">
          <path d="M20 3.33331C10.8 3.33331 3.33337 10.8 3.33337 20C3.33337 29.2 10.8 36.6666 20 36.6666C29.2 36.6666 36.6667 29.2 36.6667 20C36.6667 10.8 29.2 3.33331 20 3.33331ZM16.6667 28.3333L8.33337 20L10.6834 17.65L16.6667 23.6166L29.3167 10.9666L31.6667 13.3333L16.6667 28.3333Z" />
        </svg>
        <svg v-else class="w-6 h-6 text-white fill-current" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="currentColor" /></svg>
      </div>
      <div class="px-4 py-2 -mx-3">
        <div class="mx-3">
          <span :class="['font-semibold', alert.text]">{{ alert.title }}</span>
          <p class="text-sm text-gray-600 dark:text-gray-200">{{ alert.message }}</p>
        </div>
      </div>
    </div>

    <!-- Modal (Add/Edit) -->
    <div v-if="modalOpen" class="fixed inset-0 z-10 flex items-center justify-center overflow-y-auto bg-black bg-opacity-40" aria-labelledby="modal-title" role="dialog" aria-modal="true">
      <div class="relative inline-block px-4 pt-5 pb-4 overflow-hidden text-left align-middle transition-all transform bg-white rounded-lg shadow-xl dark:bg-gray-900 sm:my-8 sm:w-full sm:max-w-sm sm:p-6 sm:align-middle">
        <h3 class="text-lg font-medium leading-6 text-gray-800 capitalize dark:text-white" id="modal-title">{{ form._id ? 'Edit Order' : 'Add Order' }}</h3>
        <form class="mt-4" @submit.prevent="submit">
          <div class="mb-3">
            <label class="text-sm text-gray-700 dark:text-gray-200" for="order-name">Name</label>
            <input id="order-name" v-model="form.name" required placeholder="Order name" class="block w-full mt-1 px-4 py-3 text-sm text-gray-700 bg-white border border-gray-200 rounded-md" />
          </div>
          <div class="mb-3">
            <label class="text-sm text-gray-700 dark:text-gray-200" for="order-date">Date</label>
            <input id="order-date" v-model="form.dateStr" type="date" class="block w-full mt-1 px-4 py-3 text-sm text-gray-700 bg-white border border-gray-200 rounded-md" />
          </div>
          <div class="mb-3">
            <label class="text-sm text-gray-700 dark:text-gray-200" for="order-desc">Description</label>
            <input id="order-desc" v-model="form.description" placeholder="Description" class="block w-full mt-1 px-4 py-3 text-sm text-gray-700 bg-white border border-gray-200 rounded-md" />
          </div>
          <div class="mt-4 sm:flex sm:items-center sm:-mx-2">
            <button type="button" @click="closeModal" class="w-full px-4 py-2 text-sm font-medium tracking-wide text-gray-700 border border-gray-200 rounded-md sm:w-1/2 sm:mx-2">Cancel</button>
            <button type="submit" class="w-full px-4 py-2 mt-3 text-sm font-medium tracking-wide text-white bg-blue-600 rounded-md sm:mt-0 sm:w-1/2 sm:mx-2">{{ form._id ? 'Update' : 'Add' }}</button>
          </div>
        </form>
      </div>
    </div>

    <!-- Delete Modal -->
    <div v-if="deleteModal.show" class="fixed inset-0 z-50 flex items-center justify-center bg-black bg-opacity-40">
      <div class="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6 max-w-sm w-full">
        <h3 class="text-lg font-semibold text-gray-800 dark:text-white mb-2">Delete Order</h3>
        <p class="text-gray-600 dark:text-gray-300 mb-4">Are you sure you want to delete this order?</p>
        <div class="flex justify-end gap-2">
          <button @click="deleteModal.show = false" class="px-4 py-2 rounded bg-gray-200">Cancel</button>
          <button @click="confirmDelete" class="px-4 py-2 rounded bg-red-600 text-white">Delete</button>
        </div>
      </div>
    </div>

    <!-- List -->
    <div class="flex flex-col mt-6">
      <div class="-mx-4 -my-2 overflow-x-auto sm:-mx-6 lg:-mx-8">
        <div class="inline-block min-w-full py-2 align-middle md:px-6 lg:px-8">
          <div class="overflow-hidden border border-gray-200 dark:border-gray-700 md:rounded-lg">
            <table class="min-w-full divide-y divide-gray-200 dark:divide-gray-700">
              <thead class="bg-gray-50 dark:bg-gray-800">
                <tr>
                  <th class="py-3.5 px-4 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap">Name</th>
                  <th class="px-4 py-3.5 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap">Date</th>
                  <th class="px-4 py-3.5 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap">Description</th>
                  <th class="px-4 py-3.5 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap">Actions</th>
                </tr>
              </thead>
              <tbody class="bg-white divide-y divide-gray-200 dark:divide-gray-700 dark:bg-gray-900">
                <tr v-for="o in pagedOrders" :key="o._id" class="hover:bg-blue-50 dark:hover:bg-gray-800 transition">
                  <td class="px-4 py-4 text-xs sm:text-sm font-medium text-blue-500 whitespace-nowrap">{{ o.name || '-' }}</td>
                  <td class="px-4 py-4 text-xs sm:text-sm text-gray-700 dark:text-gray-300 whitespace-nowrap">{{ formatDate(o.date) }}</td>
                  <td class="px-4 py-4 text-xs sm:text-sm text-gray-700 dark:text-gray-300 whitespace-nowrap">{{ o.description }}</td>
                  <td class="px-4 py-4 text-xs sm:text-sm whitespace-nowrap">
                    <div class="flex items-center gap-x-4">
                      <button @click="edit(o)" class="text-gray-500 hover:text-yellow-500" aria-label="Edit">✎</button>
                      <button @click="() => (deleteModal.show = true, deleteModal.id = o._id)" class="text-gray-500 hover:text-red-500" aria-label="Delete">🗑</button>
                    </div>
                  </td>
                </tr>
                <tr v-if="filteredOrders.length === 0">
                  <td colspan="4" class="px-4 py-4 text-center text-gray-500">No orders found.</td>
                </tr>
              </tbody>
            </table>

            <!-- Pagination Controls -->
            <div class="flex justify-center py-4 bg-gray-50 dark:bg-gray-900 border-t border-gray-100 dark:border-gray-800">
              <div class="flex">
                <a href="#" class="px-4 py-2 mx-1 text-gray-500 capitalize bg-white rounded-md cursor-pointer dark:bg-gray-800 dark:text-gray-600" :class="{ 'cursor-not-allowed opacity-60': currentPage === 1 }" @click.prevent="prevPage">Previous</a>
                <template v-for="page in paginationPages">
                  <span v-if="page === '...'" :key="page + '-ellipsis'" class="px-2 py-2 mx-1 text-gray-400">...</span>
                  <a v-else :key="page" href="#" class="hidden px-4 py-2 mx-1 text-gray-700 bg-white rounded-md sm:inline dark:bg-gray-800 dark:text-gray-200 hover:bg-blue-500 dark:hover:bg-blue-500 hover:text-white" :class="{ 'bg-blue-500 text-white': page === currentPage }" @click.prevent="goToPage(page)">{{ page }}</a>
                </template>
                <a href="#" class="px-4 py-2 mx-1 text-gray-700 bg-white rounded-md dark:bg-gray-800 dark:text-gray-200 hover:bg-blue-500 dark:hover:bg-blue-500 hover:text-white" :class="{ 'cursor-not-allowed opacity-60': currentPage === totalPages }" @click.prevent="nextPage">Next</a>
              </div>
            </div>

          </div>
        </div>
      </div>
    </div>

  </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { Meteor } from 'meteor/meteor';

const orders = ref([]);
const form = ref({ _id: null, name: '', date: '', dateStr: '', description: '' });
const modalOpen = ref(false);
const alert = ref({ show: false, type: '', title: '', message: '', bg: '', text: '' });
const deleteModal = ref({ show: false, id: null });
const searchName = ref('');
const currentPage = ref(1);
const pageSize = ref(10);

const filteredOrders = computed(() => {
  if (!searchName.value.trim()) return orders.value;
  const s = searchName.value.trim().toLowerCase();
  return orders.value.filter(o => o.name && o.name.toLowerCase().includes(s));
});

const totalPages = computed(() => Math.max(1, Math.ceil(filteredOrders.value.length / pageSize.value)));

const pagedOrders = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value;
  return filteredOrders.value.slice(start, start + pageSize.value);
});

const paginationPages = computed(() => {
  const pages = [];
  const total = totalPages.value;
  let start = 1;
  let end = total;
  if (total > 4) {
    if (currentPage.value <= 3) end = 4;
    else if (currentPage.value >= total - 2) start = total - 3;
    else { start = currentPage.value - 1; end = currentPage.value + 2; }
  }
  for (let i = start; i <= end; i++) pages.push(i);
  if (start > 1) pages.unshift('...');
  if (end < total) pages.push('...');
  return pages;
});

function showAlert(type, title, message) {
  const style = { success: { bg: 'bg-emerald-500', text: 'text-emerald-500 dark:text-emerald-400' }, error: { bg: 'bg-red-500', text: 'text-red-500 dark:text-red-400' } }[type] || { bg: '', text: '' };
  Object.assign(alert, { show: true, type, title, message, bg: style.bg, text: style.text });
  setTimeout(() => { alert.show = false; }, 3000);
}

function fetchOrders() {
  Meteor.call('placeOrder.find', {}, (err, res) => {
    if (!err) orders.value = (res || []).map(o => ({ ...o, date: o.date ? new Date(o.date) : null }));
  });
}

function submit() {
  if (!form.value.name || !form.value.dateStr) { showAlert('error', 'Error', 'Name and date are required!'); return; }
  const payload = { name: form.value.name, date: new Date(form.value.dateStr), description: form.value.description };
  if (form.value._id) {
    Meteor.call('placeOrder.update', { _id: form.value._id, ...payload }, (err) => {
      if (err) showAlert('error', 'Error', err.reason || err.message || err);
      else { fetchOrders(); closeModal(); showAlert('success', 'Success', 'Order updated successfully!'); }
    });
  } else {
    Meteor.call('placeOrder.insert', payload, (err) => {
      if (err) showAlert('error', 'Error', err.reason || err.message || err);
      else { fetchOrders(); closeModal(); showAlert('success', 'Success', 'Order added successfully!'); }
    });
  }
}

function askDelete(id) { deleteModal.value.show = true; deleteModal.value.id = id; }

function confirmDelete() {
  const _id = deleteModal.value.id; deleteModal.value.show = false;
  if (_id) {
    Meteor.call('placeOrder.remove', { _id }, (err) => {
      if (err) showAlert('error', 'Error', err.reason || err.message || err);
      else { fetchOrders(); showAlert('success', 'Success', 'Order deleted successfully!'); }
    });
  }
}

function edit(order) {
  form.value = { _id: order._id, name: order.name, date: order.date, dateStr: order.date ? toDateInput(order.date) : '', description: order.description };
  modalOpen.value = true;
}

function openModal() { form.value = { _id: null, name: '', date: '', dateStr: toDateInput(new Date()), description: '' }; modalOpen.value = true; }

function closeModal() { modalOpen.value = false; form.value = { _id: null, name: '', date: '', dateStr: '', description: '' }; }

function formatDate(date) { if (!date) return ''; const d = new Date(date); return d.toLocaleDateString(); }

function toDateInput(date) { if (!date) return ''; const d = new Date(date); const month = String(d.getMonth() + 1).padStart(2, '0'); const day = String(d.getDate()).padStart(2, '0'); return `${d.getFullYear()}-${month}-${day}`; }

function prevPage() { if (currentPage.value > 1) currentPage.value--; }
function nextPage() { if (currentPage.value < totalPages.value) currentPage.value++; }
function goToPage(page) { if (page >= 1 && page <= totalPages.value) currentPage.value = page; }

onMounted(() => { fetchOrders(); });
</script>

<style scoped>
/* Add any component-specific styles here */
</style>
