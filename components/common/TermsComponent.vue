<script lang="ts" setup>
const emit = defineEmits<{ accept: [] }>();

const repository = "https://github.com/alecscodes/atc/blob/main";
</script>

<template>
  <main class="flex min-h-screen items-center justify-center bg-gray-100 p-5">
    <form
      class="max-w-lg space-y-4 rounded-lg bg-white p-5 shadow"
      @submit.prevent="emit('accept')"
    >
      <h1 class="text-2xl font-bold">Before you start</h1>
      <p>
        AI ATC Dashboard is a demonstration, provided "as is" and without any
        warranty. You use it at your own risk.
        <strong>Never use it for real aviation.</strong> It is free for
        everyone, and nobody may sell it.
      </p>
      <label class="flex items-start gap-3">
        <input class="mt-1 h-4 w-4 shrink-0" required type="checkbox" />
        <span>
          I have read the
          <a
            :href="`${repository}/LICENSE`"
            class="text-blue-700 underline"
            rel="noopener noreferrer"
            target="_blank"
            >license</a
          >
          and the
          <a
            :href="`${repository}/DISCLAIMER.md`"
            class="text-blue-700 underline"
            rel="noopener noreferrer"
            target="_blank"
            >disclaimer</a
          >, I have checked the code, and I accept them
        </span>
      </label>
      <button
        class="rounded-md bg-blue-700 px-4 py-2 font-semibold text-white shadow-md hover:bg-blue-800 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
        type="submit"
      >
        Continue
      </button>
    </form>
  </main>
</template>
