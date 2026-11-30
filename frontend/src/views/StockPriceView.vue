<script setup>
import { ref, computed } from 'vue'
import { useRoute, RouterLink } from 'vue-router'
import { Line } from 'vue-chartjs'

import {
    Chart as ChartJS,
    Title,
    Tooltip,
    Legend,
    LineElement,
    PointElement,
    CategoryScale,
    LinearScale
} from 'chart.js'

ChartJS.register (
    Title,
    Tooltip,
    Legend,
    LineElement,
    PointElement,
    CategoryScale,
    LinearScale
)

const route = useRoute()

// 銘柄一覧画面から受け取った銘柄コード、銘柄名
const code = route.params.code
const coName = route.query.coName

// 日付の表示方法変換（画面表示用）
const formatDate = (date) => {
    const [year, month, day] = date.split('-')

    return `${year}/${Number(month)}/${Number(day)}`
}

// Dateをyyyy-MM-dd形式へ変換（内部処理用）
const toDateString = (date) => {
    const year = date.getFullYear()
    const month = String(date.getMonth() + 1).padStart(2, '0')
    const day = String(date.getDate()).padStart(2, '0')

    return `${year}-${month}-${day}`
}

// 取得可能な最古日（今日から２年前）
const minDate = new Date()
minDate.setFullYear(minDate.getFullYear() - 2)

const minDateString = toDateString(minDate)

// 取得可能な最新日（今日から１２週間前）
const maxDate = new Date()
maxDate.setDate(maxDate.getDate() - 12 * 7)

const maxDateString = toDateString(maxDate)

// 開始日の初期値（取得可能な最新日の１か月前）
const defaultStartDate = new Date(maxDate)
defaultStartDate.setMonth(defaultStartDate.getMonth() - 1)

const defaultStartDateString = toDateString(defaultStartDate)

// 初期値を設定
const startDate = ref(defaultStartDateString)
const endDate = ref(maxDateString)

// エラーメッセージ
const errorMessage = ref('')

// エラーメッセージ表示用の日付
const availablePeriodText = `${formatDate(minDateString)} ～ ${formatDate(maxDateString)}`

// Spring Bootから取得した四本値
const stockPrices = ref([])

// 現在表示している月のページ
const currentPage = ref(1)

// 移動先ページ
const pageInput = ref(1)

// 四本値を年月ごとにグループ分け
const monthlyStockPrices = computed(() => {
    const groups = {}

    stockPrices.value.forEach(price => {
        const yearMonth = price.date.substring(0, 7)

        if (!groups[yearMonth]) {
            groups[yearMonth] = []
        }

        groups[yearMonth].push(price)
    })
    
    return Object.entries(groups).map(([yearMonth, prices]) => ({
        yearMonth,
        prices
    }))
})

// 指定したページへ移動
const goToPage = () => {
    const page = Number(pageInput.value)

    if (page >= 1 && page <= totalPages.value) {
        currentPage.value = page
        pageInput.value = page
    }
}

// 月ごとの総ページ数
const totalPages = computed(() => {
    return monthlyStockPrices.value.length
})

// 現在のページに表示する１か月分
const displayedStockPrices = computed(() => {
    const currentMonth = monthlyStockPrices.value[currentPage.value - 1]

    return currentMonth ? currentMonth.prices : []
})

// 現在表示している年月
const displayedYearMonth = computed(() => {
    const currentMonth = monthlyStockPrices.value[currentPage.value - 1]

    if (!currentMonth) {
        return ''
    }

    const [year, month] = currentMonth.yearMonth.split('-')

    return `${year}年${Number(month)}月`
})

// 前の月へ
const previousPage = () => {
    if (currentPage.value > 1) {
        currentPage.value--
        pageInput.value = currentPage.value
    }
}

// 次の月へ
const nextPage = () => {
    if (currentPage.value < totalPages.value) {
        currentPage.value++
        pageInput.value = currentPage.value
    }
}

// データをグラフ用に変換
const chartData = computed(() => ({
    labels: displayedStockPrices.value.map(price => formatDate(price.date)),

    datasets: [
        {
            label: '始値',
            data: stockPrices.value.map(price => price.open),
            borderColor: 'orange',
            backgroundColor: 'orange',
            tension: 0.2
        },
        {
            label: '終値',
            data: stockPrices.value.map(price => price.close),
            borderColor: 'green',
            backgroundColor: 'green',
            tension: 0.2
        },
        {
            label: '高値',
            data: stockPrices.value.map(price => price.high),
            borderColor: 'red',
            backgroundColor: 'red',
            tension: 0.2
        },
        {
            label: '安値',
            data: stockPrices.value.map(price => price.low),
            borderColor: 'blue',
            backgroundColor: 'blue',
            tension: 0.2
        }
    ]
}))

