<template>
  <section class="container px-2 mx-auto py-0">
    <!-- Alert -->
    <div
      v-if="alert.show"
      class="fixed top-6 right-6 z-50 flex w-full max-w-sm overflow-hidden bg-white rounded-lg shadow-md dark:bg-gray-800 my-4"
    >
      <div :class="['flex items-center justify-center w-12', alert.bg]">
        <svg
          v-if="alert.type === 'success'"
          class="w-6 h-6 text-white fill-current"
          viewBox="0 0 40 40"
        >
          <path
            d="M20 3.33331C10.8 3.33331 3.33337 10.8 3.33337 20C3.33337 29.2 10.8 36.6666 20 36.6666C29.2 36.6666 36.6667 29.2 36.6667 20C36.6667 10.8 29.2 3.33331 20 3.33331ZM16.6667 28.3333L8.33337 20L10.6834 17.65L16.6667 23.6166L29.3167 10.9666L31.6667 13.3333L16.6667 28.3333Z"
          />
        </svg>
        <svg
          v-else-if="alert.type === 'error'"
          class="w-6 h-6 text-white fill-current"
          viewBox="0 0 40 40"
        >
          <path
            d="M20 3.36667C10.8167 3.36667 3.3667 10.8167 3.3667 20C3.3667 29.1833 10.8167 36.6333 20 36.6333C29.1834 36.6333 36.6334 29.1833 36.6334 20C36.6334 10.8167 29.1834 3.36667 20 3.36667ZM19.1334 33.3333V22.9H13.3334L21.6667 6.66667V17.1H27.25L19.1334 33.3333Z"
          />
        </svg>
      </div>
      <div class="px-4 py-2 -mx-3">
        <div class="mx-3">
          <span :class="['font-semibold', alert.text]">Opening Stock</span>
          <p class="text-sm text-gray-600 dark:text-gray-200">
            {{ openingStocks.length }} records
          </p>
        </div>
      </div>
    </div>

    <div class="flex items-center gap-x-3 mb-2">
      <h2 class="text-lg font-medium text-gray-800 dark:text-white mb-4">
        Opening Stock
      </h2>
    </div>

    <div class="relative flex justify-center mb-4">
      <button
        @click="openModal"
        class="px-6 py-2 mx-auto tracking-wide text-white capitalize transition-colors duration-300 transform bg-blue-600 rounded-md hover:bg-blue-500 focus:outline-none focus:ring focus:ring-blue-300 focus:ring-opacity-80"
      >
        Add Opening Stock
      </button>
    </div>

    <!-- Filters / Search -->
    <div
      class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-6 bg-white dark:bg-gray-800 rounded-lg shadow p-4 border border-gray-200 dark:border-gray-700"
    >
      <div class="relative w-full sm:w-64">
        <input
          v-model="searchText"
          type="text"
          placeholder="🔍 Search by product name or SKU..."
          class="block w-full pl-10 pr-4 py-2 text-sm text-gray-700 bg-gray-50 border border-gray-300 rounded-lg shadow-sm focus:border-blue-500 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-200 dark:focus:border-blue-400 transition"
        />
        <span class="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="h-4 w-4"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z"
            />
          </svg>
        </span>
      </div>
    </div>

    <!-- Modal -->
    <div
      v-if="modalOpen"
      class="fixed inset-0 z-10 flex items-center justify-center bg-black bg-opacity-40"
      aria-labelledby="modal-title"
      role="dialog"
      aria-modal="true"
    >
      <div
        class="relative w-full max-w-2xl mx-2 sm:mx-auto bg-gray-50 dark:bg-gray-900 rounded-xl shadow-2xl border border-gray-200 dark:border-gray-800 p-2 sm:p-6 md:p-8 transition-all"
        style="
          max-height: 95vh;
          overflow-y: auto;
          overflow-x: hidden;
          scrollbar-width: none;
        "
      >
        <h3
          class="text-2xl font-bold text-gray-800 dark:text-white mb-2"
          id="modal-title"
        >
          {{ form._id ? "Edit Opening Stock" : "Add Opening Stock" }}
        </h3>
        <div class="border-b border-gray-200 dark:border-gray-700 mb-4"></div>
        <form
          @submit.prevent="submit"
          class="product-form grid grid-cols-1 sm:grid-cols-2 gap-6"
        >
          <div>
            <label
              class="block text-sm font-semibold text-gray-700 dark:text-gray-200 mb-1"
              >Product</label
            >
            <select
              id="product"
              v-model="form.product_id"
              required
              class="block w-full px-4 py-2 text-base text-gray-700 bg-white border border-gray-300 rounded-lg shadow-sm focus:border-blue-500 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:border-gray-700 dark:bg-gray-800 dark:text-gray-200 dark:focus:border-blue-400 transition"
            >
              <option value="" disabled>Select product</option>
              <option v-for="p in products" :key="p._id" :value="p._id">
                {{ p.name }}
              </option>
            </select>
          </div>
          <div>
            <label
              class="block text-sm font-semibold text-gray-700 dark:text-gray-200 mb-1"
              >Stock</label
            >
            <input
              v-model="form.stock"
              @input="onStockInput"
              :step="stockStep"
              :placeholder="stockPlaceholder"
              class="block w-full px-4 py-2 text-base text-gray-700 bg-white border border-gray-300 rounded-lg shadow-sm focus:border-blue-500 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:border-gray-700 dark:bg-gray-800 dark:text-gray-200 dark:focus:border-blue-400 transition"
              required
            />
          </div>
          <div>
            <label
              class="block text-sm font-semibold text-gray-700 dark:text-gray-200 mb-1"
              >Default Price</label
            >
            <input
              v-model.number="form.default_price"
              type="number"
              step="any"
              class="pl-7 block w-full px-4 py-2 text-base text-gray-700 bg-white border border-gray-300 rounded-lg shadow-sm focus:border-blue-500 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:border-gray-700 dark:bg-gray-800 dark:text-gray-200 dark:focus:border-blue-400 transition"
            />
          </div>
          <div>
            <label
              class="block text-sm font-semibold text-gray-700 dark:text-gray-200 mb-1"
              >Date</label
            >
            <input
              v-model="form.date"
              type="date"
              class="block w-full px-4 py-2 text-base text-gray-700 bg-white border border-gray-300 rounded-lg shadow-sm focus:border-blue-500 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:border-gray-700 dark:bg-gray-800 dark:text-gray-200 dark:focus:border-blue-400 transition"
            />
          </div>
          <div class="sm:col-span-2">
            <label
              class="block text-sm font-semibold text-gray-700 dark:text-gray-200 mb-1"
              >Description</label
            >
            <textarea
              v-model="form.description"
              rows="2"
              class="block w-full px-4 py-2 text-base text-gray-700 bg-white border border-gray-300 rounded-lg shadow-sm focus:border-blue-500 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:border-gray-700 dark:bg-gray-800 dark:text-gray-200 dark:focus:border-blue-400 transition"
            ></textarea>
          </div>
          <div class="sm:col-span-2 flex flex-col sm:flex-row gap-3 mt-4">
            <button
              type="button"
              @click="closeModal"
              class="w-full px-4 py-2 text-base font-semibold tracking-wide text-gray-700 capitalize transition-colors duration-300 transform border border-gray-300 rounded-lg dark:text-gray-200 dark:border-gray-700 dark:hover:bg-gray-800 hover:bg-gray-100 focus:outline-none focus:ring focus:ring-gray-300 focus:ring-opacity-40"
            >
              Cancel
            </button>
            <button
              type="submit"
              class="w-full px-4 py-2 text-base font-semibold tracking-wide text-white capitalize transition-colors duration-300 transform bg-blue-600 rounded-lg hover:bg-blue-500 focus:outline-none focus:ring focus:ring-blue-300 focus:ring-opacity-40"
            >
              {{ form._id ? "Update" : "Add" }} Opening Stock
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- List -->
    <div class="flex flex-col mt-6">
      <div class="-mx-4 -my-2 overflow-x-auto sm:-mx-6 lg:-mx-8">
        <div class="inline-block min-w-full py-2 align-middle md:px-6 lg:px-8">
          <div
            class="overflow-x-auto overflow-y-visible border border-gray-200 dark:border-gray-700 md:rounded-lg"
          >
            <table
              class="min-w-full divide-y divide-gray-200 dark:divide-gray-700"
            >
              <thead class="bg-gray-50 dark:bg-gray-800">
                <tr>
                  <th
                    class="py-3.5 px-4 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap"
                  >
                    Product
                  </th>
                  <th
                    class="px-4 py-3.5 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap"
                  >
                    Stock
                  </th>
                  <th
                    class="px-4 py-3.5 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap"
                  >
                    Default Price
                  </th>
                  <th
                    class="px-4 py-3.5 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap"
                  >
                    Date
                  </th>
                  <th
                    class="px-4 py-3.5 text-xs sm:text-sm font-normal text-left text-gray-500 dark:text-gray-400 whitespace-nowrap"
                  >
                    Actions
                  </th>
                </tr>
              </thead>
              <tbody
                class="bg-white divide-y divide-gray-200 dark:divide-gray-700 dark:bg-gray-900"
              >
                <tr
                  v-for="os in pagedOpeningStocks"
                  :key="os._id"
                  class="hover:bg-blue-50 dark:hover:bg-gray-800 transition"
                >
                  <td
                    class="px-4 py-4 text-xs sm:text-sm font-medium text-blue-500 whitespace-nowrap"
                  >
                    {{
                      (products.find((p) => p._id === os.product_id) || {})
                        .name || "-"
                    }}
                  </td>
                  <td
                    class="px-4 py-4 text-xs sm:text-sm text-gray-700 dark:text-gray-300 whitespace-nowrap"
                  >
                    {{ os.stock }}
                  </td>
                  <td
                    class="px-4 py-4 text-xs sm:text-sm text-gray-700 dark:text-gray-300 whitespace-nowrap"
                  >
                    {{ os.default_price }}
                  </td>
                  <td
                    class="px-4 py-4 text-xs sm:text-sm text-gray-700 dark:text-gray-300 whitespace-nowrap"
                  >
                    {{ formatDate(os.date) }}
                  </td>
                  <td class="px-4 py-4 text-xs sm:text-sm whitespace-nowrap">
                    <div class="flex items-center gap-x-4">
                      <button
                        @click="edit(os)"
                        class="text-gray-500 transition-colors duration-200 hover:text-yellow-500 focus:outline-none"
                        aria-label="Edit"
                      >
                        <svg
                          xmlns="http://www.w3.org/2000/svg"
                          fill="none"
                          viewBox="0 0 24 24"
                          stroke-width="1.5"
                          stroke="currentColor"
                          class="w-5 h-5"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L10.582 16.07a4.5 4.5 0 01-1.897 1.13L6 18l.8-2.685a4.5 4.5 0 011.13-1.897l8.932-8.931zm0 0L19.5 7.125M18 14v4.75A2.25 2.25 0 0115.75 21H5.25A2.25 2.25 0 013 18.75V8.25A2.25 2.25 0 015.25 6H10"
                          />
                        </svg>
                      </button>
                      <button
                        @click="
                          () => (
                            (deleteModal.show = true), (deleteModal.id = os._id)
                          )
                        "
                        class="text-gray-500 transition-colors duration-200 hover:text-red-500 focus:outline-none"
                        aria-label="Delete"
                      >
                        <svg
                          xmlns="http://www.w3.org/2000/svg"
                          fill="none"
                          viewBox="0 0 24 24"
                          stroke-width="1.5"
                          stroke="currentColor"
                          class="w-5 h-5"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0"
                          />
                        </svg>
                      </button>
                    </div>
                  </td>
                </tr>
                <tr v-if="filteredOpeningStocks.length === 0">
                  <td colspan="5" class="px-4 py-4 text-center text-gray-500">
                    No opening stock records.
                  </td>
                </tr>
              </tbody>
            </table>
            <!-- Pagination Controls -->
            <div
              class="flex justify-center py-4 bg-gray-50 dark:bg-gray-900 border-t border-gray-100 dark:border-gray-800"
            >
              <div class="flex">
                <a
                  href="#"
                  class="px-4 py-2 mx-1 text-gray-500 capitalize bg-white rounded-md cursor-pointer dark:bg-gray-800 dark:text-gray-600"
                  :class="{
                    'cursor-not-allowed opacity-60': currentPage === 1,
                  }"
                  @click.prevent="prevPage"
                  :aria-disabled="currentPage === 1"
                >
                  <div class="flex items-center -mx-1">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      class="w-6 h-6 mx-1 rtl:-scale-x-100"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M7 16l-4-4m0 0l4-4m-4 4h18"
                      />
                    </svg>
                    <span class="mx-1">previous</span>
                  </div>
                </a>
                <template v-for="page in paginationPages">
                  <span
                    v-if="page === '...'"
                    :key="page + '-ellipsis'"
                    class="px-2 py-2 mx-1 text-gray-400 select-none"
                    >...</span
                  >
                  <a
                    v-else
                    :key="page"
                    href="#"
                    class="hidden px-4 py-2 mx-1 text-gray-700 transition-colors duration-300 transform bg-white rounded-md sm:inline dark:bg-gray-800 dark:text-gray-200 hover:bg-blue-500 dark:hover:bg-blue-500 hover:text-white dark:hover:text-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 focus:z-10"
                    :class="{
                      'bg-blue-500 text-white dark:bg-blue-500 dark:text-white':
                        page === currentPage,
                    }"
                    tabindex="0"
                    @click.prevent="goToPage(page)"
                    >{{ page }}</a
                  >
                </template>
                <a
                  href="#"
                  class="px-4 py-2 mx-1 text-gray-700 transition-colors duration-300 transform bg-white rounded-md dark:bg-gray-800 dark:text-gray-200 hover:bg-blue-500 dark:hover:bg-blue-500 hover:text-white dark:hover:text-gray-200"
                  :class="{
                    'cursor-not-allowed opacity-60': currentPage === totalPages,
                  }"
                  @click.prevent="nextPage"
                  :aria-disabled="currentPage === totalPages"
                >
                  <div class="flex items-center -mx-1">
                    <span class="mx-1">Next</span>
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      class="w-6 h-6 mx-1 rtl:-scale-x-100"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M17 8l4 4m0 0l-4 4m4-4H3"
                      />
                    </svg>
                  </div>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Delete confirmation modal (kept inside the main template) -->
    <div
      v-if="deleteModal.show"
      class="fixed inset-0 z-50 flex items-center justify-center bg-black bg-opacity-40"
    >
      <div
        class="bg-white dark:bg-gray-900 p-6 rounded-lg shadow-lg w-full max-w-sm"
      >
        <h4 class="text-lg font-semibold mb-2">Confirm delete</h4>
        <p class="text-sm text-gray-600 dark:text-gray-300 mb-4">
          Are you sure you want to delete this opening stock record?
        </p>
        <div class="flex justify-end gap-2">
          <button
            @click="deleteModal.show = false"
            class="px-4 py-2 bg-white border rounded"
          >
            Cancel
          </button>
          <button
            @click="confirmDelete(), (deleteModal.show = false)"
            class="px-4 py-2 bg-red-600 text-white rounded"
          >
            Delete
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from "vue";
import { Meteor } from "meteor/meteor";

