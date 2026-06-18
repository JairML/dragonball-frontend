<template>
  <div>
    <SearchBar v-model="search" />

    <div class="text-center text-grey-7 q-mb-sm" v-if="!loading && !error">
      Mostrando {{ filteredCharacters.length }} de {{ characters.length }} personajes
    </div>

    <div v-if="loading" class="flex flex-center q-pa-xl">
      <q-spinner color="orange" size="3em" />
    </div>

    <div v-else-if="error" class="text-center text-negative q-pa-xl">
      {{ error }}
    </div>

    <div v-else class="row q-col-gutter-md q-pa-md">
      <div
        v-for="character in filteredCharacters"
        :key="character.id"
        class="col-12 col-sm-6 col-md-4 col-lg-3"
      >
        <CharacterCard :character="character" />
      </div>

      <div
        v-if="filteredCharacters.length === 0"
        class="col-12 text-center text-grey q-pa-xl"
      >
        No se encontraron personajes con "{{ search }}".
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'
import SearchBar from './SearchBar.vue'
import CharacterCard from './CharacterCard.vue'

const characters = ref([])
const search = ref('')
const loading = ref(true)
const error = ref('')

const filteredCharacters = computed(() => {
  const term = search.value.trim().toLowerCase()
  if (!term) return characters.value
  return characters.value.filter((c) => c.name.toLowerCase().includes(term))
})

async function loadCharacters() {
  loading.value = true
  error.value = ''
  try {
    const baseUrl = 'https://dragonball-api.com/api/characters'
    const first = await axios.get(baseUrl)
    let all = first.data.items
    const totalPages = first.data.meta.totalPages
    for (let page = 2; page <= totalPages; page++) {
      const res = await axios.get(`${baseUrl}?page=${page}`)
      all = all.concat(res.data.items)
    }
    characters.value = all
  } catch (e) {
    console.error(e)
    error.value = 'No se pudieron cargar los personajes. Revisa tu conexión.'
  } finally {
    loading.value = false
  }
}

onMounted(loadCharacters)
</script>
