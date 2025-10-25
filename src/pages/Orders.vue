<template>
  <div>
    <h1>Orders</h1>

    <!-- Фильтры -->
    <div style="margin-bottom: 10px">
      <label for="warehouse">Склад:</label>
      <input v-model="filters.warehouse" id="warehouse" placeholder="Введите склад" />

      <label for="oblast">Область:</label>
      <input v-model="filters.oblast" id="oblast" placeholder="Введите область" />

      <button @click="applyFilters">Применить фильтры</button>
    </div>

    <!-- График по датам -->
    <div v-if="!loading && !error" style="margin-bottom: 20px">
      <LineChart :data="chartData" :options="chartOptions" />
    </div>

    <!-- Таблица данных -->
    <div v-if="loading">Загрузка данных...</div>
    <div v-else-if="error">{{ error }}</div>

    <table v-else border="1" cellpadding="5">
      <thead>
        <tr>
          <th>Номер заказа</th>
          <th>Дата</th>
          <th>Дата изменения</th>
          <th>Размер</th>
          <th>Сумма</th>
          <th>Скидка (%)</th>
          <th>Склад</th>
          <th>Область</th>
          <th>ID товара</th>
          <th>Товар</th>
          <th>Категория</th>
          <th>Дата отмены</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index) in paginatedOrders" :key="(item.odid || index) + '-' + index">
          <td>{{ item.g_number }}</td>
          <td>{{ item.date }}</td>
          <td>{{ item.last_change_date }}</td>
          <td>{{ item.tech_size }}</td>
          <td>{{ item.total_price }}</td>
          <td>{{ item.discount_percent }}</td>
          <td>{{ item.warehouse_name }}</td>
          <td>{{ item.oblast }}</td>
          <td>{{ item.nm_id }}</td>
          <td>{{ item.subject }}</td>
          <td>{{ item.category }}</td>
          <td>{{ item.cancel_dt }}</td>
        </tr>
      </tbody>
    </table>

    <!-- Пагинация -->
    <div v-if="totalPages > 1" style="margin-top: 20px">
      <button @click="goToPage(1)" :disabled="currentPage === 1">1</button>
      <button @click="goToPage(currentPage - 1)" :disabled="currentPage === 1">&lt;</button>

      <button
        v-for="page in pagesToShow"
        :key="page"
        @click="goToPage(page)"
        :class="{ active: page === currentPage }"
      >
        {{ page }}
      </button>

      <button @click="goToPage(currentPage + 1)" :disabled="currentPage === totalPages">&gt;</button>
      <button @click="goToPage(totalPages)" :disabled="currentPage === totalPages">{{ totalPages }}</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import { getOrders } from "../api/wbApi";

// Chart.js и vue-chartjs
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement,
} from "chart.js";
import { Line } from "vue-chartjs";
ChartJS.register(Title, Tooltip, Legend, LineElement, CategoryScale, LinearScale, PointElement);
const LineChart = Line;

// фильтры
const filters = ref({ warehouse: "", oblast: "" });

// данные
const orders = ref([]); // весь список от API
const filteredOrders = ref([]); // отфильтрованные
const loading = ref(true);
const error = ref(null);

// график
const chartData = ref({
  labels: [],
  datasets: [
    { label: "Количество заказов", data: [], fill: false, borderColor: "rgb(75, 192, 192)", tension: 0.1 },
  ],
});
const chartOptions = { responsive: true, plugins: { legend: { display: true, position: "top" } } };

// пагинация
const currentPage = ref(1);
const itemsPerPage = 10;

// общее количество страниц считается по отфильтрованным данным
const totalPages = computed(() => Math.max(1, Math.ceil(filteredOrders.value.length / itemsPerPage)));

// логика соседних страниц (показываем range страниц вокруг текущей)
const pagesToShow = computed(() => {
  const range = 1; // по 1 слева и справа (меняй, если нужно больше)
  let start = currentPage.value - range;
  let end = currentPage.value + range;

  if (start < 1) start = 1;
  if (end > totalPages.value) end = totalPages.value;

  const arr = [];
  for (let i = start; i <= end; i++) arr.push(i);
  return arr;
});

// данные для текущей страницы (используем filteredOrders)
const paginatedOrders = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  const end = start + itemsPerPage;
  return filteredOrders.value.slice(start, end);
});

// обновляем график на основе filteredOrders
function updateChart() {
  const counts = {};
  filteredOrders.value.forEach(item => {
    const d = item.date || "unknown";
    counts[d] = (counts[d] || 0) + 1;
  });
  const labels = Object.keys(counts).sort();
  chartData.value.labels = labels;
  chartData.value.datasets[0].data = labels.map(l => counts[l]);
}

// загрузка данных
onMounted(async () => {
  try {
    const response = await getOrders({
      dateFrom: "2025-10-01",
      dateTo: "2025-10-17",
      page: 1,
      limit: 100,
    });
    orders.value = Array.isArray(response.data) ? response.data : (response.data?.data ?? []);
    filteredOrders.value = orders.value.slice(); // копия
    currentPage.value = 1;
    updateChart();
  } catch (e) {
    console.error(e);
    error.value = "Ошибка при загрузке данных";
  } finally {
    loading.value = false;
  }
});

// применение фильтров
const applyFilters = () => {
  filteredOrders.value = orders.value.filter(item => {
    const warehouseMatch = !filters.value.warehouse || (item.warehouse_name || "").toLowerCase().includes(filters.value.warehouse.toLowerCase());
    const oblastMatch = !filters.value.oblast || (item.oblast || "").toLowerCase().includes(filters.value.oblast.toLowerCase());
    return warehouseMatch && oblastMatch;
  });
  currentPage.value = 1; // сбрасываем на первую страницу
  updateChart();
};

// переход по страницам
function goToPage(page) {
  if (page < 1) page = 1;
  if (page > totalPages.value) page = totalPages.value;
  currentPage.value = page;
}
</script>

<style scoped>
table { width: 100%; border-collapse: collapse; }
th, td { padding: 8px; text-align: left; }
button { margin: 0 5px; }
button.active { font-weight: bold; background-color: #ddd; }
button:disabled { background-color: #f0f0f0; cursor: not-allowed; }
</style>