const openingStocks = ref([]);
const products = ref([]);
const units = ref([]);
const searchText = ref("");
const form = reactive({
  _id: null,
  product_id: "",
  stock: 0,
  default_price: 0,
  date: "",
  description: "",
});
const modalOpen = ref(false);
const alert = reactive({
  show: false,
  type: "",
  title: "",
  message: "",
  bg: "",
  text: "",
});
const deleteModal = reactive({ show: false, id: null });
const currentPage = ref(1);
const pageSize = ref(10);

function formatDateInput(date) {
  if (!date) return "";
  const d = new Date(date);
  return d.toISOString().slice(0, 10);
}

form.date = formatDateInput(new Date());

const totalPages = computed(() =>
  Math.max(1, Math.ceil(openingStocks.value.length / pageSize.value))
);
const filteredOpeningStocks = computed(() => {
  const q = searchText.value.trim().toLowerCase();
  if (!q) return openingStocks.value;
  return openingStocks.value.filter((os) => {
    const prod = products.value.find((p) => p._id === os.product_id) || {};
    return (
      (prod.name || "").toLowerCase().includes(q) ||
      String(os.stock).includes(q) ||
      String(os.default_price).includes(q)
    );
  });
});
const pagedOpeningStocks = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value;
  return filteredOpeningStocks.value.slice(start, start + pageSize.value);
});
const paginationPages = computed(() => {
  const pages = [];
  const total = totalPages.value;
  let start = 1;
  let end = total;
  if (total > 4) {
    if (currentPage.value <= 3) end = 4;
    else if (currentPage.value >= total - 2) start = total - 3;
    else {
      start = currentPage.value - 1;
      end = currentPage.value + 2;
    }
  }
  for (let i = start; i <= end; i++) pages.push(i);
  if (start > 1) pages.unshift("...");
  if (end < total) pages.push("...");
  return pages;
});

