<script setup>
import { ref } from "vue";
import PreviewVedeo from "./PreviewVedeo.vue";

const pastedText = ref("");
const errorMessage = ref("");

const pasteFromClipboard = async () => {
  errorMessage.value = "";

  if (!navigator.clipboard || !navigator.clipboard.readText) {
    errorMessage.value = "Browser tidak mendukung fitur baca clipboard.";
    return;
  }

  try {
    const text = await navigator.clipboard.readText();
    pastedText.value = text;
  } catch (err) {
    errorMessage.value =
      "Gagal menempel teks. Pastikan izin clipboard diberikan.";
    console.error("Clipboard error:", err);
  }
};
</script>

<template>
  <section
    class="w-full px-2 flex flex-col justify-center items-center lg:w-1/2 lg:m-auto"
  >
    <h3
      class="neubrutalism-container py-1 px-2 bg-primary font-primary text-xl max-w-max -rotate-6"
    >
      POW! NO WATERMARK!
    </h3>
    <h1
      class="flex flex-col mt-10 justify-center items-center font-primary text-4xl"
    >
      <span>DOWNLOAD TIKTOK</span>
      <span>VIDEOS IN FLASH!</span>
    </h1>
    <strong class="text-balance text-center text-sm opacity-55">
      Save any TikTok clip in crisp 1080p HD or extract pure MP3 audio in
      seconds 100% free, unlimited, and zero watermarks
    </strong>

    <!-- container inputan link -->
    <section
      class="w-full bg-white neubrutalism-container rounded-md mt-10 flex flex-col px-3 py-3 lg:flex-row gap-4 lg:items-center"
    >
      <!-- container form -->
      <div
        class="relative h-16 border-black border-2 rounded-md w-full neubrutalism-container flex items-center lg:w-[70%]"
      >
        <!-- 2. Tambahkan v-model & padding kanan (pr-16) -->
        <input
          v-model="pastedText"
          type="text"
          placeholder="Paste TikTok link here..."
          class="w-full h-full pl-3 pr-16 active:border-none focus:border-none focus:outline-none"
        />
        <button
          type="button"
          @click="pasteFromClipboard"
          class="absolute h-[70%] aspect-square bg-amber-400 right-0 mr-3 rounded-md btn-brutal flex justify-center items-center"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="18"
            height="18"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2.5"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <rect width="8" height="4" x="8" y="2" rx="1" ry="1" />
            <path
              d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"
            />
          </svg>
        </button>
      </div>
      <!-- button -->
      <button
        class="btn-brutal h-16 rounded-md py-4 px-1 bg-secondary lg:w-[30%]"
      >
        DOWNLOAD NOW!
      </button>
    </section>

    <!-- <p v-if="errorMessage" class="text-red-500 text-sm mt-2 font-medium">
      {{ errorMessage }}
    </p> -->

    <PreviewVedeo />
  </section>
</template>
