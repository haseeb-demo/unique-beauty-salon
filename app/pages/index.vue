<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '') || ''
const safeArray = (val: unknown) => Array.isArray(val) ? val : []

const bName = computed(() => clean(b.value?.title) || 'Unique Beauty Salon')
const bAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return clean(b.value?.address)
  return [addr.street, addr.borough, addr.city].filter(Boolean).join(', ')
})

// Brand Styling
const brandColors = {
  brand: '#b45309', // Amber-700
  brandDark: '#92400e', // Amber-800
  brandSoft: '#fef3c7', // Amber-100
  brandInk: '#78350f' // Amber-900
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  style: [
    {
      children: `:root {
        --brand: ${brandColors.brand};
        --brand-dark: ${brandColors.brandDark};
        --brand-soft: ${brandColors.brandSoft};
        --brand-ink: ${brandColors.brandInk};
      }`
    }
  ]
})

useSeoMeta({
  title: `${bName.value} | Beauty Salon in Islamabad`,
  description: `Experience professional beauty services at ${bName.value} in Islamabad. Rated 4.6 stars. Book your appointment for haircuts, facials, and eyebrow shaping today.`,
  ogTitle: `${bName.value} | Beauty Salon in Islamabad`,
  ogDescription: `Visit ${bName.value} for premium beauty treatments in G-9 Markaz, Islamabad.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const today = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #b45309; --brand-dark: #92400e; --brand-soft: #fef3c7; --brand-ink: #78350f;">
    <a href="#main" class="sr-only">Skip to content</a>
    
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <span class="text-xl font-bold text-(--brand-ink)">{{ bName }}</span>
        
        <div class="hidden md:flex gap-6 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>

        <UButton :to="`tel:${b.value?.phone}`" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 py-16 sm:py-24 text-center">
        <h1 class="text-4xl sm:text-6xl font-extrabold text-gray-900 mb-6 text-balance">{{ bName }}</h1>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Professional beauty and salon services in the heart of Islamabad. Experience premium care in a relaxing environment.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="lg" class="bg-(--brand)">Book Appointment</UButton>
          <UButton href="#contact" size="lg" variant="outline" color="gray">Get Directions</UButton>
        </div>
      </section>

      <section id="reviews" class="bg-(--brand-soft) py-16">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-center mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="review in safeArray(b.value?.user_reviews).slice(0, 3)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-semibold text-sm">{{ review.Name }}</p>
                  <p class="text-xs text-gray-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-sm text-gray-600 line-clamp-4">{{ review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-5xl mx-auto px-4 py-16 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
          <div class="space-y-4">
            <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ bAddress }}</p>
            <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b.value?.phone }}</p>
          </div>
        </div>
        
        <form class="bg-gray-50 p-6 rounded-2xl space-y-4" @submit.prevent>
          <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
          <div class="grid grid-cols-1 gap-4">
            <label class="block text-sm font-medium">Name <input class="w-full mt-1 p-2 border rounded" required /></label>
            <label class="block text-sm font-medium">Email <input type="email" class="w-full mt-1 p-2 border rounded" required /></label>
            <label class="block text-sm font-medium">Message <textarea class="w-full mt-1 p-2 border rounded h-32" required></textarea></label>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" class="w-full bg-(--brand)">Send Message</UButton>
          </div>
        </form>
      </section>
    </main>

    <footer class="border-t py-8 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ bName }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b.value?.phone}`" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton href="#contact" class="flex-1" variant="outline">Directions</UButton>
    </div>
  </div>
</template>
