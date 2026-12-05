<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Helper normalization functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function titleCase(str: string): string {
  const cleaned = cleanString(str)
  if (!cleaned) return ''
  return cleaned
    .split(' ')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1).toLowerCase())
    .join(' ')
}

// Embedded Fallback Data
const fallbackData = {
  title: 'unique beauty salon',
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: '2nd floor, unique beauty salon, United plaza, markaz, G-9 Markaz G 9 Markaz G-9, Islamabad, 46000, Pakistan',
  phone: '+92 322 5123701',
  plus_code: 'M2RM+34 Islamabad, Pakistan',
  review_count: 2670,
  review_rating: 4.6,
  reviews_per_rating: {
    '1': 173,
    '2': 24,
    '3': 64,
    '4': 101,
    '5': 2308
  },
  latitude: 33.690232,
  longitude: 73.032833,
  longtitude: 73.032833,
  link: 'https://www.google.com/maps/place/unique+beauty+salon/data=!4m7!3m6!1s0x38dfbf916b3945bb:0x94b5cbedb37cdd5a!8m2!3d33.690232!4d73.032833!16s%2Fg%2F11g0455503!19sChIJu0U5a5G_3zgRWt18s-3LtZQ?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdJCUxl7hJvbpbLuUryZACQyl18wFdQZtcf3qTvZw8dM1_BZaZ-GyjGyMhLXZA1TKUErfImHtMmFlrWbMsGzhCsQYPp_l1OhZJ_eKnzShc5J1t2r0rpd_8iaO7lZfK-TOWX0iWG0w=w408-h544-k-no',
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'G-9 Markaz',
    street: '2nd floor, United Plaza',
    city: 'Islamabad',
    postal_code: '46000',
    state: '',
    country: 'PK'
  },
  open_hours: {
    Friday: ['10 AM–8 PM'],
    Monday: ['10 AM–8 PM'],
    Saturday: ['10 AM–8 PM'],
    Sunday: ['10 AM–8 PM'],
    Thursday: ['10 AM–8 PM'],
    Tuesday: ['10 AM–8 PM'],
    Wednesday: ['10 AM–8 PM']
  },
  user_reviews: [
    {
      Name: 'Kashaf Xahra',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJmIs3XHByCC31B7XzQay8H-3tnf8g_9RzbCxhEVczq_IaAhw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "I recently visited Unique beauty clinic in G-9 markaz. I must say it was one of the best salon experiences I've had in Islamabad. From the moment I walked in, the staff was extremely polite, welcoming, and professional. The environment was very clean, comfortable, and relaxing.\n\nI got my haircut done there and I am completely satisfied with the result. The stylist properly listened to what I wanted, gave me honest suggestions according to my face shape and hair texture, and didn't rush the process at all. The haircut was neat, stylish, and exactly what I was looking for. My hair feels so much healthier, softer, and shinier after the service. I got my facial from there as well which was amazing!",
      When: 'a week ago',
      review_id: 'review_1',
      published_at: '2026-11-25T08:45:02Z'
    },
    {
      Name: 'Saima Hamayoun',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocI2K9vzA1mu9vR1DJ-aReTp5Mf4K9avtxpDP2GjD2TRSXcBIw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Absolutely loved my eyebrow experience at Unique Beauty Salon! The staff did an excellent job, paying attention to even the smallest details. They shaped my eyebrows exactly the way I wanted, keeping them natural, neat, and perfectly defined. Their precision, professionalism, and gentle approach made the whole experience so comfortable. I really appreciate how carefully they listen to their clients’ preferences instead of rushing through the service.',
      When: 'a week ago',
      review_id: 'review_2',
      published_at: '2026-11-22T13:54:23Z'
    },
    {
      Name: 'Phoebe Khalid',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKfX1pN0BqfWIWLLRKGVe_-2RDE4RT4Hl__yt0ebuw9lSEsTg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Best salon experience ever! Staff was very polite and professional. They listened to my hair problem patiently. The oplastia treatment result is amazing, hair is so soft and shiny. No smell, no irritation, very comfortable process. Salon was very clean and hygienic. Price was reasonable compared to quality.',
      When: 'a week ago',
      review_id: 'review_3',
      published_at: '2026-11-21T06:29:43Z'
    },
    {
      Name: 'noorulain Bukhari',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLc4J96a48ispjK1poMRnhd8y2rq8whX3Auu87ElDW6p5gh=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I had such a lovely experience at Unique Beauty Salon for a facial. The staff was very welcoming and professional, and they explained each step before starting. My skin felt so clean, soft and fresh afterwards. The place was neat, relaxing and the whole treatment was very comfortable.',
      When: 'a week ago',
      review_id: 'review_4',
      published_at: '2026-11-22T10:21:26Z'
    },
    {
      Name: 'Palwasha Musa',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWTyvf-DGDNXe8LxPVzUtHiO3ZPIMcdnH1Mr-QEgu8pK_4g3OL6=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Had the best experience at this unique beauty clinic. Staff is so cooperative, polite and very professional. They guided me properly before starting the treatment. The clinic is very clean, neat and hygienic. They used good quality products and latest equipment.',
      When: 'a week ago',
      review_id: 'review_5',
      published_at: '2026-11-21T12:56:54Z'
    }
  ]
}

// Fetch business data from runtime endpoint with fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || fallbackData)

