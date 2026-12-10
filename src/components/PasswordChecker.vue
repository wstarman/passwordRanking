<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const password = ref('')
const ranking = ref<string[]>([])
const loading = ref(false)
const loaded = ref(false)
const searched = ref(false)
const rank = ref<number | null>(null)

const total = computed(() => ranking.value.length)

const percentage = computed(() => {
    if (rank.value === null || total.value === 0) return '0'
    return ((rank.value / total.value) * 100).toFixed(6)
})

// 載入排名資料
onMounted(async () => {
    try {
        const response = await fetch(`${import.meta.env.BASE_URL}ranking.json`)
        if (!response.ok) throw new Error('Failed to load ranking')

        ranking.value = await response.json()
        loaded.value = true
    } catch (error) {
        console.error('Ranking loading error:', error)
    }
})

// 輸入數字
function appendNumber(num: string) {
    if (password.value.length >= 8) return
    password.value += num
    searched.value = false
}

// 刪除最後一位
function backspace() {
    password.value = password.value.slice(0, -1)
    searched.value = false
}

// 清空
function clearPassword() {
    password.value = ''
    searched.value = false
}

// 查詢排名
function search() {
    if (password.value.length < 4 || password.value.length > 8) return
    if (!loaded.value) return

    loading.value = true

    const index = ranking.value.indexOf(password.value)

    rank.value = index === -1 ? null : index + 1
    searched.value = true

    loading.value = false
}

function handleInput(event: Event) {
    const target = event.target as HTMLInputElement
    password.value = target.value.replace(/\D/g, '').slice(0, 8)
    searched.value = false
}
</script>

<template>
    <main class="page">
        <section class="container">
            <h1>Password Ranking</h1>
            <p class="subtitle">FLA Password Guessing Model</p>

            <!-- 密碼顯示 -->
            <div class="password-display">
                <input :value="password" @input="handleInput" @keydown.enter="search" type="text" inputmode="numeric"
                    maxlength="8" placeholder="Enter password" />
                <button class="clear-button" @click="clearPassword">
                    Clear
                </button>
            </div>

            <p class="hint">Enter a 4–8 digit password</p>

            <!-- 九宮格鍵盤 -->
            <div class="keypad">
                <button v-for="n in 9" :key="n" class="key" @click="appendNumber(String(n))">
                    {{ n }}
                </button>

                <button class="key secondary" @click="clearPassword">
                    C
                </button>

                <button class="key" @click="appendNumber('0')">
                    0
                </button>

                <button class="key secondary" @click="backspace">
                    ⌫
                </button>
            </div>

            <!-- 查詢按鈕 -->
            <button class="search-button" :disabled="password.length < 4 || password.length > 8 || !loaded"
                @click="search">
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
* {
    box-sizing: border-box;
}

.page {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 24px 16px;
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
    font-size: 22px;
    letter-spacing: 3px;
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

.keypad {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
}

.key {
    height: 65px;
    border: none;
    border-radius: 10px;
    background: white;
    font-size: 22px;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.15s;
}

.key:hover {
    background: #e8e8e8;
}

.key:active {
    background: #d5d5d5;
}

.secondary {
    background: #e9e9e9;
}

.search-button {
    width: 100%;
    height: 50px;
    margin-top: 20px;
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

@media (max-width: 400px) {
    .container {
        max-width: 340px;
    }

    .key {
        height: 58px;
    }
}
</style>
