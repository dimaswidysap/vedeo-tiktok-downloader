<script setup lang="ts">
import TheNavbar from "@/components/NavBar.vue";
</script>

<template>
  <div class="w-full h-screen flex items-center flex-col">
    <TheNavbar />

    <div>
      <TheSidebar />
      <main class="flex-1 p-6">
        <slot />
      </main>
    </div>
  </div>
</template>