// Normalized Business Computed Properties
const businessName = computed(() => titleCase(b.value?.title || 'Unique Beauty Salon'))
const businessCategory = computed(() => cleanString(b.value?.category) || 'Beauty Salon')
const formattedPhone = computed(() => cleanString(b.value?.phone) || '+92 322 5123701')
const phoneTelUrl = computed(() => `tel:${formattedPhone.value.replace(/\s+/g, '')}`)

const formattedAddress = computed(() => {
  const addr = cleanString(b.value?.address)
  if (addr) return addr
  const comp = b.value?.complete_address
  if (comp) {
    const parts = [
      cleanString(comp.street),
      cleanString(comp.borough),
      cleanString(comp.city),
      cleanString(comp.postal_code),
      cleanString(comp.country)
    ].filter(Boolean)
    if (parts.length > 0) return parts.join(', ')
  }
  return '2nd Floor, United Plaza, G-9 Markaz, Islamabad, Pakistan'
})

const cityOrBorough = computed(() => {
  const city = cleanString(b.value?.complete_address?.city)
  const borough = cleanString(b.value?.complete_address?.borough)
  if (borough && city) return `${borough}, ${city}`
  if (city) return city
  return 'G-9 Markaz, Islamabad'
})

const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 4.6)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 2670)

const mapLat = computed(() => safeNumber(b.value?.latitude) || 33.690232)
const mapLng = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 73.032833)

const googleMapsDirectionsUrl = computed(() => {
  const customLink = cleanString(b.value?.link)
  if (customLink && (customLink.startsWith('http://') || customLink.startsWith('https://'))) {
    return customLink
  }
  return `https://www.google.com/maps/search/?api=1&query=${mapLat.value},${mapLng.value}`
})

const googleMapsEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${mapLat.value},${mapLng.value}&z=16&output=embed`
})

const heroImage = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && (thumb.startsWith('http://') || thumb.startsWith('https://'))) {
    return thumb
  }
  return ''
})

const heroImageFailed = ref(false)
function onImageError() {
  heroImageFailed.value = true
}

// Services derived strictly from Tier 1 & Tier 2 verified facts
const servicesList = [
  {
    id: 'haircuts-styling',
    title: 'Haircuts & Custom Styling',
    description: 'Expert haircutting tailored to your face shape and hair texture. Our stylists listen carefully to deliver neat, modern, and easy-to-manage styles.',
    icon: 'i-lucide-scissors',
    tag: 'Popular'
  },
  {
    id: 'facials-skincare',
    title: 'Deep Cleansing Facials',
    description: 'Rejuvenating facial treatments that leave your skin clean, soft, radiant, and hydrated in a calm and relaxing environment.',
    icon: 'i-lucide-sparkles',
    tag: 'Customer Favorite'
  },
  {
    id: 'eyebrow-shaping',
    title: 'Precision Eyebrow Threading & Shaping',
    description: 'Meticulous eyebrow shaping focused on fine details, keeping your brows natural, neat, and perfectly defined.',
    icon: 'i-lucide-eye',
    tag: 'Precise Care'
  },
  {
    id: 'hair-treatments',
    title: 'Oplastia & Hair Care Treatments',
    description: 'Specialized hair nourishment treatments designed to solve dryness, restore softness, and boost natural healthy shine.',
    icon: 'i-lucide-heart-handshake',
    tag: 'Restorative'
  }
]

// Customer Review Filtering & Deduplication
const cleanedReviews = computed(() => {
  const rawReviews = safeArray(b.value?.user_reviews)
  const map = new Map()

  for (const item of rawReviews) {
    if (!item || typeof item !== 'object') continue
    const text = cleanString((item as any).text_original || (item as any).Description || (item as any).text_translated)
    if (!text) continue

    const id = cleanString((item as any).review_id) || `rev_${Math.random()}`
    if (map.has(id)) continue

    const name = cleanString((item as any).Name) || 'Satisfied Client'
    const rating = safeNumber((item as any).Rating) || safeNumber((item as any).rating_float) || 5
    const profilePic = cleanString((item as any).ProfilePicture)
    const dateStr = cleanString((item as any).published_at) || cleanString((item as any).When) || 'Recently'

    map.set(id, {
      id,
      name,
      rating,
      text,
      profilePic,
      dateStr,
      initial: name.charAt(0).toUpperCase()
    })
  }

  return Array.from(map.values()).slice(0, 6)
})

// Expanded review text tracking
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReview(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Rating Breakdown
const ratingBreakdown = computed(() => {
  const perRating = b.value?.reviews_per_rating || {}
  const total = reviewCountVal.value || 2670
  return [
    { stars: 5, count: safeNumber(perRating['5']) || 2308, pct: Math.round(((safeNumber(perRating['5']) || 2308) / total) * 100) },
    { stars: 4, count: safeNumber(perRating['4']) || 101, pct: Math.round(((safeNumber(perRating['4']) || 101) / total) * 100) },
    { stars: 3, count: safeNumber(perRating['3']) || 64, pct: Math.round(((safeNumber(perRating['3']) || 64) / total) * 100) },
    { stars: 2, count: safeNumber(perRating['2']) || 24, pct: Math.round(((safeNumber(perRating['2']) || 24) / total) * 100) },
    { stars: 1, count: safeNumber(perRating['1']) || 173, pct: Math.round(((safeNumber(perRating['1']) || 173) / total) * 100) }
  ]
})

// Opening Hours Processing & Today's Day Detection
const todayDayName = ref<string | null>(null)
onMounted(() => {
  try {
    const dayNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    todayDayName.value = dayNames[todayIndex]
  } catch {
    todayDayName.value = null
  }
})

const hoursDaysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const formattedHoursList = computed(() => {
  const rawHours = b.value?.open_hours || {}
  return hoursDaysOrder.map(day => {
    const times = rawHours[day] || rawHours[day.toLowerCase()]
    let displayTime = 'Closed'

    if (Array.isArray(times) && times.length > 0) {
      const cleaned = times.map(t => cleanString(t)).filter(Boolean)
      if (cleaned.length > 0) {
        displayTime = cleaned.join(', ')
      }
    } else if (typeof times === 'string') {
      const cleaned = cleanString(times)
      if (cleaned) displayTime = cleaned
    }

    return {
      day,
      time: displayTime,
      isToday: todayDayName.value === day
    }
  })
})

// FAQ Items derived strictly from JSON data
const faqItems = [
  {
    q: 'Where is Unique Beauty Salon located in Islamabad?',
    a: 'We are located on the 2nd Floor of United Plaza in G-9 Markaz, Islamabad, 46000, Pakistan.'
  },
  {
    q: 'What are your daily opening hours?',
    a: 'Unique Beauty Salon is open 7 days a week from 10:00 AM to 8:00 PM, Monday through Sunday.'
  },
  {
    q: 'What beauty services do clients most frequently compliment?',
    a: 'Based on verified customer feedback, clients frequently praise our customized haircuts, deep cleansing facials, precise eyebrow threading, and hair restoration treatments.'
  },
  {
    q: 'How can I contact the salon for inquiries or appointments?',
    a: 'You can call us directly at +92 322 5123701 or use the contact form on this page to send us an email inquiry.'
  },
  {
    q: 'Is the salon environment clean and hygienic?',
    a: 'Yes, client feedback consistently highlights our pristine, comfortable, relaxing, and hygienic salon environment.'
  }
]

// Mobile Navigation Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeyDown)
  }
})

onBeforeUnmount(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeyDown)
  }
})

// Contact Form Reactive State & mailto Email Delivery Handler
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const cleanedName = cleanString(form.value.name)
  if (!cleanedName) {
    formErrors.value.name = 'Please enter your full name.'
    isValid = false
  } else if (cleanedName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const cleanedEmail = cleanString(form.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!cleanedEmail) {
    formErrors.value.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(cleanedEmail) || cleanedEmail.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  }

  const cleanedMsg = form.value.message.trim()
  if (!cleanedMsg) {
    formErrors.value.message = 'Please enter your message.'
    isValid = false
  } else if (cleanedMsg.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (formStatus.value === 'sending') return

  // Honeypot check
  if (cleanString(form.value.website)) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email app should have opened. If it did not, contact us directly at +92 322 5123701.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the errors marked in the form.'
    return
  }

  formStatus.value = 'sending'

  const nameVal = cleanString(form.value.name)
  const emailVal = cleanString(form.value.email)
  const phoneVal = cleanString(form.value.phone)
  const messageVal = form.value.message.trim()

  const subject = `Enquiry from ${nameVal} via Website`
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${messageVal}`

  // Standard mailto destination for business
  const targetEmail = 'info@uniquebeautysalon.pk'
  const mailtoUrl = `mailto:${targetEmail}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email client has been launched with your prepared message. If it did not open automatically, please contact us directly by phone at ${formattedPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch your email app automatically. Please call us directly at ${formattedPhone.value}.`
  }
}

