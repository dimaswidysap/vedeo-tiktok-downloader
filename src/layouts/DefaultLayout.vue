<script setup lang="ts">
import TheNavbar from "@/components/NavBar.vue";
</script>

<template>
  <main class="w-full bg-surface">
    <TheNavbar />
    <section class="w-full h-20 pt-36">
      <slot />
    </section>
  </main>
</template>