const currentUnitType = computed(() => {
  const product = products.value.find((p) => p._id === form.product_id);
  if (!product) return "float";
  const unit = units.value.find((u) => u._id === product.unit_id);
  return unit ? unit.type : "float";
});

const stockStep = computed(() => (currentUnitType.value === "int" ? 1 : 0.01));
const stockPlaceholder = computed(() =>
  currentUnitType.value === "int" ? "000" : "0.00"
);

function showAlert(type, title, message) {
  const style = {
    success: {
      bg: "bg-emerald-500",
      text: "text-emerald-500 dark:text-emerald-400",
    },
    error: { bg: "bg-red-500", text: "text-red-500 dark:text-red-400" },
  }[type] || { bg: "", text: "" };
  alert.show = true;
  alert.type = type;
  alert.title = title;
  alert.message = message;
  alert.bg = style.bg;
  alert.text = style.text;
  setTimeout(() => {
    alert.show = false;
  }, 3000);
}

function fetchOpeningStocks() {
  Meteor.call("openingStock.find", {}, (err, res) => {
    if (!err) openingStocks.value = res || [];
  });
}
function fetchProducts() {
  Meteor.call("products.find", {}, (err, res) => {
    if (!err) products.value = res || [];
  });
}
function fetchUnits() {
  Meteor.call("units.find", {}, (err, res) => {
    if (!err) units.value = res || [];
  });
}

