<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const password = ref('')
const ranking = ref<string[]>([])
const loaded = ref(false)
const searched = ref(false)
const rank = ref<number | null>(null)

const total = computed(() => ranking.value.length)

const percentage = computed(() => {
    if (rank.value === null || total.value === 0) return '0'
    return ((rank.value / total.value) * 100).toFixed(4)
})

// 載入混合密碼排名
onMounted(async () => {
    try {
        const response = await fetch(
            `${import.meta.env.BASE_URL}mixed-ranking.json`
        )

        if (!response.ok) {
            throw new Error('Failed to load ranking')
        }

        ranking.value = await response.json()
        loaded.value = true
    } catch (error) {
        console.error('Ranking loading error:', error)
    }
})

// 查詢排名
function search() {
    if (!password.value || !loaded.value) return

    const index = ranking.value.indexOf(password.value)

    rank.value = index === -1 ? null : index + 1
    searched.value = true
}

function handleInput() {
    searched.value = false
    rank.value = null
}

function clearPassword() {
    password.value = ''
    searched.value = false
    rank.value = null
}
</script>

<template>
    <main class="page">
        <section class="container">
            <h1>Mixed Password Ranking</h1>
            <p class="subtitle">FLA Password Guessing Model</p>

            <!-- 密碼輸入 -->
            <div class="password-display">
                <input v-model="password" @input="handleInput" @keydown.enter="search" type="text" autocomplete="off"
                    spellcheck="false" placeholder="Enter password" />

                <button class="clear-button" @click="clearPassword">
                    Clear
                </button>
            </div>

            <p class="hint">
                Enter an 4-8 digit alphanumeric and symbolic password
            </p>

            <!-- 查詢按鈕 -->
            <button class="search-button" :disabled="!password || !loaded" @click="search">
                {{ loaded ? 'Check Ranking' : 'Loading data...' }}
            </button>

            <!-- 查詢結果 -->
            <section v-if="searched" class="result">
                <template v-if="rank !== null">
                    <p class="result-label">Password Found</p>
                    <h2>#{{ rank.toLocaleString() }}</h2>

                    <div class="result-info">
                        <div>
                            <span>Top Percentage</span>
                            <strong>{{ percentage }}%</strong>
                        </div>

                        <div>
                            <span>Total Passwords</span>
                            <strong>{{ total.toLocaleString() }}</strong>
                        </div>
                    </div>
                </template>

                <template v-else>
                    <p class="result-label">Password Not Found</p>
                    <h2 class="not-found">Not Ranked</h2>
                    <p class="result-description">
                        This password does not exist in the ranking list.
                    </p>
                </template>
            </section>

            <p v-if="!loaded" class="loading">
                Loading ranking data...
            </p>
        </section>
    </main>
</template>

<style scoped>
.page {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 80px 16px 24px;
    background: #f5f5f5;
    color: #222;
    font-family: Arial, sans-serif;
}

.container {
    width: 100%;
    max-width: 380px;
    text-align: center;
}

h1 {
    font-size: 26px;
    margin-bottom: 6px;
}

.subtitle {
    color: #888;
    font-size: 13px;
    margin-bottom: 30px;
}

.password-display {
    display: flex;
    gap: 8px;
}

.password-display input {
    flex: 1;
    min-width: 0;
    height: 52px;
    padding: 0 16px;
    border: 1px solid #ddd;
    border-radius: 8px;
    background: white;
    font-size: 18px;
    text-align: center;
    outline: none;
}

.password-display input:focus {
    border-color: #555;
}

.clear-button {
    border: none;
    border-radius: 8px;
    padding: 0 14px;
    background: #e5e5e5;
    cursor: pointer;
}

.hint {
    font-size: 12px;
    color: #999;
    margin: 10px 0 20px;
}

.search-button {
    width: 100%;
    height: 50px;
    margin-top: 10px;
    border: none;
    border-radius: 8px;
    background: #252525;
    color: white;
    font-size: 15px;
    cursor: pointer;
}

.search-button:disabled {
    background: #aaa;
    cursor: not-allowed;
}

.result {
    margin-top: 28px;
    padding: 22px;
    border-radius: 10px;
    background: white;
}

.result-label {
    color: #888;
    font-size: 13px;
    margin: 0;
}

.result h2 {
    font-size: 34px;
    margin: 12px 0 20px;
}

.not-found {
    color: #999;
}

.result-description {
    font-size: 13px;
    color: #888;
}

.result-info {
    display: flex;
    justify-content: space-around;
    gap: 12px;
    border-top: 1px solid #eee;
    padding-top: 16px;
}

.result-info div {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.result-info span {
    font-size: 11px;
    color: #999;
}

.result-info strong {
    font-size: 15px;
}

.loading {
    font-size: 12px;
    color: #999;
    margin-top: 16px;
}
</style>
