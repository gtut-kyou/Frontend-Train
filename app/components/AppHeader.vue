<template>
  <header class="fixed top-0 inset-x-0 z-50 py-3 px-4 border-b-2 border-gray-200/50 bg-neutral-50">
    <div class="flex justify-between max-w-7xl mx-auto">
      <div>
        <NuxtLink to="/">Logo</NuxtLink>
      </div>
      <div>
        <ul class="flex gap-4">
          <li>
            <NuxtLink to="/about">About</NuxtLink>
          </li>
          <li>
            <NuxtLink to="/news">News</NuxtLink>
          </li>
          <li>
            <NuxtLink to="/service">Service</NuxtLink>
          </li>
        </ul>
      </div>
    </div>
  </header>
</template>