function submit() {
  if (form._id) {
    const recordDate = new Date(form.date);
    const now = new Date();
    recordDate.setHours(0, 0, 0, 0);
    now.setHours(0, 0, 0, 0);
    const diffDays = Math.floor((now - recordDate) / (1000 * 60 * 60 * 24));
    if (diffDays > 7) {
      showAlert(
        "error",
        "Error",
        "Cannot update records after 7 days from the record date."
      );
      return;
    }
  }
  const unit = units.value.find(
    (u) =>
      u._id === products.value.find((p) => p._id === form.product_id)?.unit_id
  );
  let stockValue = form.stock;
  if (unit && unit.type === "int") {
    stockValue = parseInt(stockValue);
    if (isNaN(stockValue)) stockValue = 0;
  } else {
    stockValue = parseFloat(stockValue);
    if (isNaN(stockValue)) stockValue = 0;
  }
  const payload = {
    product_id: form.product_id,
    stock: stockValue,
    default_price: form.default_price,
    date: new Date(form.date),
    description: form.description,
  };
  const updateProductDefaultPrice = () => {
    Meteor.call(
      "products.update",
      { _id: form.product_id, default_price: form.default_price },
      () => {}
    );
  };
  if (form._id) {
    Meteor.call("openingStock.update", { _id: form._id, ...payload }, (err) => {
      if (err) showAlert("error", "Error", err.reason || err.message || err);
      else {
        updateProductDefaultPrice();
        fetchOpeningStocks();
        closeModal();
        showAlert("success", "Success", "Opening stock updated successfully!");
      }
    });
  } else {
    Meteor.call("openingStock.insert", payload, (err) => {
      if (err) showAlert("error", "Error", err.reason || err.message || err);
      else {
        updateProductDefaultPrice();
        fetchOpeningStocks();
        closeModal();
        showAlert("success", "Success", "Opening stock added successfully!");
      }
    });
  }
}