// グラフの設定
const chartOptions = {
    responsive: true,
    maintainAspectRatio: false,

    interaction: {
        mode: 'index',
        intersect: false
    },

    plugins: {
        title: {
            display: true,
            text: '【株価四本値推移】',
            font: {
                size: 24
            }
        },

        legend: {
            display: true,
            labels: {
                font: {
                    size: 16
                }
            }
        },

        tooltip: {
            enabled: true,
            callbacks: {
                label: (context) => {
                    return context.dataset.label
                        + ':'
                        + context.parsed.y.toLocaleString()
                        + '円'
                }
            }
        }
    },

    scales: {
        y: {
            title: {
                display: true,
                text: '株価（円）',
                font: {
                    size: 16
                }
            }
        },

        x: {
            title: {
                display: true,
                text: '日付',
                font: {
                    size: 16
                }
            }
        }
    }
}

// 株価四本値を取得
const fetchStockPrices = async () => {
    try {
        errorMessage.value = ''

        // 未入力チェック
        if (!startDate.value || !endDate.value) {
            errorMessage.value = '取得可能期間内の日付を指定してください' +
                                    '\n' +
                                    '取得可能期間：' + availablePeriodText
            return
        }

        // 開始日と終了日の前後チェック
        if (startDate.value > endDate.value) {
            errorMessage.value = '開始日は終了日以前の日付を指定してください'
            return
        }

        // 取得可能期間外チェック
        const isOutsideAvailablePeriod =
            startDate.value < minDateString ||
            startDate.value > maxDateString ||
            endDate.value < minDateString ||
            endDate.value > maxDateString

            if (isOutsideAvailablePeriod) {
                errorMessage.value = '取得可能期間内の日付を指定してください' +
                                    '\n' +
                                    '取得可能期間：' + availablePeriodText
                return
            }

        const url = 
            'http://localhost:8080/api/stockPrices' +
            '?code=' + code +
            '&startDate=' + startDate.value +
            '&endDate=' + endDate.value

        const response = await fetch(url)

        if (!response.ok) {
            throw new Error('株価四本値の取得に失敗しました')
        }

        stockPrices.value = await response.json()

        // 新しく検索したら最初の月へ戻す
        currentPage.value = 1
        pageInput.value = 1

        if (stockPrices.value.length === 0) {
            errorMessage.value = '表示できるデータが存在しません'
        }
    } catch (error) {
        console.error(error)
        errorMessage.value = '株価四本値の取得中にエラーが発生しました'
    }
}

</script>

<template>
    <main class="stock-price-page">

        <p class="stock-info">
            {{ code }}　{{ coName }}
        </p>
        
        <div class="period">
            <div class="period-title">期間</div>

            <p class="available-period">
                取得可能期間：{{ availablePeriodText }}
            </p>

            <div class="period-input">
            <input
                class="date-input"
                v-model="startDate"
                type="date"
            />

            <span class="date-separator"> ～ </span>

            <input
                class="date-input"
                v-model="endDate"
                type="date"
            />

            <button
            class="display-button"
            @click="fetchStockPrices"
            >
                表示
            </button>
            </div>
        </div>

        <p 
            v-if="errorMessage"
            class="error-message"
        >
            {{ errorMessage }}
        </p>

        <div
            v-if="stockPrices.length > 0"
            class="chart-area"
        >
            <Line
                :data="chartData"
                :options="chartOptions"
            />
        </div>

        <h2
            v-if="displayedStockPrices.length > 0"
            class="displayed-month"
        >
            {{ displayedYearMonth }}
        </h2>

        <table 
            v-if="stockPrices.length > 0"
            class="price-table"    
        >
            <thead>
                <tr>
                    <th>日付</th>
                    <th>始値（円）</th>
                    <th>高値（円）</th>
                    <th>安値（円）</th>
                    <th>終値（円）</th>
                    <th>出来高（株）</th>
                </tr>
            </thead>

            <tbody>
                <tr
                    v-for="price in displayedStockPrices"
                    :key="price.date"
                >
                    <td>{{ formatDate(price.date) }}</td>
                    <td>{{ price.open.toLocaleString() }}</td>
                    <td>{{ price.high.toLocaleString() }}</td>
                    <td>{{ price.low.toLocaleString() }}</td>
                    <td>{{ price.close.toLocaleString() }}</td>
                    <td>{{ price.volume.toLocaleString() }}</td>
                </tr>
            </tbody>
        </table>

        <div
            v-if="totalPages > 1"
            class="price-pagination"
        >
            <button
                class="page-button"
                :disabled="currentPage === 1"
                @click="previousPage"
            >
                前へ
            </button>

            <div class="page-jump">
                <input
                    v-model="pageInput"
                    type="number"
                    min="1"
                    :max="totalPages"
                    class="page-input"
                    @keyup.enter="goToPage"
                />

                <span>
                    / {{ totalPages }}
                </span>

                <button
                    class="jump-button"
                    @click="goToPage"
                >
                    移動
                </button>
            </div>

            <button
                class="page-button"
                :disabled="currentPage === totalPages"
                @click="nextPage"
            >
                次へ
            </button>
        </div>
        
        <div class="back-button-area">
            <RouterLink to="/" class="back-button">
                銘柄一覧に戻る
            </RouterLink>
        </div>
    </main>
