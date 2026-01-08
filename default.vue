<template>
  <div class="min-h-screen flex flex-col">
    <!-- Header -->
    <header class="bg-white shadow-sm border-b border-gray-200 fixed top-0 left-0 right-0 z-50">
      <div class="px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <!-- Logo and App Name -->
          <div class="flex items-center space-x-4">
            <button 
              @click="toggleSidebar" 
              class="lg:hidden p-2 rounded-md text-gray-600 hover:bg-gray-100"
            >
              <MenuIcon class="h-6 w-6" />
            </button>
            <div class="flex items-center space-x-3">
              <div class="w-8 h-8 bg-gradient-to-br from-blue-500 to-blue-600 rounded-lg flex items-center justify-center">
                <span class="text-white font-bold text-sm">W</span>
              </div>
              <h1 class="text-xl font-bold text-gray-900">وب اپلیکیشن</h1>
            </div>
          </div>

          <!-- Page Title -->
          <div class="flex-1 text-center">
            <h2 class="text-lg font-semibold text-gray-800">{{ pageTitle }}</h2>
          </div>

          <!-- Back Button -->
          <button 
            v-if="showBackButton"
            @click="$router.back()"
            class="p-2 rounded-md text-gray-600 hover:bg-gray-100"
          >
            <ArrowLeftIcon class="h-6 w-6" />
          </button>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <div class="flex flex-1 pt-16">
      <!-- Sidebar -->
      <aside 
        :class="[
          'fixed lg:sticky top-16 left-0 h-[calc(100vh-4rem)] w-64 bg-white border-r border-gray-200 transform transition-transform duration-300 ease-in-out z-40',
          sidebarOpen ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'
        ]"
      >
        <div class="flex flex-col h-full">
          <!-- Sidebar Header -->
          <div class="flex items-center justify-between p-4 border-b border-gray-200">
            <h3 class="text-sm font-medium text-gray-700">منو</h3>
            <button 
              @click="toggleSidebar"
              class="lg:hidden p-1 rounded-md text-gray-500 hover:bg-gray-100"
            >
              <XMarkIcon class="h-5 w-5" />
            </button>
          </div>

          <!-- Navigation -->
          <nav class="flex-1 p-4 space-y-2">
            <NuxtLink
              v-for="item in navigationItems"
              :key="item.to"
              :to="item.to"
              class="flex items-center space-x-3 px-3 py-2 rounded-lg text-sm font-medium transition-colors duration-200"
              :class="[
                $route.path === item.to
                  ? 'bg-blue-50 text-blue-700'
                  : 'text-gray-600 hover:bg-gray-50 hover:text-gray-900'
              ]"
            >
              <component :is="item.icon" class="h-5 w-5" />
              <span>{{ t(`navigation.${item.label}`) }}</span>
            </NuxtLink>
          </nav>
        </div>
      </aside>

      <!-- Overlay for mobile sidebar -->
      <div 
        v-if="sidebarOpen"
        @click="sidebarOpen = false"
        class="fixed inset-0 bg-black bg-opacity-50 z-30 lg:hidden"
      />

      <!-- Content Area -->
      <main class="flex-1 lg:ml-64 p-4 lg:p-8">
        <div class="max-w-7xl mx-auto">
          <slot />
        </div>
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'
import {
  MenuIcon,
  XMarkIcon,
  ArrowLeftIcon,
  HomeIcon,
  DocumentTextIcon,
  PlusCircleIcon,
  ChartBarIcon
} from '@heroicons/vue/24/outline'

const { t, locale } = useI18n()
const sidebarOpen = ref(false)

const route = useRoute()
const router = useRouter()

const toggleSidebar = () => {
  sidebarOpen.value = !sidebarOpen.value
}

const showBackButton = computed(() => {
  return route.path !== '/'
})

const pageTitle = computed(() => {
  const path = route.path
  if (path === '/') return t('navigation.home')
  if (path === '/posts') return t('navigation.posts')
  if (path === '/new-post') return t('navigation.newPost')
  if (path === '/stats') return t('navigation.stats')
  return ''
})

const navigationItems = [
  {
    to: '/',
    label: 'home',
    icon: HomeIcon
  },
  {
    to: '/posts',
    label: 'posts',
    icon: DocumentTextIcon
  },
  {
    to: '/new-post',
    label: 'newPost',
    icon: PlusCircleIcon
  },
  {
    to: '/stats',
    label: 'stats',
    icon: ChartBarIcon
  }
]

// Close sidebar on mobile when route changes
watch(() => route.path, () => {
  sidebarOpen.value = false
})
</script>