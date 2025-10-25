<template>
  <div>
    <h1>Sales</h1>

    <!-- Фильтры -->
    <div style="margin-bottom: 10px;">
      <label for="warehouse">Склад:</label>
      <input v-model="filters.warehouse" id="warehouse" placeholder="Введите склад" />

      <label for="country">Страна:</label>
      <input v-model="filters.country" id="country" placeholder="Введите страну" />

      <button @click="applyFilters">Применить фильтры</button>
    </div>

    <!-- График -->
    <div v-if="!loading && !error && filteredSales.length" style="margin-bottom: 20px;">
      <LineChart :data="chartData" :options="chartOptions" />
    </div>

    <!-- Сообщения о загрузке и ошибках -->
    <div v-if="loading">Загрузка данных...</div>
    <div v-else-if="error">{{ error }}</div>

    <!-- Таблица данных -->
    <table v-else border="1" cellpadding="5">
      <thead>
        <tr>
          <th>Номер продажи</th>
          <th>Дата</th>
          <th>Дата изменения</th>
          <th>Размер</th>
          <th>Сумма</th>
          <th>Скидка (%)</th>
          <th>Склад</th>
          <th>Страна</th>
          <th>Округ</th>
          <th>Регион</th>
          <th>К оплате</th>
          <th>Финишная цена</th>
          <th>Цена со скидкой</th>
          <th>Товар</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index) in paginatedSales" :key="item.sale_id || item.odid + index">
          <td>{{ item.g_number }}</td>
          <td>{{ item.date }}</td>
          <td>{{ item.last_change_date }}</td>
          <td>{{ item.tech_size }}</td>
          <td>{{ item.total_price }}</td>
          <td>{{ item.discount_percent }}</td>
          <td>{{ item.warehouse_name }}</td>
          <td>{{ item.country_name }}</td>
          <td>{{ item.oblast_okrug_name }}</td>
          <td>{{ item.region_name }}</td>
          <td>{{ item.for_pay }}</td>
          <td>{{ item.finished_price }}</td>
          <td>{{ item.price_with_disc }}</td>
          <td>{{ item.subject }}</td>
        </tr>
      </tbody>
    </table>

    <!-- Пагинация -->
    <div v-if="totalPages > 1" style="margin-top: 20px; text-align: center;">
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
import { getSales } from "../api/wbApi";

// Chart.js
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

// Состояния
const loading = ref(true);
const error = ref(null);
const sales = ref([]);
const filteredSales = ref([]);

// Фильтры
const filters = ref({
  warehouse: "",
  country: "",
});

// Пагинация
const currentPage = ref(1);
const itemsPerPage = 10;

// Данные для графика
const chartData = ref({
  labels: [],
  datasets: [
    {
      label: "Количество продаж",
      data: [],
      borderColor: "rgb(75, 192, 192)",
      fill: false,
      tension: 0.1,
    },
  ],
});

const chartOptions = {
  responsive: true,
  plugins: { legend: { display: true, position: "top" } },
};

// Обновление графика
function updateChart() {
  if (!Array.isArray(filteredSales.value)) return;

  const counts = {};
  filteredSales.value.forEach((item) => {
    const date = item.date?.split("T")[0] || "Неизвестно";
    counts[date] = (counts[date] || 0) + 1;
  });

  chartData.value.labels = Object.keys(counts).sort();
  chartData.value.datasets[0].data = Object.values(counts);
}

// Загрузка данных
onMounted(async () => {
  try {
    const response = await getSales({
      dateFrom: "2025-10-01",
      dateTo: "2025-10-17",
    });

    // Проверяем — массив ли пришел
    sales.value = Array.isArray(response) ? response : response.data || [];
    filteredSales.value = [...sales.value];
    updateChart();
  } catch (e) {
    console.error(e);
    error.value = "Ошибка при загрузке данных";
  } finally {
    loading.value = false;
  }
});

// Применить фильтры
function applyFilters() {
  filteredSales.value = sales.value.filter((item) => {
    const warehouseMatch =
      !filters.value.warehouse ||
      item.warehouse_name?.toLowerCase().includes(filters.value.warehouse.toLowerCase());
    const countryMatch =
      !filters.value.country ||
      item.country_name?.toLowerCase().includes(filters.value.country.toLowerCase());
    return warehouseMatch && countryMatch;
  });

  currentPage.value = 1;
  updateChart();
}

// --- Пагинация ---
const totalPages = computed(() => Math.ceil(filteredSales.value.length / itemsPerPage));

const paginatedSales = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  return filteredSales.value.slice(start, start + itemsPerPage);
});

const pagesToShow = computed(() => {
  const range = 1;
  const pages = [];
  let start = currentPage.value - range;
  let end = currentPage.value + range;

  if (start < 1) start = 1;
  if (end > totalPages.value) end = totalPages.value;

  for (let i = start; i <= end; i++) pages.push(i);
  return pages;
});

function goToPage(page) {
  if (page < 1) page = totalPages.value;
  if (page > totalPages.value) page = 1;
  currentPage.value = page;
}
</script>

<style scoped>
table {
  width: 100%;
  border-collapse: collapse;
}
th,
td {
  padding: 8px;
  text-align: left;
}
button.active {
  font-weight: bold;
  background-color: #c0f0e8;
}
</style>
