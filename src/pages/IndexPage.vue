<template>
  <q-page class="db-page">
    <section class="db-hero">
      <h1 class="db-title">Dragon Ball</h1>
      <p class="db-subtitle">Explora los personajes del universo Dragon Ball</p>
    </section>
    <CharacterList />
  </q-page>
</template>

<script setup>
import CharacterList from '@/components/CharacterList.vue'
</script>

<style scoped>
.db-page {
  background: #f7f7f9;
}
.db-hero {
  text-align: center;
  padding: 36px 16px;
  background: linear-gradient(135deg, #ff7a00, #ff9e2c);
  color: white;
}
.db-title {
  margin: 0;
  font-size: 2.6rem;
  font-weight: 800;
  letter-spacing: 1px;
}
.db-subtitle {
  margin: 8px 0 0;
  opacity: 0.9;
}
</style>
