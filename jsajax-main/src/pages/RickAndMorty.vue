<script setup>
import axios from "axios";
import { computed, onBeforeUnmount, reactive, ref } from "vue";
import CharacterCard from "../components/CharacterCard.vue";

let characters = ref([]);
let pagination = ref({
    count: 0,
    pages: 0,
    next: null,
    prev: null,
});

let current = ref(1);
let searchInput = ref('');
let filters = reactive({
    status: '',
    gender: ''
});
let isLoading = ref(false);
let requestError = ref('');
let searchTimeout = null;

await getCharacters(current.value);

async function getCharacters(page) {
    clearTimeout(searchTimeout);
    searchTimeout = null;
    isLoading.value = true;
    requestError.value = '';

    let params = new URLSearchParams();
    params.set('page', String(page));

    let name = searchInput.value.trim();
    if (name) params.set('name', name);
    if (filters.status) params.set('status', filters.status);
    if (filters.gender) params.set('gender', filters.gender);

    try {
        let res = await axios.get(`https://rickandmortyapi.com/api/character?${params.toString()}`);
        characters.value = res.data.results;
        pagination.value = res.data.info;
        current.value = page;
    } catch (error) {
        if (!axios.isAxiosError(error)) throw error;
        requestError.value = error.response?.data?.error || 'Unable to load characters. Please try again.';
    } finally {
        isLoading.value = false;
    }
}

async function next() {
    await getCharacters(current.value + 1);
}

async function prev() {
    await getCharacters(current.value - 1);
}

function setFilter(filter, value) {
    filters[filter] = filters[filter] === value ? '' : value;
    getCharacters(1);
}

function clearAll() {
    filters.status = '';
    filters.gender = '';
    searchInput.value = '';
    getCharacters(1);
}

let pages = computed(() => {
    let pages = [];
    for (let i = 1; i <= 3; i++) {
        pages[i] = i;
    }
    if (current.value > 6) {
        pages.push("...");
    }

    for (
        let i = current.value - 2;
        i <= current.value + 2 && i <= pagination.value.pages;
        i++
    ) {
        pages[i] = i;
    }
    if (current.value < pagination.value.pages - 2) pages.push("...");

    for (let i = pagination.value.pages - 2; i <= pagination.value.pages; i++) {
        pages[i] = i;
    }

    return pages.filter((p) => p);
});

//debounce
function search() {
    clearTimeout(searchTimeout);
    searchTimeout = setTimeout(async () => {
        searchTimeout = null;
        await getCharacters(1);
    }, 1000);
}

onBeforeUnmount(() => clearTimeout(searchTimeout));

</script>
<template>
    <div class="container">

        <div class="field has-addons">
            <div class="control is-expanded">
                <input @input="search" v-model="searchInput" :disabled="isLoading" class="input" type="text" placeholder="Find a character">
            </div>
            <div class="control">
                <button class="button is-info" :class="{ 'is-loading': isLoading }" :disabled="isLoading" @click="search">
                    Search
                </button>
            </div>
        </div>

        <div class="field is-grouped is-grouped-multiline" aria-label="Character filters">
            <div class="control">
                <p class="label mb-1">Status</p>
                <div class="buttons has-addons mb-0" role="group" aria-label="Filter by status">
                    <button
                        v-for="status in ['alive', 'dead', 'unknown']"
                        :key="status"
                        class="button is-small"
                        :class="filters.status === status ? 'is-link' : 'is-light'"
                        :aria-pressed="filters.status === status"
                        :disabled="isLoading"
                        @click="setFilter('status', status)"
                    >
                        {{ status.charAt(0).toUpperCase() + status.slice(1) }}
                    </button>
                </div>
            </div>
            <div class="control">
                <p class="label mb-1">Gender</p>
                <div class="buttons has-addons mb-0" role="group" aria-label="Filter by gender">
                    <button
                        v-for="gender in ['female', 'male', 'genderless', 'unknown']"
                        :key="gender"
                        class="button is-small"
                        :class="filters.gender === gender ? 'is-link' : 'is-light'"
                        :aria-pressed="filters.gender === gender"
                        :disabled="isLoading"
                        @click="setFilter('gender', gender)"
                    >
                        {{ gender.charAt(0).toUpperCase() + gender.slice(1) }}
                    </button>
                </div>
            </div>
            <div class="control">
                <p class="label mb-1">&nbsp;</p>
                <button
                    class="button is-danger is-outlined"
                    :disabled="isLoading || (!filters.status && !filters.gender && !searchInput)"
                    @click="clearAll"
                >
                    Clear All
                </button>
            </div>
        </div>

        <div v-if="requestError" class="notification is-danger" role="alert">
            {{ requestError }}
        </div>

        <nav class="pagination is-centered" role="navigation" aria-label="pagination">
            <button class="pagination-previous" :disabled="isLoading || !pagination.prev" @click="prev">
                Previous
            </button>
            <button class="pagination-next" :disabled="isLoading || !pagination.next" @click="next">
                Next page
            </button>
            <ul class="pagination-list">
                <li v-for="page in pages">
                    <span v-if="page === '...'" class="pagination-ellipsis">&hellip;</span>
                    <button v-else-if="page === current" class="pagination-link is-current" :disabled="isLoading"
                        :aria-label="`Page ${page}`"
                        aria-current="page">
                        {{ page }}
                    </button>
                    <button v-else class="pagination-link" :disabled="isLoading" :aria-label="`Go to page ${page}`"
                        @click="getCharacters(page)">
                        {{ page }}
                    </button>
                </li>

                <!-- <li><button class="pagination-link" aria-label="Goto page 1">1</button></li>
                <li><span class="pagination-ellipsis">&hellip;</span></li>
                <li><button class="pagination-link" aria-label="Goto page 45">45</button></li>
                <li>
                    <button class="pagination-link is-current" aria-label="Page 46" aria-current="page">46</button>
                </li>
                <li><button class="pagination-link" aria-label="Goto page 47">47</button></li>
                <li><span class="pagination-ellipsis">&hellip;</span></li>
                <li><button class="pagination-link" aria-label="Goto page 86">86</button></li> -->
            </ul>
        </nav>
        <div class="columns is-multiline">
            <div class="column is-3" v-for="character in characters">
                <CharacterCard :character="character"></CharacterCard>
            </div>
        </div>
    </div>
</template>