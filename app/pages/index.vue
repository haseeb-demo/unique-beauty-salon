<script setup lang="ts">
/**
 * Business Landing Page - Unique Beauty Salon
 * Generated with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light',
});

const business = {
  title: "unique beauty salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "2nd floor, unique beauty salon, United plaza, markaz, G-9 Markaz G 9 Markaz G-9, Islamabad, 46000, Pakistan",
  complete_address: {
    borough: "G-9 Markaz G 9 Markaz G-9",
    street: "2nd floor, United plaza, markaz",
    city: "Islamabad",
    postal_code: "46000",
    state: "",
    country: "PK"
  },
  phone: "+92 322 5123701",
  review_count: 2670,
  review_rating: 4.6,
  reviews_per_rating: {
    "1": 173,
    "2": 24,
    "3": 64,
    "4": 101,
    "5": 2308
  },
  latitude: 33.690232,
  longitude: 73.032833,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdJCUxl7hJvbpbLuUryZACQyl18wFdQZtcf3qTvZw8dM1_BZaZ-GyjGyMhLXZA1TKUErfImHtMmFlrWbMsGzhCsQYPp_l1OhZJ_eKnzShc5J1t2r0rpd_8iaO7lZfK-TOWX0iWG0w=w1200-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    "Monday": ["10 AM–8 PM"],
    "Tuesday": ["10 AM–8 PM"],
    "Wednesday": ["10 AM–8 PM"],
    "Thursday": ["10 AM–8 PM"],
    "Friday": ["10 AM–8 PM"],
    "Saturday": ["10 AM–8 PM"],
    "Sunday": ["10 AM–8 PM"]
  },
  user_reviews: [
    {
      "Name": "Kashaf Xahra",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJmIs3XHByCC31B7XzQay8H-3tnf8g_9RzbCxhEVczq_IaAhw=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "I recently visited Unique beauty clinic in G-9 markaz.I must say it was one of the best salon experiences I've had in Islamabad. From the moment I walked in, the staff was extremely polite, welcoming, and professional. The environment was very clean, comfortable, and relaxing, which immediately made me feel at ease.\nI got my haircut done there and I am completely satisfied with the result. The stylist properly listened to what I wanted, gave me honest suggestions according to my face shape and hair texture, and didn't rush the process at all. The haircut was neat, stylish, and exactly what I was looking for. My hair feels so much healthier, softer, and shinier after the service. I got my facial from there asw which is so goood and the result was amazing . I was amazed when I saw the result. It is so good you should also visited",
      "published_at": "2026-11-25T08:45:02.086539Z"
    },
    {
      "Name": "Saima Hamayoun",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocI2K9vzA1mu9vR1DJ-aReTp5Mf4K9avtxpDP2GjD2TRSXcBIw=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "Absolutely loved my eyebrow experience at Unique Beauty Salon! The staff did an excellent job, paying attention to even the smallest details. They shaped my eyebrows exactly the way I wanted, keeping them natural, neat, and perfectly defined. Their precision, professionalism, and gentle approach made the whole experience so comfortable. I really appreciate how carefully they listen to their clients’ preferences instead of rushing through the service. The results were amazing, and I am genuinely satisfied. Highly recommended for anyone who loves perfectly shaped eyebrows and quality service. Definitely coming back! ❤️",
      "published_at": "2026-11-22T13:54:23.970435Z"
    },
    {
      "Name": "Phoebe Khalid",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKfX1pN0BqfWIWLLRKGVe_-2RDE4RT4Hl__yt0ebuw9lSEsTg=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "Best salon experience ever!\nStaff was very polite and professional.\nThey listened to my hair problem patiently.\noplastia result is amazing, hair is so soft and shiny.\nNo smell, no irritation, very comfortable process.\nSalon was very clean and hygienic.\nPrice was reasonable as compared to quality.\nThey also guided me about aftercare properly.\nI am 100% satisfied with the service.\nHighly recommended to everyone, will definitely visit again.",
      "published_at": "2026-11-21T06:29:43.541114Z"
    },
    {
      "Name": "noorulain Bukhari",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLc4J96a48ispjK1poMRnhd8y2rq8whX3Auu87ElDW6p5gh=s120-c-rp-mo-br100",
      "Rating": 5,
      "text_original": "I had such a lovely experience at Unique Beauty Salon for a facial. The staff was very welcoming and professional, and they explained each step before starting.\nMy skin felt so clean, soft and fresh afterwards. The place was neat, relaxing and the whole treatment was very comfortable. Highly recommended if you want a proper facial in isb .Will definitely come back again! ✨❤️❤️❤️",
      "published_at": "2026-11-22T10:21:26.291866Z"
    }
  ],
  link: "https://www.google.com/maps/place/unique+beauty+salon/data=!4m7!3m6!1s0x38dfbf916b3945bb:0x94b5cbedb37cdd5a!8m2!3d33.690232!4d73.032833!16s%2Fg%2F11g0455503!19sChIJu0U5a5G_3zgRWt18s-3LtZQ?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  place_id: "ChIJu0U5a5G_3zgRWt18s-3LtZQ"
};

// State and Mounted Logic
const isMobileMenuOpen = ref(false);
const todayDay = ref<string | null>(null);

onMounted(() => {
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date());
  } catch (e) {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date());
  }
});

// Computed Values
const brandStyles = {
  '--brand': '#e11d48',      // Rose 600
  '--brand-dark': '#be123c', // Rose 700
  '--brand-soft': '#fff1f2', // Rose 50
  '--brand-ink': '#9f1239'   // Rose 800
};

const formattedPhone = computed(() => business.phone.replace(/[^\d+]/g, ''));
const cleanedAddress = computed(() => {
  const parts = business.complete_address;
  return `${parts.street}, ${parts.borough}, ${parts.city} ${parts.postal_code}, ${parts.country}`.replace(/\s+/g, ' ').replace(/\|\s*/g, '');
});

