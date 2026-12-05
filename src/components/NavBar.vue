<script setup>
import { ref } from "vue";
import ListNavigations from "./ListNavigations.vue";
import PreviewVedeo from "./PreviewVedeo.vue";

const isActive = ref(false);
const toggleMove = () => {
  isActive.value = !isActive.value;
};
</script>
<template>
  <header
    class="w-full h-20 bg-surface border-b-4 md:border-b-2 px-2 items-center flex fixed z-50"
  >
    <section
      class="relative w-full h-full flex justify-between bg-surface z-1 items-center"
    >
      <a href="#" class="inline-block group focus:outline-none">
        <div
          class="relative inline-flex items-center gap-2.5 bg-secondary border-[3.5px] border-[#121212] rounded-2xl px-4 py-1.5 -rotate-2 shadow-[5px_5px_0px_#121212] group-hover:rotate-0 group-hover:scale-105 transition-transform duration-150"
        >
          <!-- Ikon Petir Pink dengan Garis Tepi Hitam -->
          <svg class="w-6 h-6 shrink-0" viewBox="0 0 24 24" fill="none">
            <path
              d="M13 2L4 14H11L9 22L20 10H13L13 2Z"
              fill="#FF5D8F"
              stroke="#121212"
              stroke-width="2.5"
              stroke-linejoin="round"
            />
          </svg>

          <!-- Teks TIK-ZAP! -->
          <span
            class="font-comic text-3xl sm:text-2xl text-[#121212] tracking-wider leading-none pt-0.5 select-none"
          >
            TIK-ZAP!
          </span>
        </div>
      </a>
      <button
        @click="toggleMove"
        type="button"
        aria-label="Buka Menu"
        class="md:hidden inline-flex items-center justify-center bg-secondary text-[#121212] w-12 h-11 rounded-full border-[3px] border-dark shadow-[3px_3px_0px_#121212] hover:bg-[#ffdf38] active:translate-x-0.5 active:translate-y-0.5 active:shadow-[1px_1px_0px_#121212] transition-all duration-150 cursor-pointer"
      >
        <svg
          class="w-5 h-5 stroke-[#121212]"
          viewBox="0 0 24 24"
          fill="none"
          stroke-width="3"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <line x1="4" y1="7" x2="20" y2="7" />
          <line x1="4" y1="12" x2="20" y2="12" />
          <line x1="4" y1="17" x2="20" y2="17" />
        </svg>
      </button>
      <ListNavigations class="hidden md:flex" />
    </section>

    <section
      :class="
        isActive
          ? 'translate-y-full  border-b-4 border-dark md:hidden'
          : 'translate-y-0 shadow-none'
      "
      class="absolute bg-surface h-full w-full left-0 transition-all duration-150 ease-in-out"
    >
      <ListNavigations :class="isActive ? 'opacity-100' : 'opacity-0'" />
    </section>
  </header>
</template>
<style scoped>
.font-comic {
  font-family: "Teko", sans-serif;
}

/* Membuat ekor balon kata (speech bubble tail) di sudut kiri bawah */
.speech-tail::before {
  content: "";
  position: absolute;
  bottom: -14px;
  left: 22px;
  width: 0;
  height: 0;
  border-left: 11px solid transparent;
  border-right: 11px solid transparent;
  border-top: 14px solid #121212; /* Warna garis tepi hitam */
  z-index: 1;
}

.speech-tail::after {
  content: "";
  position: absolute;
  bottom: -9px;
  left: 25px;
  width: 0;
  height: 0;
  border-left: 8px solid transparent;
  border-right: 8px solid transparent;
  border-top: 10px solid #ffd60a;
  z-index: 2;
}
</style>
