<template>
  <div>
    <!-- Фильтры -->
    <div style="margin-bottom: 10px">
      <label for="warehouse">Склад:</label>
      <input
        v-model="filters.warehouse"
        type="text"
        id="warehouse"
        placeholder="Введите название склада"
      />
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
          <th>ID дохода</th>
          <th>Номер</th>
          <th>Дата</th>
          <th>Дата изменения</th>
          <th>Артикул поставщика</th>
          <th>Склад</th>
          <th>Сумма</th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="(item, index) in paginatedIncomes"
          :key="item.income_id + '-' + index"
        >
          <td>{{ item.income_id }}</td>
          <td>{{ item.number }}</td>
          <td>{{ item.date }}</td>
          <td>{{ item.last_change_date }}</td>
          <td>{{ item.supplier_article }}</td>
          <td>{{ item.warehouse_name }}</td>
          <td>{{ item.total_price }}</td>
        </tr>
      </tbody>
    </table>

    <!-- Пагинация -->
    <div v-if="totalPages > 1" style="margin-top: 20px">
      <!-- Кнопка на первую страницу -->
      <button @click="goToPage(1)" :disabled="currentPage === 1">1</button>
      <!-- Кнопка для перехода на предыдущую страницу -->
      <button @click="goToPage(currentPage - 1)" :disabled="currentPage === 1">
        &lt;
      </button>

      <!-- Отображение соседних страниц -->
      <button
        v-for="page in pagesToShow"
        :key="page"
        @click="goToPage(page)"
        :class="{ active: page === currentPage }"
      >
        {{ page }}
      </button>

      <!-- Кнопка для перехода на следующую страницу -->
      <button @click="goToPage(currentPage + 1)" :disabled="currentPage === totalPages">
        &gt;
      </button>
      <!-- Кнопка на последнюю страницу -->
      <button @click="goToPage(totalPages)" :disabled="currentPage === totalPages">
        {{ totalPages }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import { getIncomes } from "../api/wbApi";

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

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement
);

// Компонент графика
const LineChart = Line;

const filters = ref({
  warehouse: "",
});

const allIncomes = ref([]); // оригинальный массив
const incomes = ref([]); // данные для отображения
const loading = ref(true);
const error = ref(null);

// Данные для графика
const chartData = ref({
  labels: [],
  datasets: [
    {
      label: "Количество доходов",
      data: [],
      fill: false,
      borderColor: "rgb(75, 192, 192)",
      tension: 0.1,
    },
  ],
});

const chartOptions = {
  responsive: true,
  plugins: {
    legend: {
      display: true,
      position: "top",
    },
  },
};

// Пагинация
const currentPage = ref(1);
const itemsPerPage = 10;

// Считаем количество страниц
const totalPages = computed(() => {
  return Math.ceil(incomes.value.length / itemsPerPage);
});

// Генерация массива страниц для отображения
const pagesToShow = computed(() => {
  const range = 1; // Показывать по 2 страницы до и после текущей
  const pagesArray = [];
  let start = currentPage.value - range;
  let end = currentPage.value + range;

  // Проверка, чтобы страницы не выходили за границы
  if (start < 1) start = 1;
  if (end > totalPages.value) end = totalPages.value;

  for (let i = start; i <= end; i++) {
    pagesArray.push(i);
  }

  return pagesArray;
});

// Функция для получения отображаемых данных на текущей странице
const paginatedIncomes = computed(() => {
  const startIndex = (currentPage.value - 1) * itemsPerPage;
  const endIndex = startIndex + itemsPerPage;
  return incomes.value.slice(startIndex, endIndex);
});

// Функция обновления графика
function updateChart() {
  const counts = {};
  incomes.value.forEach((item) => {
    if (!counts[item.date]) counts[item.date] = 0;
    counts[item.date]++;
  });
  chartData.value.labels = Object.keys(counts).sort();
  chartData.value.datasets[0].data = Object.keys(counts)
    .sort()
    .map((date) => counts[date]);
}

// Загружаем данные при монтировании
onMounted(async () => {
  try {
    const response = await getIncomes({
      dateFrom: "2025-10-01",
      dateTo: "2025-10-17",
      page: 1,
      limit: 100,
    });
    allIncomes.value = response.data;
    incomes.value = response.data;
    updateChart();
  } catch (e) {
    error.value = "Ошибка при загрузке данных";
  } finally {
    loading.value = false;
  }
});

// Функция применения фильтров
function applyFilters() {
  incomes.value = allIncomes.value.filter((item) => {
    return (
      !filters.value.warehouse ||
      item.warehouse_name
        .toLowerCase()
        .includes(filters.value.warehouse.toLowerCase())
    );
  });
  updateChart(); // обновляем график после фильтрации
}

// Функция для перехода на страницу
function goToPage(page) {
  if (page < 1 || page > totalPages.value) return; // проверяем границы
  currentPage.value = page;
}
</script>

<style scoped>
button.active {
  font-weight: bold;
  background-color: #ddd;
}
button {
  margin: 0 5px;
}
button:disabled {
  background-color: #f0f0f0;
  cursor: not-allowed;
}
</style>
