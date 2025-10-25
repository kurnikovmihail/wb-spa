<template>
  <div>
    <h1>Stocks</h1>

    <!-- Фильтр по складу -->
    <div style="margin-bottom: 10px">
      <label for="warehouse">Склад:</label>
      <input
        v-model="filters.warehouse"
        id="warehouse"
        placeholder="Введите склад"
      />
      <button @click="applyFilters">Применить фильтр</button>
    </div>

    <!-- Сообщение о загрузке / ошибка -->
    <div v-if="loading">Загрузка данных...</div>
    <div v-else-if="error">{{ error }}</div>

    <!-- График -->
    <div
      v-if="!loading && !error && filteredStocks.length"
      style="margin-bottom: 20px"
    >
      <Bar :data="chartData" :options="chartOptions" />
    </div>

    <!-- Таблица данных -->
    <table v-if="!loading && !error" border="1" cellpadding="5">
      <thead>
        <tr>
          <th>Дата</th>
          <th>Дата изменения</th>
          <th>Артикул поставщика</th>
          <th>Размер</th>
          <th>Штрихкод</th>
          <th>Количество</th>
          <th>Поставка</th>
          <th>Реализация</th>
          <th>Общее количество</th>
          <th>Склад</th>
          <th>В пути к клиенту</th>
          <th>В пути от клиента</th>
          <th>ID товара</th>
          <th>Товар</th>
          <th>Категория</th>
          <th>Бренд</th>
          <th>SC код</th>
          <th>Цена</th>
          <th>Скидка</th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="item in paginatedStocks"
          :key="item.nm_id + '-' + (item.barcode ?? '')"
        >
          <td>{{ item.date }}</td>
          <td>{{ item.last_change_date }}</td>
          <td>{{ item.supplier_article }}</td>
          <td>{{ item.tech_size }}</td>
          <td>{{ item.barcode }}</td>
          <td>{{ item.quantity }}</td>
          <td>{{ item.is_supply }}</td>
          <td>{{ item.is_realization }}</td>
          <td>{{ item.quantity_full }}</td>
          <td>{{ item.warehouse_name }}</td>
          <td>{{ item.in_way_to_client }}</td>
          <td>{{ item.in_way_from_client }}</td>
          <td>{{ item.nm_id }}</td>
          <td>{{ item.subject }}</td>
          <td>{{ item.category }}</td>
          <td>{{ item.brand }}</td>
          <td>{{ item.sc_code }}</td>
          <td>{{ item.price }}</td>
          <td>{{ item.discount }}</td>
        </tr>
      </tbody>
    </table>

    <!-- Пагинация -->
    <div v-if="!loading && !error && totalPages > 1" class="pagination">
      <button @click="goToPage(1)" :disabled="currentPage === 1">1</button>
      <button @click="goToPage(currentPage - 1)" :disabled="currentPage === 1">
        &lt;
      </button>

      <button
        v-for="p in pagesToShow"
        :key="p"
        @click="goToPage(p)"
        :class="{ active: p === currentPage }"
      >
        {{ p }}
      </button>

      <button
        @click="goToPage(currentPage + 1)"
        :disabled="currentPage === totalPages"
      >
        &gt;
      </button>
      <button
        @click="goToPage(totalPages)"
        :disabled="currentPage === totalPages"
      >
        {{ totalPages }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import { getStocks } from "../api/wbApi";
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
} from "chart.js";
import { Bar } from "vue-chartjs";

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale
);

// состояние фильтра/данных/ошибок
const filters = ref({ warehouse: "" });
const stocks = ref([]); // исходный массив
const filteredStocks = ref([]); // отфильтрованный
const loading = ref(true);
const error = ref(null);

// --- пагинация ---
const currentPage = ref(1);
const itemsPerPage = 10; // можно менять
const totalPages = computed(() =>
  Math.max(1, Math.ceil(filteredStocks.value.length / itemsPerPage))
);

// показываем соседние страницы (range = 1: одна слева/справа)
const pagesToShow = computed(() => {
  const range = 1;
  let start = currentPage.value - range;
  let end = currentPage.value + range;
  if (start < 1) start = 1;
  if (end > totalPages.value) end = totalPages.value;
  const arr = [];
  for (let i = start; i <= end; i++) arr.push(i);
  return arr;
});

const paginatedStocks = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  return filteredStocks.value.slice(start, start + itemsPerPage);
});

function goToPage(page) {
  if (!page || isNaN(page)) return;
  if (page < 1) page = 1;
  if (page > totalPages.value) page = totalPages.value;
  currentPage.value = page;
}

// --- график ---
const chartData = ref({
  labels: [],
  datasets: [
    {
      label: "Количество товара на складе",
      data: [],
      backgroundColor: "rgba(75, 192, 192, 0.2)",
      borderColor: "rgba(75, 192, 192, 1)",
      borderWidth: 1,
    },
  ],
});
const chartOptions = {
  responsive: true,
  scales: { y: { beginAtZero: true } },
};

const updateChartData = () => {
  // используем filteredStocks
  const labels = filteredStocks.value.map(
    (it) => it.subject ?? it.nm_id ?? "unknown"
  );
  const data = filteredStocks.value.map((it) => Number(it.quantity) || 0);
  chartData.value.labels = labels;
  chartData.value.datasets[0].data = data;
};

// --- загрузка данных ---
onMounted(async () => {
  loading.value = true;
  error.value = null;
  try {
    const today = new Date();
    const formattedDate = today.toISOString().split("T")[0];

    const response = await getStocks({
      dateFrom: formattedDate,
      page: 1,
      limit: 100,
    });

    const dataArray = Array.isArray(response)
      ? response
      : Array.isArray(response?.data)
      ? response.data
      : [];

    stocks.value = dataArray;
    filteredStocks.value = stocks.value.slice();
    currentPage.value = 1;
    updateChartData();
  } catch (e) {
    console.error(e);
    const serverMsg =
      e?.response?.data || e?.message || "Ошибка при загрузке данных";
    error.value =
      typeof serverMsg === "string" ? serverMsg : JSON.stringify(serverMsg);
  } finally {
    loading.value = false;
  }
});


// --- фильтр ---
const applyFilters = () => {
  filteredStocks.value = stocks.value.filter((item) => {
    return (
      !filters.value.warehouse ||
      (item.warehouse_name || "")
        .toLowerCase()
        .includes(filters.value.warehouse.toLowerCase())
    );
  });
  currentPage.value = 1;
  updateChartData();
};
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
.pagination {
  margin-top: 12px;
  display: flex;
  gap: 8px;
  align-items: center;
  justify-content: center;
}
button.active {
  font-weight: bold;
  background: #e6f7f2;
}
button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
