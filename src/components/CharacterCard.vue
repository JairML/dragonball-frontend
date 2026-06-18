<template>
  <q-card class="character-card" flat bordered>
    <q-img :src="character.image" :alt="character.name" fit="contain" class="character-img" />
    <q-card-section>
      <div class="text-h6 text-weight-bold">{{ character.name }}</div>
      <div class="text-subtitle2 text-grey-7">{{ character.race }}</div>
    </q-card-section>
    <q-separator />
    <q-card-section class="q-pt-sm text-body2">
      <div><b>Ki:</b> {{ character.ki }}</div>
      <div><b>Género:</b> {{ character.gender }}</div>
      <div><b>Afiliación:</b> {{ character.affiliation }}</div>
    </q-card-section>
  </q-card>
</template>

<script setup>
defineProps({
  character: { type: Object, required: true },
})
</script>

<style scoped>
.character-card {
  width: 100%;
  border-radius: 12px;
  transition: transform 0.15s ease;
}
.character-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
}
.character-img {
  height: 260px;
  background: #f3f4f6;
  padding: 8px;
}
</style>
