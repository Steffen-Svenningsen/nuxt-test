<template>
  <header class="w-full flex justify-between p-2">
    <NuxtLink class="z-10 relative" to="/">Logo</NuxtLink>
    <button @click="handleShowMenu" class="z-10 relative overflow-hidden group transition duration-150 text-xs">
      <div 
        class="flex flex-col group-hover:translate-y-[-100%] transition duration-150" 
        v-if="showMenu">
        <p>Close</p>
        <span class="absolute left-0 top-[100%]">Close</span>
      </div>
      <div
        class="flex flex-col group-hover:translate-y-[-100%] transition duration-150" 
        v-else>
        <p>Menu</p>
        <span class="absolute left-0 top-[100%]">Menu</span>
      </div>
    </button>
    <nav class="h-screen absolute top-0 left-0 w-full flex justify-center items-center bg-gray-200" v-if="showMenu">
      <ul 
        v-motion-slide-visible-bottom
        class="w-fit text-center flex flex-col gap-1">
        <li 
          v-for="route in routes"
          :key="route.name"
          >
          <NuxtLink @click="handleShowMenu" class="inline-block hover:-skew-x-6" to="/">{{ route.name }}</NuxtLink>
        </li>
      </ul>
    </nav>
  </header>
</template>

<script lang="ts" setup>
const showMenu = ref(false)

const handleShowMenu = () => {
  showMenu.value = !showMenu.value
}

const routes = [
  { name: 'Home', path: '/' },
  { name: 'Agency', path: '/agency' },
  { name: 'Community', path: '/community' },
  { name: 'About', path: '/about' },
  { name: 'Contact', path: '/contact' },
]
</script>