function askDelete(id) {
  deleteModal.show = true;
  deleteModal.id = id;
}
function confirmDelete() {
  const _id = deleteModal.id;
  deleteModal.show = false;
  if (_id) {
    Meteor.call("openingStock.remove", { _id }, (err) => {
      if (err) showAlert("error", "Error", err.reason || err.message || err);
      else {
        fetchOpeningStocks();
        showAlert("success", "Success", "Opening stock deleted successfully!");
      }
    });
  }
}

function edit(os) {
  Object.assign(form, {
    _id: os._id,
    product_id: os.product_id,
    stock: os.stock,
    default_price: os.default_price,
    date: formatDateInput(os.date),
    description: os.description || "",
  });
  modalOpen.value = true;
}
function openModal() {
  Object.assign(form, {
    _id: null,
    product_id: "",
    stock: 0,
    default_price: 0,
    date: formatDateInput(new Date()),
    description: "",
  });
  modalOpen.value = true;
}
function closeModal() {
  modalOpen.value = false;
  Object.assign(form, {
    _id: null,
    product_id: "",
    stock: 0,
    default_price: 0,
    date: formatDateInput(new Date()),
    description: "",
  });
}
function prevPage() {
  if (currentPage.value > 1) currentPage.value--;
}
function nextPage() {
  if (currentPage.value < totalPages.value) currentPage.value++;
}
function goToPage(page) {
  if (page >= 1 && page <= totalPages.value) currentPage.value = page;
}
function formatDate(date) {
  if (!date) return "";
  const d = new Date(date);
  return d.toLocaleDateString();
}
function onStockInput() {
  if (currentUnitType.value === "int") {
    if (typeof form.stock === "string")
      form.stock = form.stock.replace(/[^\d]/g, "");
    form.stock = parseInt(form.stock) || 0;
  } else {
    if (typeof form.stock === "string") {
      form.stock = form.stock.replace(/[^\d.]/g, "");
      const parts = form.stock.split(".");
      if (parts.length > 2)
        form.stock = parts[0] + "." + parts.slice(1).join("");
    }
    form.stock = parseFloat(form.stock) || 0;
  }
}