</template>

<style scoped>
    .price-table {
        border-collapse: collapse;
        width: 100%;
        margin-bottom: 50px;
    }

    .price-table th,
    .price-table td {
        border: 1px solid #cccccc;
        padding: 8px 12px;
    }

    .price-table th {
        background-color: #e3f9fdf3;
        font-weight: bold;
        text-align: center;
    }

    .price-table td {
        text-align: right;
    }

    .price-table td:first-child {
        text-align: center;
    }

    .back-button-area {
        text-align: center;
        margin-bottom: 30px;
    }

    .back-button {
        display: inline-block;
        font-weight: bold;
        padding: 10px 24px;
        background-color: #60bbdc;
        color: white;
        text-decoration: none;
        border-radius: 6px;
        font-weight: bold;
    }

    .back-button:hover {
        background-color: #2f9ca5;
    }

    .period {
        margin-top: 30px;
        margin-bottom: 30px;
    }

    .period-title {
        font-size: 20px;
        font-weight: bold;
        margin-bottom: 10px;
    }

    .period-input {
        display: flex;
        align-items: center;
    }

    .display-button {
        margin-left: 16px;
        padding: 9px 24px;

        font-size: 17px;
        font-weight: bold;

        background-color: #60bbdc;
        color: white;

        border: none;
        border-radius: 6px;

        cursor: pointer;
    }

    .display-button:hover {
        background-color: #2f9ca5;
    }

    .stock-price-page {
        width: 90%;
        max-width: 1400px;
        margin: 0 auto;
        padding: 70px 0 40px;
    }

    .chart-area {
        width: 100%;
        height: 450px;
        margin: 30px 0 50px;
    }

    .stock-info {
        font-size: 22px;
        font-weight: bold;
    }

    .date-input {
        font-size: 17px;
        padding: 8px 12px;
    }

    .date-separator {
        font-size: 18px;
        margin: 0 8px;
    }

    .error-message {
        white-space: pre-line;
        color: #d32f2f;
        font-size: 16px;
        font-weight: bold;
        margin: 15px 0;
    }
    
    .available-period {
        margin: 0 0 10px;
        color: #555555;
        font-size: 15px;
    }

    .disabled-month {
        margin: 0 0 15px;
        font-size: 20px;
        text-align: center;
    }

    .price-pagination {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 20px;
        margin: 0 0 50px;
    }

    .page-button {
        padding: 10px 24px;
        font-size: 16px;
        font-weight: bold;
        color: white;
        background-color: #60bbdc;
        border: none;
        border-radius: 6px;
        cursor: pointer;
    }

    .page-button:hover:not(:disabled) {
        background-color: #2f9ca5;
    }

    .page-button:disabled {
        background-color: #cccccc;
        cursor: default;
    }

    .page-number {
        font-size: 17px;
        font-weight: bold;
    }

    .page-jump {
        display: flex;
        align-items: center;
        gap: 8px;
        font-size: 17px;
    }

    .page-input {
        width:65px;
        padding: 8px;
        font-size: 17px;
        text-align: center;
    }

    .jump-button {
        padding: 9px 16px;
        font-size: 16px;
        background-color: white;
        color: #2f9ca5;
        border: 1px solid #2f9ca5;
        border-radius: 6px;
    }
</style>