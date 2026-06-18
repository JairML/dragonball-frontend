<template>
  <q-layout view="hHh lpR fFf">
    <q-header elevated class="db-header">
      <q-toolbar>
        <q-toolbar-title class="text-weight-bold"> Dragon Ball API </q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup></script>

<style scoped>
.db-header {
  background: #ff7a00;
}
</style>