const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`);

const ratingsData = computed(() => {
  const total = business.review_count;
  return Object.entries(business.reviews_per_rating)
    .map(([stars, count]) => ({
      stars: parseInt(stars),
      percentage: (parseInt(count) / total) * 100
    }))
    .sort((a, b) => b.stars - a.stars);
});

// Helpers
const formatDate = (isoString: string) => {
  const date = new Date(isoString);
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date);
};

const handleImageError = (e: Event) => {
  const target = e.target as HTMLElement;
  if (target) target.style.display = 'none';
};

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value;
};

// SEO
useSeoMeta({
  title: 'Unique Beauty Salon | Professional Beauty Clinic in G-9 Markaz, Islamabad',
  description: 'Experience premium haircuts, facials, and professional hair treatments at Unique Beauty Salon. Over 2,600 reviews with a 4.6-star rating in Islamabad.',
  ogTitle: 'Unique Beauty Salon | Professional Beauty Clinic in Islamabad',
  ogDescription: 'Visit G-9 Markaz\'s top-rated salon for professional beauty services, from stylish haircuts to relaxing facials.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
});

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
});

useSchemaOrg([
  defineLocalBusiness({
    name: 'Unique Beauty Salon',
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
]);

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
);

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
);
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white font-sans text-gray-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-sm focus:bg-white focus:px-4 focus:py-2 focus:ring-2 focus:ring-(--brand) focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-gray-900 uppercase">Unique Beauty Salon</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand-ink)">Location</a>
          <a :href="`tel:${formattedPhone}`" class="rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden">
            Book Appointment
          </a>
        </nav>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMobileMenu"
          class="flex size-10 items-center justify-center rounded-md text-gray-600 md:hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 translate-y-1"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-1"
      >
        <div v-if="isMobileMenuOpen" class="absolute inset-x-0 top-16 z-50 border-b border-gray-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="isMobileMenuOpen = false" class="block py-2 text-lg font-medium text-gray-900">About</a>
            <a href="#services" @click="isMobileMenuOpen = false" class="block py-2 text-lg font-medium text-gray-900">Services</a>
            <a href="#reviews" @click="isMobileMenuOpen = false" class="block py-2 text-lg font-medium text-gray-900">Reviews</a>
            <a href="#contact" @click="isMobileMenuOpen = false" class="block py-2 text-lg font-medium text-gray-900">Location</a>
            <a :href="`tel:${formattedPhone}`" class="block w-full rounded-md bg-(--brand) py-3 text-center font-semibold text-white">
              Call to Book
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="flex flex-col items-start gap-6">
              <UBadge color="rose" variant="subtle" class="font-semibold tracking-wide uppercase">Expert Beauty Clinic</UBadge>
              <h1 class="text-pretty text-4xl font-extrabold tracking-tight text-gray-900 sm:text-6xl uppercase">
                {{ business.title }}
              </h1>
              <p class="max-w-xl text-balance text-lg leading-relaxed text-gray-600 md:text-xl">
                Experience premium beauty services in the heart of Islamabad. From stylish haircuts to rejuvenating facials, we provide expert care in a clean and welcoming environment.
              </p>
              <div class="flex flex-wrap items-center gap-4">
                <div class="flex items-center gap-1">
                  <UIcon name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" />
                  <span class="font-bold text-gray-900">{{ business.review_rating }}</span>
                  <span class="text-gray-500">({{ business.review_count }} Reviews)</span>
                </div>
                <div class="h-4 w-px bg-gray-200"></div>
                <div class="flex items-center gap-1 text-gray-600">
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>G-9 Markaz, Islamabad</span>
                </div>
              </div>
              <div class="flex flex-col w-full gap-4 sm:flex-row sm:w-auto">
                <a :href="`tel:${formattedPhone}`" class="inline-flex items-center justify-center gap-2 rounded-full bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) hover:scale-105 active:scale-95 focus-visible:ring-4 focus-visible:ring-(--brand)/30 focus-visible:outline-hidden">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  Book Appointment
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 rounded-full border-2 border-gray-200 bg-white px-8 py-4 text-lg font-bold text-gray-900 transition-all hover:border-(--brand) hover:bg-(--brand-soft) focus-visible:ring-4 focus-visible:ring-gray-100 focus-visible:outline-hidden">
                  Get Directions
                </a>
              </div>
            </div>
            <div class="relative lg:aspect-square">
              <div class="absolute -inset-4 rounded-3xl bg-(--brand-soft) blur-3xl opacity-50"></div>
              <div class="relative overflow-hidden rounded-3xl shadow-2xl">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} - Interior`"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  width="600"
                  height="800"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Strip -->
      <div class="bg-gray-50 py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <div class="text-3xl font-bold text-gray-900">2,600+</div>
              <div class="text-sm font-medium text-gray-500 uppercase">Happy Clients</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-gray-900">{{ business.review_rating }}</div>
              <div class="text-sm font-medium text-gray-500 uppercase">Avg Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-gray-900">7 Days</div>
              <div class="text-sm font-medium text-gray-500 uppercase">Weekly Service</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-gray-900" v-if="todayDay">{{ business.open_hours[todayDay as keyof typeof business.open_hours][0] }}</div>
              <div class="text-sm font-medium text-gray-500 uppercase">Open Today</div>
            </div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center gap-12 lg:flex-row">
            <div class="w-full lg:w-1/2">
              <h2 class="mb-6 text-3xl font-extrabold tracking-tight text-gray-900 sm:text-4xl">Islamabad's Best Kept Beauty Secret</h2>
              <div class="space-y-4 text-lg leading-relaxed text-gray-600">
                <p>Located in the heart of G-9 Markaz, Islamabad, we pride ourselves on being a premier beauty clinic that puts clients first. Our professional staff is dedicated to providing a relaxing experience that leaves you feeling satisfied and refreshed.</p>
                <p>Guests frequently highlight our polite and welcoming environment, noting that we listen carefully to your needs and offer honest, professional suggestions tailored specifically to you.</p>
                <ul class="grid grid-cols-1 gap-3 pt-4 sm:grid-cols-2">
                  <li class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500" />
                    <span>Clean & Hygienic Environment</span>
                  </li>
                  <li class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500" />
                    <span>Professional & Polite Staff</span>
                  </li>
                  <li class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500" />
                    <span>Expert Consultations</span>
                  </li>
                  <li class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500" />
                    <span>Quality Beauty Products</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="grid w-full grid-cols-2 gap-4 lg:w-1/2">
              <div class="rounded-2xl bg-(--brand-soft) p-8 flex flex-col items-center justify-center text-center">
                <UIcon name="i-lucide-scissors" class="size-12 text-(--brand-ink) mb-4" />
                <h3 class="font-bold text-gray-900">Expert Hair Styling</h3>
              </div>
              <div class="mt-8 rounded-2xl bg-slate-50 p-8 flex flex-col items-center justify-center text-center">
                <UIcon name="i-lucide-sparkles" class="size-12 text-slate-600 mb-4" />
                <h3 class="font-bold text-gray-900">Glow Facials</h3>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-gray-50 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-gray-900 sm:text-4xl">Our Professional Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-gray-600">Expertly crafted beauty treatments designed to enhance your natural look and provide a relaxing escape.</p>
          </div>
          
          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
            <div class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md hover:-translate-y-1">
              <div class="mb-4 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon name="i-lucide-user" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Haircuts & Styling</h3>
              <p class="mt-3 text-gray-600">Neat, stylish cuts tailored to your face shape and hair texture by expert stylists.</p>
            </div>
            
            <div class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md hover:-translate-y-1">
              <div class="mb-4 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Professional Facials</h3>
              <p class="mt-3 text-gray-600">Deep cleansing treatments that leave your skin feeling soft, fresh, and visibly cleaner.</p>
            </div>

            <div class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md hover:-translate-y-1">
              <div class="mb-4 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon name="i-lucide-eye" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Eyebrow Shaping</h3>
              <p class="mt-3 text-gray-600">Precise threading and shaping for perfectly defined, natural-looking eyebrows.</p>
            </div>

            <div class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md hover:-translate-y-1">
              <div class="mb-4 inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon name="i-lucide-zap" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Hair Treatments</h3>
              <p class="mt-3 text-gray-600">Advanced hair solutions like Oplastia for soft, shiny, and healthier hair.</p>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <p class="text-gray-500 italic">Reviewers frequently praise our professional approach and reasonable pricing relative to quality.</p>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 grid gap-12 lg:grid-cols-3">
            <div class="lg:col-span-1">
              <h2 class="text-3xl font-extrabold tracking-tight text-gray-900">What Our Clients Say</h2>
              <div class="mt-8 flex flex-col items-start">
                <div class="flex items-baseline gap-2">
                  <span class="text-5xl font-bold text-gray-900">{{ business.review_rating }}</span>
                  <span class="text-lg text-gray-500">out of 5</span>
                </div>
                <div class="mt-2 flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= Math.floor(business.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-gray-200', 'size-5']" />
                </div>
                <p class="mt-4 text-sm text-gray-600">Based on {{ business.review_count.toLocaleString() }} reviews from real customers in Islamabad.</p>
              </div>

              <!-- Rating Distribution Bars -->
              <div class="mt-10 space-y-3">
                <div v-for="row in ratingsData" :key="row.stars" class="flex items-center gap-4">
                  <span class="w-2 text-sm font-medium text-gray-600">{{ row.stars }}</span>
                  <UIcon name="i-lucide-star" class="size-3 text-gray-400 fill-gray-400" />
                  <div class="h-2 w-full flex-1 rounded-full bg-gray-100 overflow-hidden">
                    <div class="h-full bg-amber-400" :style="{ width: `${row.percentage}%` }"></div>
                  </div>
                  <span class="w-10 text-right text-xs text-gray-400">{{ Math.round(row.percentage) }}%</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-2">
              <div class="grid gap-6 sm:grid-cols-2">
                <div v-for="(review, idx) in business.user_reviews" :key="idx" class="rounded-2xl border border-gray-100 bg-white p-6 shadow-xs">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <div class="font-bold text-gray-900">{{ review.Name }}</div>
                      <div class="text-xs text-gray-500">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="mt-3 flex gap-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= review.Rating ? 'text-amber-400 fill-amber-400' : 'text-gray-200', 'size-3']" />
                  </div>
                  <blockquote class="mt-4 text-sm leading-relaxed text-gray-600 line-clamp-5 whitespace-pre-line">
                    {{ review.text_original }}
                  </blockquote>
                </div>
              </div>
              <div class="mt-8 text-center">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-bold text-(--brand-ink) hover:underline">
                  Read all Google reviews
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="contact" class="scroll-mt-24 bg-gray-50 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-extrabold tracking-tight text-gray-900">Visit Our Clinic</h2>
              <p class="mt-4 text-lg text-gray-600">Conveniently located at United Plaza in G-9 Markaz, Islamabad. Open daily for all your beauty needs.</p>
              
              <div class="mt-8 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900">Address</h3>
                    <p class="mt-1 text-gray-600">{{ cleanedAddress }}</p>
                    <p class="mt-1 text-sm text-gray-500">2nd Floor, United Plaza, Islamabad</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900">Phone</h3>
                    <a :href="`tel:${formattedPhone}`" class="mt-1 block text-lg font-semibold text-(--brand-ink) hover:underline">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white shadow-xs">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold text-gray-900">Opening Hours</h3>
                    <ul class="mt-3 divide-y divide-gray-100">
                      <li v-for="(hours, day) in business.open_hours" :key="day" :class="['flex justify-between py-2 text-sm', day === todayDay ? 'font-bold text-(--brand-ink)' : 'text-gray-600']">
                        <span>{{ day }}</span>
                        <span>{{ hours[0] }}</span>
                      </li>
                    </ul>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-[400px] overflow-hidden rounded-3xl bg-gray-200 shadow-inner lg:h-auto">
              <iframe
                src="https://www.google.com/maps?q=33.690232,73.032833&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="true"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Footer Section -->
      <section class="bg-(--brand) py-16 text-center text-white">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-extrabold sm:text-4xl">Ready for a Transformation?</h2>
          <p class="mt-4 text-lg text-rose-100">Call us now to book your appointment and experience the best salon services in G-9 Markaz, Islamabad.</p>
          <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row">
            <a :href="`tel:${formattedPhone}`" class="inline-flex items-center gap-2 rounded-full bg-white px-10 py-4 text-xl font-bold text-(--brand-ink) shadow-xl transition-all hover:scale-105 active:scale-95 focus-visible:ring-4 focus-visible:ring-white/20 focus-visible:outline-hidden">
              <UIcon name="i-lucide-phone" class="size-6" />
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 py-12 text-gray-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-4">
          <div class="md:col-span-2">
            <div class="text-xl font-bold text-white uppercase">Unique Beauty Salon</div>
            <p class="mt-4 max-w-sm">Professional beauty clinic in Islamabad offering haircuts, facials, and specialized hair treatments in a clean and relaxing environment.</p>
            <div class="mt-6 flex items-center gap-1">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
              <span class="ml-2 text-sm font-medium text-white">{{ business.review_rating }} on Google</span>
            </div>
          </div>
          <div>
            <h4 class="font-bold text-white uppercase">Links</h4>
            <ul class="mt-4 space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white">About Us</a></li>
              <li><a href="#services" class="hover:text-white">Services</a></li>
              <li><a href="#reviews" class="hover:text-white">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white">Location</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-white uppercase">Visit</h4>
            <address class="mt-4 not-italic text-sm space-y-2">
              <p>2nd Floor, United Plaza</p>
              <p>G-9 Markaz, Islamabad</p>
              <p class="mt-2 text-white font-semibold">{{ business.phone }}</p>
            </address>
          </div>
        </div>
        <div class="mt-12 border-t border-gray-800 pt-8 flex flex-col items-center justify-between gap-4 md:flex-row">
          <p class="text-xs">&copy; {{ new Date().getFullYear() }} Unique Beauty Salon. Professional Beauty Clinic.</p>
          <div class="flex gap-6">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-xs hover:text-white">View on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Custom Heading Font */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'Inter', sans-serif;
}

/* Scroll Padding for Sticky Header */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Reduced Motion Support */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
  .transition-all, .transition-colors, .transition-transform {
    transition: none !important;
  }
  .hover\:scale-105:hover, .active\:scale-95:active {
    transform: none !important;
  }
}
</style>
