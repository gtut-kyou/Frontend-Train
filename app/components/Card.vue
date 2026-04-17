<script setup lang="ts">
  defineProps({
    title: String,
    content: String
  })
</script>
<template>
  <div class="group p-3 rounded-md border border-gray-200 flex flex-col gap-4 cursor-pointer">
    <h3 class="text-xl text-primary duration-300 group-hover:text-secondary">{{ title }}</h3>
    <p class="text-md">{{ content }}</p>
  </div>
</template>