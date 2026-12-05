<script setup></script>
<template>
  <section
    class="w-full flex py-4 flex-col mt-5 neubrutalism-container rounded-md justify-center items-center"
  >
    <!-- container vedeo -->
    <div
      class="relative w-[40%] md:w-[30%] neubrutalism-container rounded-md aspect-9/16 bg-red-400"
    >
      <!-- resolusi -->
      <span
        class="inline-flex text-[10px] m-1 w-max font-bold absolute py-0.5 px-1 neubrutalism-container rounded-sm"
        >HD
        <p>1080</p>
        p</span
      >
      <!-- duration -->
      <span
        class="inline-flex absolute bottom-0 right-0 m-2 font-bold text-[10px] neubrutalism-container py-0.5 px-1 rounded-sm"
      >
        02:00
      </span>
    </div>

    <!-- container button -->
    <div class="w-full flex mt-10 flex-col gap-4 px-3">
      <button
        class="w-full btn-brutal py-0.5 px-1 rounded-lg justify-start gap-1.5 font-primary"
      >
        <span class="h-12 p-3 aspect-square inline-flex text-black">
          <svg
            class="stroke-current"
            xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 24 24"
            fill="none"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
            <polyline points="7 10 12 15 17 10"></polyline>
            <line x1="12" y1="15" x2="12" y2="3"></line>
          </svg>
        </span>
        <p class="text-sm">Download MP4 (No watermark)</p>
      </button>
      <button
        type="button"
        class="w-full btn-brutal py-0.5 px-1 rounded-lg justify-start gap-1.5 font-primary"
      >
        <span
          class="h-12 p-3 aspect-square inline-flex items-center justify-center text-black"
        >
          <svg
            class="w-full h-full stroke-current"
            xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 24 24"
            fill="none"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M9 18V5l12-2v13"></path>
            <circle cx="6" cy="18" r="3"></circle>
            <circle cx="18" cy="16" r="3"></circle>
          </svg>
        </span>
        <p class="text-sm">Download Music (MP3)</p>
      </button>
    </div>
  </section>
</template>