onMounted(() => {
  fetchOpeningStocks();
  fetchProducts();
  fetchUnits();
});
</script>

<style scoped>
.product-form {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 32px;
  background: transparent;
  padding: 0;
  border-radius: 8px;
}
.product-form > div {
  flex: 1 1 200px;
  min-width: 180px;
  display: flex;
  flex-direction: column;
}
.product-form label {
  font-weight: bold;
  margin-bottom: 4px;
  color: #374151;
}
.dark .product-form label {
  color: #d1d5db;
}
.input {
  padding: 8px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
  font-size: 1rem;
  background: #fff;
  margin-bottom: 4px;
  color: #111827;
}
.input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 2px #2563eb22;
}
.dark .input {
  background: #1f2937;
  border-color: #374151;
  color: #f3f4f6;
}
@media (max-width: 1024px) {
  th.lg\:table-cell,
  td.lg\:table-cell {
    display: none !important;
  }
}
@media (max-width: 768px) {
  th.md\:table-cell,
  td.md\:table-cell {
    display: none !important;
  }
  .product-form {
    grid-template-columns: 1fr !important;
    gap: 8px !important;
  }
  .product-form > div {
    min-width: 100px !important;
  }
}
@media (max-width: 640px) {
  .container {
    padding-left: 0.25rem !important;
    padding-right: 0.25rem !important;
  }
  .product-form {
    padding: 0 !important;
    gap: 6px !important;
  }
  .product-form label {
    font-size: 0.95rem !important;
  }
  .product-form input,
  .product-form select,
  .product-form textarea {
    font-size: 0.95rem !important;
    padding: 6px !important;
  }
}
</style>