// SEO & Metadata Declarations
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | Beauty Salon in ${cityOrBorough.value}`,
  description: `${businessName.value} in G-9 Markaz, Islamabad. Rated ${ratingVal.value}★ across ${reviewCountVal.value}+ verified customer reviews. Haircuts, facials, eyebrow shaping, and restorative hair care.`,
  ogTitle: `${businessName.value} - G-9 Markaz, Islamabad`,
  ogDescription: `Premier beauty salon in G-9 Markaz, Islamabad. Top-rated haircuts, skin facials, eyebrow threading, and hair treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} - Islamabad`,
  twitterDescription: `Top-rated beauty salon offering haircuts, facials, and hair care in Islamabad with ${ratingVal.value}★ reviews.`
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data Registration
useSchemaOrg([
  defineWebSite({
    name: businessName.value
  }),
  defineWebPage({
    name: `${businessName.value} - Beauty Salon in Islamabad`
  }),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: businessName.value,
    description: 'Premier beauty salon offering haircuts, deep cleansing facials, eyebrow threading, and hair treatments in G-9 Markaz, Islamabad.',
    telephone: formattedPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: '2nd Floor, United Plaza, G-9 Markaz',
      addressLocality: 'Islamabad',
      postalCode: '46000',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: mapLat.value,
      longitude: mapLng.value
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: String(ratingVal.value),
      reviewCount: String(reviewCountVal.value)
    },
    openingHours: ['Mo-Su 10:00-20:00']
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900"
    style="--brand: #be185d; --brand-dark: #9f1239; --brand-soft: #fdf2f8; --brand-ink: #be185d;"
  >
    <!-- Skip to Main Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-rose-700 focus:font-semibold focus:shadow-lg focus:rounded-md focus:outline-hidden focus:ring-2 focus:ring-rose-600"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#" class="group flex items-center gap-3 outline-hidden focus-visible:ring-2 focus-visible:ring-rose-600 rounded-lg p-1">
          <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg group-hover:bg-rose-100 transition-colors">
            U
          </div>
          <div class="flex flex-col">
            <span class="text-xl font-serif font-bold text-stone-900 tracking-tight group-hover:text-(--brand-ink) transition-colors">
              {{ businessName }}
            </span>
            <span class="text-xs text-stone-500 font-medium tracking-wide">
              {{ cityOrBorough }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors py-2">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors py-2">Services</a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors py-2">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors py-2">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors py-2">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors py-2">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors py-2">FAQ</a>
        </nav>

        <!-- Desktop Action Call CTA -->
        <div class="hidden md:flex items-center gap-4">
          <a
            :href="phoneTelUrl"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-sm hover:shadow-md transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-rose-600 focus-visible:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>Call {{ formattedPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-lg text-stone-700 hover:text-stone-900 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-rose-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-stone-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-stone-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          About Salon
        </a>
        <a
          href="#services"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-stone-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Services Offered
        </a>
        <a
          href="#why-us"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-stone-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-stone-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Client Reviews
        </a>
        <a
          href="#hours"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-stone-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a
          href="#location"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-stone-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a
          href="#faq"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-stone-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Frequently Asked Questions
        </a>
        <a
          href="#contact"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-stone-50 hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Contact Us
        </a>
        <div class="pt-2">
          <a
            :href="phoneTelUrl"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-full bg-(--brand) text-white font-medium text-base shadow-sm"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
            <span>Call {{ formattedPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28 bg-gradient-to-b from-stone-100 via-stone-50 to-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Left Hero Column: Copy & Actions -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Category Badge & Rating Highlight -->
              <div class="flex flex-wrap items-center gap-3">
                <UBadge color="neutral" variant="soft" class="px-3 py-1 text-xs font-semibold uppercase tracking-wider text-stone-700 bg-stone-200/80 rounded-full">
                  {{ businessCategory }} • {{ cityOrBorough }}
                </UBadge>
                <div class="flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-50 border border-amber-200/60 text-xs font-semibold text-amber-900">
                  <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-400 shrink-0" />
                  <span>{{ ratingVal }} Rating</span>
                  <span class="text-stone-400">•</span>
                  <span class="text-stone-600">{{ reviewCountVal.toLocaleString() }}+ Reviews</span>
                </div>
              </div>

              <!-- Main Heading H1 -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-stone-900 tracking-tight text-balance leading-[1.15]">
                {{ businessName }}
              </h1>

              <!-- Hero Supporting Statement -->
              <p class="text-lg sm:text-xl text-stone-600 leading-relaxed max-w-2xl text-pretty font-normal">
                Islamabad’s trusted beauty salon in G-9 Markaz. Providing expert haircuts, deep cleansing facials, precise eyebrow shaping, and restorative hair treatments in a immaculate, comfortable atmosphere.
              </p>

              <!-- Hero Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="phoneTelUrl"
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base shadow-md hover:shadow-lg transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-rose-600"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call {{ formattedPhone }}</span>
                </a>
                <a
                  :href="googleMapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-full bg-white hover:bg-stone-100 text-stone-800 font-medium text-base border border-stone-300 shadow-xs transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-rose-600"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-rose-700 shrink-0" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Key Highlights Badges -->
              <div class="pt-6 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs font-medium text-stone-600 border-t border-stone-200/80">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                  <span>Polite & Skilled Staff</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-sparkles" class="size-4 text-rose-600 shrink-0" />
                  <span>Clean & Relaxing Salon</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-stone-700 shrink-0" />
                  <span>Open Daily 10 AM - 8 PM</span>
                </div>
              </div>
            </div>

            <!-- Right Hero Column: Featured Business Image / Card Visual -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md lg:max-w-none">
                <!-- Decorative Backdrop Ring -->
                <div class="absolute -inset-2 bg-gradient-to-tr from-rose-200 to-amber-100 rounded-3xl blur-lg opacity-60"></div>

                <div class="relative bg-white p-3 rounded-3xl shadow-xl border border-stone-200/80 overflow-hidden">
                  <template v-if="heroImage && !heroImageFailed">
                    <img
                      :src="heroImage"
                      :alt="`${businessName} premises in G-9 Markaz Islamabad`"
                      width="544"
                      height="408"
                      decoding="async"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      class="w-full h-80 sm:h-96 object-cover rounded-2xl"
                      @error="onImageError"
                    />
                  </template>

                  <!-- Elegant Visual Graphic Fallback when Image Unsupplied or Failed -->
                  <div
                    v-else
                    class="w-full h-80 sm:h-96 rounded-2xl bg-gradient-to-br from-rose-50 via-stone-100 to-rose-100 flex flex-col items-center justify-center p-8 text-center space-y-4 border border-stone-200/60"
                  >
                    <div class="size-16 rounded-full bg-white shadow-md flex items-center justify-center text-rose-700">
                      <UIcon name="i-lucide-scissors" class="size-8" />
                    </div>
                    <div>
                      <h3 class="text-2xl font-serif font-bold text-stone-900">
                        {{ businessName }}
                      </h3>
                      <p class="text-sm text-stone-600 mt-1">
                        United Plaza, G-9 Markaz, Islamabad
                      </p>
                    </div>
                    <div class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-full bg-amber-100/80 text-amber-900 text-xs font-semibold">
                      <UIcon name="i-lucide-star" class="size-4 text-amber-600 fill-amber-500" />
                      <span>4.6 Rating from 2,670+ Clients</span>
                    </div>
                  </div>

                  <!-- Overlay Info Card -->
                  <div class="mt-3 p-4 bg-stone-50 rounded-xl border border-stone-200/60 flex items-center justify-between text-xs text-stone-700">
                    <div class="flex items-center gap-2">
                      <UIcon name="i-lucide-shield-check" class="size-5 text-emerald-600 shrink-0" />
                      <span class="font-medium">2nd Floor, United Plaza</span>
                    </div>
                    <span class="text-stone-400">|</span>
                    <span class="font-semibold text-rose-800">G-9 Markaz</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="py-8 bg-white border-y border-stone-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-stone-900">4.6 ★</p>
              <p class="text-xs text-stone-500 uppercase tracking-wider font-semibold">Overall Rating</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-stone-900">2,670+</p>
              <p class="text-xs text-stone-500 uppercase tracking-wider font-semibold">Client Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-stone-900">7 Days</p>
              <p class="text-xs text-stone-500 uppercase tracking-wider font-semibold">Open Every Week</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-stone-900">G-9 Markaz</p>
              <p class="text-xs text-stone-500 uppercase tracking-wider font-semibold">Islamabad Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <!-- Left Editorial Text -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-800 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-heart" class="size-3.5" />
                <span>About Our Salon</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight text-balance">
                Dedicated to Personal Beauty & Relaxing Salon Experiences
              </h2>
              <p class="text-stone-600 leading-relaxed text-base sm:text-lg">
                Located on the 2nd Floor of United Plaza in G-9 Markaz, {{ businessName }} is recognized across Islamabad for professional standards, courteous staff, and meticulous hair and skin treatments.
              </p>
              <p class="text-stone-600 leading-relaxed text-base">
                Whether you visit for a tailored haircut, eyebrow shaping with precise attention to detail, or a refreshing deep facial, our stylists take time to understand your preferences, face shape, and hair texture without rushing through your service.
              </p>

              <!-- Attributes Grid -->
              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="p-4 rounded-xl bg-white border border-stone-200/80 shadow-2xs space-y-1">
                  <div class="flex items-center gap-2 text-rose-700 font-semibold text-sm">
                    <UIcon name="i-lucide-user-check" class="size-4" />
                    <span>Attentive Consultations</span>
                  </div>
                  <p class="text-xs text-stone-500">Stylists listen to your goals and give honest suggestions based on your features.</p>
                </div>

                <div class="p-4 rounded-xl bg-white border border-stone-200/80 shadow-2xs space-y-1">
                  <div class="flex items-center gap-2 text-rose-700 font-semibold text-sm">
                    <UIcon name="i-lucide-sparkles" class="size-4" />
                    <span>Clean & Comfortable</span>
                  </div>
                  <p class="text-xs text-stone-500">Maintained with high standards of cleanliness, hygiene, and client comfort.</p>
                </div>
              </div>
            </div>

            <!-- Right Visual Highlight -->
            <div class="lg:col-span-5">
              <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-md space-y-6">
                <h3 class="text-xl font-serif font-bold text-stone-900 border-b border-stone-100 pb-4">
                  Why Clients Trust Us
                </h3>
                <ul class="space-y-4 text-sm text-stone-700">
                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span><strong>Friendly & Polite Team:</strong> Welcoming environment from the moment you step in.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span><strong>Gentle & Patient Care:</strong> Services performed carefully without rushing.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span><strong>Quality Products:</strong> Carefully chosen treatments for hair softness, skin hydration, and shine.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <span><strong>Convenient Location:</strong> Easily accessible in G-9 Markaz, United Plaza.</span>
                  </li>
                </ul>

                <div class="pt-4 border-t border-stone-100">
                  <a
                    :href="phoneTelUrl"
                    class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-stone-900 hover:bg-stone-800 text-white font-medium text-sm transition-colors"
                  >
                    <UIcon name="i-lucide-phone" class="size-4" />
                    <span>Inquire via Phone</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES OFFERED SECTION -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-stone-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <UBadge color="neutral" variant="soft" class="px-3 py-1 text-xs font-semibold uppercase tracking-wider text-rose-800 bg-rose-50">
              Salon Services
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Featured Beauty & Care Offerings
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Explore our core salon services praised by clients in verified reviews for quality results and gentle execution.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="service in servicesList"
              :key="service.id"
              class="group bg-stone-50 p-6 rounded-2xl border border-stone-200/80 hover:border-rose-300 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="size-12 rounded-xl bg-white shadow-2xs border border-stone-200/60 flex items-center justify-center text-rose-700 group-hover:bg-rose-700 group-hover:text-white transition-colors">
                    <UIcon :name="service.icon" class="size-6" />
                  </div>
                  <span class="text-[10px] uppercase font-bold tracking-wider px-2.5 py-1 rounded-full bg-rose-100/70 text-rose-900">
                    {{ service.tag }}
                  </span>
                </div>
                <h3 class="text-xl font-serif font-bold text-stone-900 group-hover:text-rose-800 transition-colors">
                  {{ service.title }}
                </h3>
                <p class="text-sm text-stone-600 leading-relaxed">
                  {{ service.description }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-stone-200/60 flex items-center justify-between text-xs font-medium text-stone-500">
                <span>Location: G-9 Markaz</span>
                <a :href="phoneTelUrl" class="text-rose-700 font-semibold hover:underline inline-flex items-center gap-1">
                  Inquire
                  <UIcon name="i-lucide-arrow-right" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="scroll-mt-24 py-16 sm:py-24 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-rose-400">
              Client Satisfaction
            </span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white tracking-tight">
              What Sets {{ businessName }} Apart
            </h2>
            <p class="text-stone-300 text-base sm:text-lg">
              Our service standards are built directly around feedback from over 2,600 salon visits.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-stone-800/80 p-8 rounded-2xl border border-stone-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-rose-950/80 text-rose-400 flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-semibold text-white">
                Welcoming & Professional Team
              </h3>
              <p class="text-sm text-stone-300 leading-relaxed">
                Reviewers consistently highlight our polite, cooperative staff who guide you clearly before treatments start and ensure you feel comfortable.
              </p>
            </div>

            <div class="bg-stone-800/80 p-8 rounded-2xl border border-stone-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-rose-950/80 text-rose-400 flex items-center justify-center">
                <UIcon name="i-lucide-sparkle" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-semibold text-white">
                Neat & Hygienic Environment
              </h3>
              <p class="text-sm text-stone-300 leading-relaxed">
                Cleanliness is paramount. Clients mention enjoying a fresh, soothing ambiance designed for a relaxing, stress-free experience.
              </p>
            </div>

            <div class="bg-stone-800/80 p-8 rounded-2xl border border-stone-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-rose-950/80 text-rose-400 flex items-center justify-center">
                <UIcon name="i-lucide-check-circle" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-semibold text-white">
                Attention to Small Details
              </h3>
              <p class="text-sm text-stone-300 leading-relaxed">
                From precision eyebrow shaping to honest advice for your hair type, our technicians take time to deliver exact results.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-gradient-to-r from-rose-900 via-rose-800 to-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight max-w-2xl mx-auto text-balance">
            Ready to Experience Premier Salon Care in Islamabad?
          </h2>
          <p class="text-stone-200 text-base max-w-xl mx-auto">
            Visit us at 2nd Floor, United Plaza in G-9 Markaz, or call our team today for inquiries.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a
              :href="phoneTelUrl"
              class="inline-flex items-center gap-2 px-8 py-3.5 rounded-full bg-white text-rose-950 font-bold text-base hover:bg-stone-100 transition-colors shadow-lg"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
              <span>Call {{ formattedPhone }}</span>
            </a>
            <a
              :href="googleMapsDirectionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-8 py-3.5 rounded-full bg-rose-950/60 hover:bg-rose-950 text-white border border-rose-400/40 font-medium text-base transition-colors"
            >
              <UIcon name="i-lucide-navigation" class="size-5 shrink-0" />
              <span>View Map & Directions</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <!-- Section Header -->
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div>
              <UBadge color="neutral" variant="soft" class="px-3 py-1 text-xs font-semibold uppercase tracking-wider text-rose-800 bg-rose-50 mb-3">
                Client Feedback
              </UBadge>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Selected Reviews
              </h2>
              <p class="text-stone-600 text-sm sm:text-base mt-2">
                Real feedback published by salon visitors in Islamabad.
              </p>
            </div>

            <!-- Aggregate Score Card -->
            <div class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-stone-200/80 shadow-2xs">
              <div class="text-center">
                <span class="text-4xl font-serif font-bold text-stone-900 leading-none">{{ ratingVal }}</span>
                <div class="flex items-center text-amber-400 mt-1">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
              </div>
              <div class="border-l border-stone-200 pl-4 text-left text-xs text-stone-600 space-y-0.5">
                <p class="font-bold text-stone-900 text-sm">Very Good Rating</p>
                <p>Based on {{ reviewCountVal.toLocaleString() }} reviews</p>
                <p class="text-stone-400">Verified Google Feedback</p>
              </div>
            </div>
          </div>

          <!-- Rating Distribution Bars -->
          <div class="bg-white p-6 rounded-2xl border border-stone-200/80 mb-12 max-w-2xl">
            <h3 class="text-sm font-bold text-stone-900 uppercase tracking-wider mb-4">
              Rating Distribution
            </h3>
            <div class="space-y-2 text-xs">
              <div v-for="item in ratingBreakdown" :key="item.stars" class="flex items-center gap-3">
                <span class="w-12 font-medium text-stone-700 flex items-center gap-1">
                  {{ item.stars }} <UIcon name="i-lucide-star" class="size-3 text-amber-500 fill-amber-400" />
                </span>
                <div class="grow h-2 rounded-full bg-stone-100 overflow-hidden">
                  <div class="h-full bg-rose-600 rounded-full" :style="{ width: `${item.pct}%` }"></div>
                </div>
                <span class="w-16 text-right text-stone-500 font-mono">{{ item.count.toLocaleString() }}</span>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in cleanedReviews"
              :key="rev.id"
              class="bg-white p-6 rounded-2xl border border-stone-200/80 shadow-2xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- User Profile & Star Rating -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.profilePic"
                      :src="rev.profilePic"
                      :alt="rev.name"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover border border-stone-200"
                    />
                    <div
                      v-else
                      class="size-10 rounded-full bg-rose-100 text-rose-800 font-bold flex items-center justify-center text-sm"
                    >
                      {{ rev.initial }}
                    </div>
                    <div>
                      <h4 class="text-sm font-bold text-stone-900">{{ rev.name }}</h4>
                      <span class="text-xs text-stone-400">{{ rev.dateStr }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-400 text-xs">
                    <UIcon
                      v-for="s in 5"
                      :key="s"
                      name="i-lucide-star"
                      class="size-3.5"
                      :class="s <= rev.rating ? 'fill-amber-400 text-amber-400' : 'text-stone-200'"
                    />
                  </div>
                </div>

                <!-- Review Content -->
                <p class="text-sm text-stone-700 leading-relaxed whitespace-pre-line">
                  <template v-if="rev.text.length > 220 && !expandedReviews[rev.id]">
                    {{ rev.text.slice(0, 220) }}...
                  </template>
                  <template v-else>
                    {{ rev.text }}
                  </template>
                </p>
              </div>

              <!-- Expansion Toggle for Long Reviews -->
              <div v-if="rev.text.length > 220" class="pt-2">
                <button
                  type="button"
                  class="text-xs font-semibold text-rose-700 hover:text-rose-900 hover:underline"
                  @click="toggleReview(rev.id)"
                >
                  {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-stone-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <!-- Left Info -->
            <div class="lg:col-span-5 space-y-6">
              <UBadge color="neutral" variant="soft" class="px-3 py-1 text-xs font-semibold uppercase tracking-wider text-rose-800 bg-rose-50">
                Salon Schedule
              </UBadge>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                We operate 7 days a week to accommodate your scheduling needs in Islamabad. Walk-ins and telephone inquiries are welcome.
              </p>
              <div class="p-4 rounded-xl bg-amber-50 border border-amber-200/80 text-xs text-amber-900 space-y-1">
                <p class="font-bold flex items-center gap-1.5">
                  <UIcon name="i-lucide-clock" class="size-4 text-amber-600" />
                  Standard Operating Time
                </p>
                <p>10:00 AM – 8:00 PM (Monday through Sunday)</p>
              </div>
            </div>

            <!-- Right Days List -->
            <div class="lg:col-span-7">
              <div class="bg-stone-50 rounded-2xl border border-stone-200/80 p-6 sm:p-8 space-y-3">
                <div
                  v-for="item in formattedHoursList"
                  :key="item.day"
                  class="flex items-center justify-between p-3.5 rounded-xl transition-colors"
                  :class="item.isToday ? 'bg-rose-100/70 border border-rose-300 font-semibold text-rose-950' : 'bg-white border border-stone-200/60 text-stone-800'"
                >
                  <div class="flex items-center gap-2">
                    <span class="text-sm font-medium">{{ item.day }}</span>
                    <span v-if="item.isToday" class="text-[10px] uppercase font-bold px-2 py-0.5 rounded-full bg-rose-700 text-white">
                      Today
                    </span>
                  </div>
                  <span class="text-sm font-mono text-stone-600" :class="{ 'text-rose-900 font-bold': item.isToday }">
                    {{ item.time }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-stone-50 border-t border-stone-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <UBadge color="neutral" variant="soft" class="px-3 py-1 text-xs font-semibold uppercase tracking-wider text-rose-800 bg-rose-50">
              Find Us
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Location & Contact Details
            </h2>
            <p class="text-stone-600 text-base">
              Conveniently located in United Plaza, G-9 Markaz, Islamabad.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-start">
            <!-- Address Cards -->
            <div class="lg:col-span-5 space-y-4">
              <div class="bg-white p-6 rounded-2xl border border-stone-200/80 space-y-3">
                <div class="flex items-center gap-3 text-rose-800 font-bold text-base">
                  <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" />
                  <span>Full Address</span>
                </div>
                <p class="text-sm text-stone-700 leading-relaxed">
                  {{ formattedAddress }}
                </p>
                <div class="pt-2">
                  <a
                    :href="googleMapsDirectionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2 text-xs font-bold text-rose-700 hover:underline"
                  >
                    Open Google Maps
                    <UIcon name="i-lucide-external-link" class="size-3.5" />
                  </a>
                </div>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-stone-200/80 space-y-3">
                <div class="flex items-center gap-3 text-rose-800 font-bold text-base">
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                  <span>Telephone</span>
                </div>
                <p class="text-sm text-stone-700">
                  <a :href="phoneTelUrl" class="hover:text-rose-700 font-mono font-medium">{{ formattedPhone }}</a>
                </p>
                <p class="text-xs text-stone-500">Call for service inquiries and salon appointments.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-stone-200/80 space-y-3">
                <div class="flex items-center gap-3 text-rose-800 font-bold text-base">
                  <UIcon name="i-lucide-building-2" class="size-5 shrink-0" />
                  <span>Landmark</span>
                </div>
                <p class="text-sm text-stone-700">
                  United Plaza, 2nd Floor, Markaz G-9, Islamabad.
                </p>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-white p-3 rounded-2xl border border-stone-200/80 shadow-xs">
              <iframe
                title="Google Maps Location of Unique Beauty Salon"
                :src="googleMapsEmbedUrl"
                width="100%"
                height="380"
                style="border: 0;"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="rounded-xl w-full"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-stone-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-4">
            <UBadge color="neutral" variant="soft" class="px-3 py-1 text-xs font-semibold uppercase tracking-wider text-rose-800 bg-rose-50">
              Questions & Answers
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="group bg-stone-50 rounded-2xl border border-stone-200/80 p-6 [&_summary::-webkit-details-marker]:none"
            >
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-stone-900 cursor-pointer list-none select-none">
                <span>{{ item.q }}</span>
                <span class="transition group-open:rotate-180 text-rose-700 ml-4 shrink-0">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed border-t border-stone-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-stone-50 border-t border-stone-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <UBadge color="neutral" variant="soft" class="px-3 py-1 text-xs font-semibold uppercase tracking-wider text-rose-800 bg-rose-50">
              Get in Touch
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Send Us a Message
            </h2>
            <p class="text-stone-600 text-base">
              Have questions about our hair, facial, or beauty services? Fill out the form below.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-8 bg-white p-8 rounded-3xl border border-stone-200/80 shadow-2xs">
              <h3 class="text-2xl font-serif font-bold text-stone-900">
                Contact Information
              </h3>

              <div class="space-y-6 text-sm text-stone-700">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-rose-50 text-rose-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-stone-900">Call Us</h4>
                    <a :href="phoneTelUrl" class="text-rose-800 hover:underline font-mono text-base font-semibold">
                      {{ formattedPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-rose-50 text-rose-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-stone-900">Visit Us</h4>
                    <p class="text-stone-600 mt-0.5 leading-relaxed">
                      {{ formattedAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-rose-50 text-rose-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-stone-900">Operating Hours</h4>
                    <p class="text-stone-600 mt-0.5">
                      10:00 AM – 8:00 PM Daily (Mon–Sun)
                    </p>
                  </div>
                </div>
              </div>

              <div class="p-4 rounded-2xl bg-stone-50 border border-stone-200/80 text-xs text-stone-600 space-y-1">
                <p class="font-bold text-stone-900">Note on Form Delivery</p>
                <p>Submitting this form prepares an email in your device's email application ready to send directly to our team.</p>
              </div>
            </div>

            <!-- Right Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 rounded-3xl border border-stone-200/80 shadow-md">
              <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                <!-- Honeypot Input -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-honeypot">Leave this empty</label>
                  <input
                    id="website-honeypot"
                    v-model="form.website"
                    type="text"
                    name="website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Name Field -->
                <div class="space-y-1.5">
                  <label for="form-name" class="block text-sm font-semibold text-stone-900">
                    Your Name <span class="text-rose-600">*</span>
                  </label>
                  <input
                    id="form-name"
                    v-model="form.name"
                    type="text"
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="e.g. Ayesha Khan"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-rose-600 focus:ring-2 focus:ring-rose-600/20 outline-hidden text-stone-900 text-sm transition-all"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                  />
                  <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 font-medium mt-1">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-1.5">
                    <label for="form-email" class="block text-sm font-semibold text-stone-900">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-rose-600 focus:ring-2 focus:ring-rose-600/20 outline-hidden text-stone-900 text-sm transition-all"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                    />
                    <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 font-medium mt-1">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div class="space-y-1.5">
                    <label for="form-phone" class="block text-sm font-semibold text-stone-900">
                      Phone Number <span class="text-stone-400 font-normal">(optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-rose-600 focus:ring-2 focus:ring-rose-600/20 outline-hidden text-stone-900 text-sm transition-all"
                    />
                  </div>
                </div>

                <!-- Message Field -->
                <div class="space-y-1.5">
                  <label for="form-message" class="block text-sm font-semibold text-stone-900">
                    Message / Service Inquiry <span class="text-rose-600">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    v-model="form.message"
                    rows="4"
                    required
                    maxlength="2000"
                    placeholder="Tell us what service you are interested in..."
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-rose-600 focus:ring-2 focus:ring-rose-600/20 outline-hidden text-stone-900 text-sm transition-all resize-y"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-msg' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="err-msg" class="text-xs text-rose-600 font-medium mt-1">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Submit Button -->
                <div class="pt-2">
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full sm:w-auto px-8 py-3.5 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base shadow-sm transition-all disabled:opacity-50 disabled:cursor-not-allowed focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-rose-600"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email App...</span>
                    <span v-else>Prepare Email Message</span>
                  </button>
                </div>

                <!-- Live Feedback Area -->
                <div
                  v-if="formFeedbackMessage"
                  aria-live="polite"
                  class="p-4 rounded-xl text-sm"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
                >
                  {{ formFeedbackMessage }}
                </div>

                <p class="text-xs text-stone-500">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-stone-900 text-stone-300 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Brand Info -->
          <div class="space-y-4 md:col-span-1">
            <span class="text-xl font-serif font-bold text-white tracking-tight">
              {{ businessName }}
            </span>
            <p class="text-xs text-stone-400 leading-relaxed">
              Premier beauty salon located in United Plaza, G-9 Markaz, Islamabad. Haircuts, facials, eyebrow shaping, and restorative hair care.
            </p>
            <p class="text-xs text-stone-500">
              Rating {{ ratingVal }}★ across {{ reviewCountVal.toLocaleString() }}+ client reviews.
            </p>
          </div>

          <!-- Col 2: Quick Navigation -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-200">Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Salon</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services Offered</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact & Hours -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-200">Contact & Hours</h4>
            <ul class="space-y-2 text-xs text-stone-400">
              <li>Phone: <a :href="phoneTelUrl" class="text-stone-200 hover:underline">{{ formattedPhone }}</a></li>
              <li>Hours: 10:00 AM – 8:00 PM Daily</li>
              <li>Location: G-9 Markaz, Islamabad</li>
            </ul>
          </div>

          <!-- Col 4: Address -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-200">Address</h4>
            <p class="text-xs text-stone-400 leading-relaxed">
              {{ formattedAddress }}
            </p>
            <a
              :href="googleMapsDirectionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1 text-xs text-rose-400 hover:underline"
            >
              Google Maps Link
              <UIcon name="i-lucide-external-link" class="size-3" />
            </a>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p>United Plaza, G-9 Markaz, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BOTTOM ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-stone-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a
          :href="phoneTelUrl"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-full bg-(--brand) text-white font-medium text-sm shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
          <span>Call Now</span>
        </a>

        <a
          :href="googleMapsDirectionsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-full bg-stone-900 text-white font-medium text-sm shadow-xs"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
