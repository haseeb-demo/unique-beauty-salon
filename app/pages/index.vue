<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: "Unique Beauty Salon",
  category: "Beauty Salon",
  address: "2nd floor, United plaza, markaz, G-9 Markaz G 9 Markaz G-9, Islamabad, 46000, Pakistan",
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
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdJCUxl7hJvbpbLuUryZACQyl18wFdQZtcf3qTvZw8dM1_BZaZ-GyjGyMhLXZA1TKUErfImHtMmFlrWbMsGzhCsQYPp_l1OhZJ_eKnzShc5J1t2r0rpd_8iaO7lZfK-TOWX0iWG0w=w408-h544-k-no",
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
      Name: "Kashaf Xahra",
      Rating: 5,
      Description: "I recently visited Unique beauty clinic in G-9 markaz. I must say it was one of the best salon experiences I've had in Islamabad. From the moment I walked in, the staff was extremely polite, welcoming, and professional. The environment was very clean, comfortable, and relaxing.",
      When: "a week ago"
    },
    {
      Name: "Saima Hamayoun",
      Rating: 5,
      Description: "Absolutely loved my eyebrow experience at Unique Beauty Salon! The staff did an excellent job, paying attention to even the smallest details. They shaped my eyebrows exactly the way I wanted, keeping them natural and neat.",
      When: "a week ago"
    },
    {
      Name: "Phoebe Khalid",
      Rating: 5,
      Description: "Best salon experience ever! Staff was very polite and professional. They listened to my hair problem patiently. Oplastia result is amazing, hair is so soft and shiny.",
      When: "a week ago"
    },
    {
      Name: "noorulain Bukhari",
      Rating: 5,
      Description: "I had such a lovely experience at Unique Beauty Salon for a facial. The staff was very welcoming and professional, and they explained each step before starting. My skin felt so clean, soft and fresh afterwards.",
      When: "a week ago"
    }
  ]
}

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Experience top-tier beauty care at ${business.title} located in G-9 Markaz, Islamabad. Professional hair styling,facials, treatments, and more with 4.6-star rating.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Visit ${business.title} in Islamabad for premium beauty services, professional styling, and relaxing treatments.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
      <!-- Top Bar / Announcement -->
      <div class="bg-rose-900 text-white text-xs sm:text-sm py-2 px-4 text-center font-medium">
        <span>✨ Welcome to Islamabad's Premier Beauty Destination — Book your appointment today!</span>
        <a :href="`tel:${business.phone}`" class="ml-3 underline hover:text-rose-200 transition-colors inline-flex items-center gap-1 font-semibold">
          <UIcon name="i-lucide-phone" class="w-3.5 h-3.5" /> {{ business.phone }}
        </a>
      </div>

      <!-- Navigation Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100 transition-all">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <a href="#" class="flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-full bg-rose-50 border border-rose-100 flex items-center justify-center text-rose-700 font-bold text-lg shadow-sm group-hover:bg-rose-100 transition-colors">
              UB
            </div>
            <div>
              <span class="text-xl font-bold tracking-tight text-gray-900 capitalize block leading-none">Unique Beauty Salon</span>
              <span class="text-xs text-rose-700 font-medium tracking-wider uppercase mt-1 block">G-9 Markaz, Islamabad</span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-700 transition-colors">About Us</a>
            <a href="#services" class="hover:text-rose-700 transition-colors">Services</a>
            <a href="#highlights" class="hover:text-rose-700 transition-colors">Why Choose Us</a>
            <a href="#reviews" class="hover:text-rose-700 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-rose-700 transition-colors">Hours & Location</a>
          </nav>

          <!-- Actions -->
          <div class="hidden md:flex items-center gap-4">
            <UButton :to="`tel:${business.phone}`" color="rose" variant="solid" size="md" icon="i-lucide-calendar" class="shadow-sm font-medium px-5">
              Book Appointment
            </UButton>
          </div>

          <!-- Mobile Menu Toggle -->
          <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden p-2 rounded-lg text-gray-700 hover:bg-gray-100 focus:outline-none">
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-3">
          <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-700">About Us</a>
          <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-700">Services</a>
          <a href="#highlights" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-700">Why Choose Us</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-700">Reviews</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-gray-700 font-medium hover:text-rose-700">Hours & Location</a>
          <div class="pt-2">
            <UButton :to="`tel:${business.phone}`" color="rose" variant="solid" block icon="i-lucide-calendar">
              Book Appointment
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/50 via-white to-white py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 bg-rose-100/80 text-rose-800 px-3.5 py-1.5 rounded-full text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="w-4 h-4 text-rose-700" /> Islamabad's Top-Rated Beauty Salon
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-[1.1]">
                Redefine Your Beauty & <span class="text-rose-800">Elegance</span>
              </h1>
              <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                Step into a serene environment at United Plaza, G-9 Markaz. From precision haircuts and luxury facials to flawless eyebrow shaping and advanced hair treatments, experience unmatched professional care tailored just for you.
              </p>
              
              <!-- Review badge highlight -->
              <div class="flex items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div class="text-sm font-semibold text-gray-800">
                  {{ business.review_rating }} <span class="text-gray-500 font-normal">({{ business.review_count.toLocaleString() }}+ Verified Reviews)</span>
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton :to="`tel:${business.phone}`" color="rose" size="lg" icon="i-lucide-phone-call" class="w-full sm:w-auto shadow-md font-semibold px-8 py-3.5">
                  Call {{ business.phone }}
                </UButton>
                <UButton to="#services" color="white" variant="outline" size="lg" icon="i-lucide-scissors" class="w-full sm:w-auto font-semibold px-8 py-3.5 border-gray-300 text-gray-700 hover:bg-gray-50">
                  Explore Services
                </UButton>
              </div>

              <!-- Location quick badge -->
              <div class="pt-4 flex items-center justify-center lg:justify-start gap-2 text-sm text-gray-500">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-700 shrink-0" />
                <span>2nd Floor, United Plaza, G-9 Markaz, Islamabad</span>
              </div>
            </div>

            <!-- Hero Image / Thumbnail Presentation -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md">
                <div class="absolute -inset-2 bg-gradient-to-r from-rose-200 to-pink-200 rounded-3xl blur-lg opacity-50"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl border-4 border-white bg-gray-100 aspect-[3/4]">
                  <img :src="business.thumbnail" alt="Unique Beauty Salon Interior and Work" class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-700" loading="eager" />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex items-end p-6">
                    <div class="text-white">
                      <p class="text-xs uppercase tracking-widest text-rose-200 font-semibold">Professional Care</p>
                      <h3 class="text-xl font-bold">Unmatched Salon Experience</h3>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust / Highlights Section -->
      <section id="highlights" class="py-12 bg-gray-50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="w-12 h-12 bg-rose-50 text-rose-700 rounded-full flex items-center justify-center mx-auto mb-3 shadow-sm">
                <UIcon name="i-lucide-star" class="w-6 h-6 fill-rose-700" />
              </div>
              <div class="text-2xl font-extrabold text-gray-900">{{ business.review_rating }} / 5.0</div>
              <p class="text-xs text-gray-500 uppercase tracking-wider font-semibold mt-1">Average Rating</p>
            </div>
            <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="w-12 h-12 bg-rose-50 text-rose-700 rounded-full flex items-center justify-center mx-auto mb-3 shadow-sm">
                <UIcon name="i-lucide-users" class="w-6 h-6" />
              </div>
              <div class="text-2xl font-extrabold text-gray-900">{{ business.review_count.toLocaleString() }}+</div>
              <p class="text-xs text-gray-500 uppercase tracking-wider font-semibold mt-1">Happy Clients</p>
            </div>
            <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="w-12 h-12 bg-rose-50 text-rose-700 rounded-full flex items-center justify-center mx-auto mb-3 shadow-sm">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div class="text-2xl font-extrabold text-gray-900">7 Days</div>
              <p class="text-xs text-gray-500 uppercase tracking-wider font-semibold mt-1">Open All Week</p>
            </div>
            <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="w-12 h-12 bg-rose-50 text-rose-700 rounded-full flex items-center justify-center mx-auto mb-3 shadow-sm">
                <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
              </div>
              <div class="text-2xl font-extrabold text-gray-900">Expert</div>
              <p class="text-xs text-gray-500 uppercase tracking-wider font-semibold mt-1">Professional Staff</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 relative">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-gray-100 bg-gray-50 aspect-[4/3]">
                <img :src="business.thumbnail" alt="Unique Beauty Salon ambiance" class="w-full h-full object-cover" loading="lazy" />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-rose-900 text-white p-6 rounded-2xl shadow-xl hidden sm:block max-w-xs">
                <p class="text-rose-200 text-xs uppercase tracking-widest font-bold">Client Promise</p>
                <p class="text-sm font-medium mt-1">"Extremely polite, welcoming, and professional staff in a clean, hygienic environment."</p>
              </div>
            </div>
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-rose-50 text-rose-800 px-3 py-1 rounded-md text-xs font-bold uppercase tracking-wider">
                About Unique Beauty Salon
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
                Your Sanctuary for Beauty, Care & Relaxation in Islamabad
              </h2>
              <p class="text-gray-600 leading-relaxed text-base">
                Located conveniently on the 2nd floor of United Plaza in G-9 Markaz, Islamabad, <strong class="text-gray-900">Unique Beauty Salon</strong> is renowned for delivering top-tier salon and beauty clinic experiences. From the moment you walk through our doors, our dedicated professionals ensure you feel relaxed, valued, and pampered.
              </p>
              <p class="text-gray-600 leading-relaxed text-base">
                Whether you need a complete hair transformation, rejuvenating facial treatments, precise eyebrow shaping, or specialized hair care like oplastia, our experienced stylists carefully listen to your preferences and provide honest, expert advice tailored to your facial structure and hair texture.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4 font-bold" />
                  </div>
                  <span class="text-sm font-medium text-gray-700">Clean, Hygienic & Relaxing Ambiance</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4 font-bold" />
                  </div>
                  <span class="text-sm font-medium text-gray-700">Patient & Attentive Stylists</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4 font-bold" />
                  </div>
                  <span class="text-sm font-medium text-gray-700">Premium Quality Products</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4 font-bold" />
                  </div>
                  <span class="text-sm font-medium text-gray-700">Reasonable & Transparent Pricing</span>
                </div>
              </div>

              <div class="pt-4">
                <UButton :to="`tel:${business.phone}`" color="rose" variant="solid" icon="i-lucide-phone" size="lg">
                  Call to Schedule: {{ business.phone }}
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-rose-700 text-xs font-bold uppercase tracking-widest bg-rose-100/60 px-3 py-1 rounded-full">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">Professional Beauty Services</h2>
            <p class="text-gray-600 text-base">
              Discover our most sought-after salon and beauty treatments, performed with precision, care, and professional products.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="w-14 h-14 bg-rose-50 text-rose-700 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-scissors" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-2">Hair Styling & Cuts</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                Neat, stylish haircuts tailored to your facial structure and hair texture. Expert guidance on styling, maintenance, and health.
              </p>
              <span class="text-rose-700 text-xs font-semibold uppercase tracking-wider inline-flex items-center gap-1">
                Popular Service <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
              </span>
            </div>

            <!-- Service 2 -->
            <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="w-14 h-14 bg-rose-50 text-rose-700 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-sparkles" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-2">Rejuvenating Facials</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                Professional facial treatments designed to leave your skin feeling clean, soft, fresh, and deeply nourished in a relaxing environment.
              </p>
              <span class="text-rose-700 text-xs font-semibold uppercase tracking-wider inline-flex items-center gap-1">
                Glowing Results <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
              </span>
            </div>

            <!-- Service 3 -->
            <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="w-14 h-14 bg-rose-50 text-rose-700 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-eye" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-2">Eyebrow Shaping</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                Meticulous attention to detail keeping your eyebrows natural, neat, and perfectly defined with a gentle and comfortable approach.
              </p>
              <span class="text-rose-700 text-xs font-semibold uppercase tracking-wider inline-flex items-center gap-1">
                Expert Precision <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
              </span>
            </div>

            <!-- Service 4 -->
            <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="w-14 h-14 bg-rose-50 text-rose-700 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-feather" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-2">Advanced Hair Treatments</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                Specialized treatments like Oplastia leaving hair soft, shiny, healthy, and manageable with minimal irritation and proper aftercare guidance.
              </p>
              <span class="text-rose-700 text-xs font-semibold uppercase tracking-wider inline-flex items-center gap-1">
                Silky & Smooth <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
              </span>
            </div>

            <!-- Service 5 -->
            <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="w-14 h-14 bg-rose-50 text-rose-700 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-heart" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-2">Skin Care Consultations</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                Personalized guidance and skin analysis before treatments, ensuring your skincare routine matches your unique needs.
              </p>
              <span class="text-rose-700 text-xs font-semibold uppercase tracking-wider inline-flex items-center gap-1">
                Personalized Care <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
              </span>
            </div>

            <!-- Service 6 -->
            <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="w-14 h-14 bg-rose-50 text-rose-700 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-smile" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-2">Bridal & Event Makeup</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                Look stunning for your special occasions with professional makeup styling tailored to your features and event theme.
              </p>
              <span class="text-rose-700 text-xs font-semibold uppercase tracking-wider inline-flex items-center gap-1">
                Special Events <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
              </span>
            </div>
          </div>

          <!-- Bottom CTA banner -->
          <div class="mt-12 bg-gradient-to-r from-rose-900 to-rose-950 rounded-2xl p-8 md:p-12 text-white flex flex-col md:flex-row items-center justify-between gap-6 shadow-xl">
            <div>
              <h3 class="text-2xl font-bold mb-2">Ready for a makeover or a relaxing facial?</h3>
              <p class="text-rose-200 text-sm max-w-xl">
                Call us directly at <span class="font-bold text-white underline">{{ business.phone }}</span> to book your session or visit us at G-9 Markaz, Islamabad.
              </p>
            </div>
            <UButton :to="`tel:${business.phone}`" color="white" variant="solid" size="lg" icon="i-lucide-phone" class="font-bold text-rose-900 px-8 py-3.5 shrink-0">
              Call Now
            </UButton>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-rose-700 text-xs font-bold uppercase tracking-widest bg-rose-50 px-3 py-1 rounded-full">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">Loved by Our Clients</h2>
            <p class="text-gray-600 text-base">
              With over 2,670+ reviews and a 4.6-star rating, here is what our wonderful clients have to say about their experience.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(review, index) in business.user_reviews" :key="index" class="bg-gray-50/70 border border-gray-100 rounded-2xl p-8 shadow-sm flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-gray-400 font-medium">{{ review.When }}</span>
                </div>
                <p class="text-gray-700 text-sm sm:text-base leading-relaxed italic mb-6">
                  "{{ review.Description }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-gray-200/60">
                <div class="w-10 h-10 rounded-full bg-rose-200 text-rose-900 font-bold flex items-center justify-center text-sm shadow-sm">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <h4 class="text-sm font-bold text-gray-900">{{ review.Name }}</h4>
                  <p class="text-xs text-gray-500 font-medium">Verified Google Review</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Opening Hours -->
            <div class="lg:col-span-6 bg-white rounded-2xl p-8 sm:p-10 shadow-sm border border-gray-100">
              <div class="flex items-center gap-3 mb-6">
                <div class="w-12 h-12 bg-rose-50 text-rose-700 rounded-xl flex items-center justify-center shadow-sm">
                  <UIcon name="i-lucide-clock" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="text-2xl font-bold text-gray-900">Opening Hours</h3>
                  <p class="text-xs text-gray-500 font-medium">We are open 7 days a week</p>
                </div>
              </div>

              <div class="space-y-3 divide-y divide-gray-100">
                <div v-for="(hours, day) in business.open_hours" :key="day" class="pt-3 first:pt-0 flex justify-between items-center text-sm">
                  <span class="font-semibold text-gray-800">{{ day }}</span>
                  <span class="text-rose-700 font-medium bg-rose-50 px-3 py-1 rounded-full text-xs">{{ hours[0] }}</span>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-gray-100">
                <div class="flex items-center gap-2 text-xs text-gray-500">
                  <UIcon name="i-lucide-info" class="w-4 h-4 text-rose-700 shrink-0" />
                  <span>Appointments recommended for weekends and special treatments.</span>
                </div>
              </div>
            </div>

            <!-- Location & Contact -->
            <div class="lg:col-span-6 bg-white rounded-2xl p-8 sm:p-10 shadow-sm border border-gray-100 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-12 h-12 bg-rose-50 text-rose-700 rounded-xl flex items-center justify-center shadow-sm">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-2xl font-bold text-gray-900">Visit Our Salon</h3>
                    <p class="text-xs text-gray-500 font-medium">Conveniently located in G-9 Markaz</p>
                  </div>
                </div>

                <div class="space-y-4 text-sm text-gray-600 mb-8">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-navigation" class="w-5 h-5 text-rose-700 shrink-0 mt-0.5" />
                    <span>{{ business.address }}</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-700 shrink-0" />
                    <a :href="`tel:${business.phone}`" class="font-semibold text-gray-900 hover:text-rose-700 transition-colors">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="space-y-3">
                <UButton :to="`https://www.google.com/maps/place/unique+beauty+salon/data=!4m7!3m6!1s0x38dfbf916b3945bb:0x94b5cbedb37cdd5a!8m2!3d33.690232!4d73.032833!16s%2Fg%2F11g0455503!19sChIJu0U5a5G_3zgRWt18s-3LtZQ?authuser=0&hl=en`" target="_blank" color="rose" variant="solid" block icon="i-lucide-map" size="lg" class="font-semibold">
                  Get Directions on Google Maps
                </UButton>
                <UButton :to="`tel:${business.phone}`" color="white" variant="outline" block icon="i-lucide-phone-call" size="lg" class="font-semibold border-gray-300 text-gray-700 hover:bg-gray-50">
                  Call {{ business.phone }}
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-white pt-16 pb-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-gray-800">
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-full bg-rose-700 text-white font-bold flex items-center justify-center text-base">
                  UB
                </div>
                <span class="text-lg font-bold tracking-tight text-white">Unique Beauty Salon</span>
              </div>
              <p class="text-gray-400 text-sm leading-relaxed">
                Your premier beauty destination in G-9 Markaz, Islamabad, offering exceptional hair styling, facials, and grooming services.
              </p>
            </div>

            <div>
              <h4 class="text-sm font-bold uppercase tracking-wider text-gray-200 mb-4">Quick Links</h4>
              <ul class="space-y-2.5 text-sm text-gray-400">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#highlights" class="hover:text-white transition-colors">Why Choose Us</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              </ul>
            </div>

            <div>
              <h4 class="text-sm font-bold uppercase tracking-wider text-gray-200 mb-4">Services</h4>
              <ul class="space-y-2.5 text-sm text-gray-400">
                <li>Hair Styling & Haircuts</li>
                <li>Rejuvenating Facials</li>
                <li>Eyebrow Shaping</li>
                <li>Oplastia Hair Treatments</li>
                <li>Bridal & Event Makeup</li>
              </ul>
            </div>

            <div>
              <h4 class="text-sm font-bold uppercase tracking-wider text-gray-200 mb-4">Contact Info</h4>
              <ul class="space-y-3 text-sm text-gray-400">
                <li class="flex items-start gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-500 shrink-0 mt-1" />
                  <span>2nd Floor, United Plaza, G-9 Markaz, Islamabad</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-rose-500 shrink-0" />
                  <a :href="`tel:${business.phone}`" class="hover:text-white transition-colors">{{ business.phone }}</a>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-rose-500 shrink-0" />
                  <span>Open Daily: 10 AM–8 PM</span>
                </li>
              </ul>
            </div>
          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} Unique Beauty Salon, Islamabad. All rights reserved.</p>
            <div class="flex items-center gap-6">
              <a href="#about" class="hover:text-gray-400">Privacy Policy</a>
              <a href="#hours" class="hover:text-gray-400">Terms of Service</a>
              <a :href="`https://www.google.com/maps/place/unique+beauty+salon/data=!4m7!3m6!1s0x38dfbf916b3945bb:0x94b5cbedb37cdd5a!8m2!3d33.690232!4d73.032833!16s%2Fg%2F11g0455503!19sChIJu0U5a5G_3zgRWt18s-3LtZQ?authuser=0&hl=en`" target="_blank" class="hover:text-gray-400">Google Maps Listing</a>
            </div>
          </div>
        </div>
      </footer>
    </div>
  </UApp>
</template>
