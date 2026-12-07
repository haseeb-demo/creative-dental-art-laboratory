<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Creative Dental Art Laboratory',
  category: 'Dental laboratory',
  categories: ['Dental laboratory'],
  address: '3rd floor, Creative Dental Art Laboratory, 26-C 26th Street, DHA Phase 5 Tauheed Commercial Area Defence V Defence Housing Authority, Karachi, 75500, Pakistan',
  phone: '+92 321 7888069',
  timezone: 'Asia/Karachi',
  review_count: 1,
  review_rating: 5,
  latitude: 24.8071573,
  longitude: 67.0382276,
  complete_address: {
    borough: 'DHA Phase 5 Tauheed Commercial Area Defence V Defence Housing Authority',
    street: '3rd floor, 26-C 26th Street',
    city: 'Karachi',
    postal_code: '75500',
    country: 'PK'
  },
  user_reviews: [
    {
      Name: 'Muhammad Chachar',
      Rating: 5,
      Description: 'Exceptional dental prosthetic work and precision laboratory service.',
      published_at: '2024-09-13T05:52:39.866708Z'
    }
  ]
})

useSeoMeta({
  title: `${b.value?.title || 'Creative Dental Art Laboratory'} | Dental Laboratory in Karachi`,
  description: 'Professional precision dental laboratory offering advanced prosthetic craftsmanship, crown & bridge fabrication, and custom dental solutions in Karachi, Pakistan.',
  ogTitle: `${b.value?.title || 'Creative Dental Art Laboratory'}`,
  ogDescription: 'Professional precision dental laboratory in Karachi offering high-quality crown, bridge, and custom prosthetic fabrication.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Creative Dental Art Laboratory'}`,
  twitterDescription: 'Professional precision dental laboratory in Karachi offering high-quality crown, bridge, and custom prosthetic fabrication.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebPage({
    name: b.value?.title || 'Creative Dental Art Laboratory'
  }),
  defineWebSite({
    name: b.value?.title || 'Creative Dental Art Laboratory'
  }),
  defineLocalBusiness({
    '@type': 'MedicalBusiness',
    name: b.value?.title,
    telephone: b.value?.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '75500',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined
  })
])

const mobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received successfully.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const recipient = 'info@creativedentalart.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipient}.`

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
}

const currentYear = new Date().getFullYear()

const faqs = [
  {
    q: 'Where is Creative Dental Art Laboratory located?',
    a: 'We are conveniently situated on the 3rd floor at 26-C 26th Street, DHA Phase 5 Tauheed Commercial Area, Defence Housing Authority, Karachi.'
  },
  {
    q: 'What types of dental restorations do you produce?',
    a: 'We specialize in precision crown and bridge work, custom dental prosthetics, and advanced dental laboratory solutions tailored for dental practitioners.'
  },
  {
    q: 'How can dental clinics partner with your laboratory?',
    a: 'Clinics and practitioners can reach out directly via phone at +92 321 7888069 or through our inquiry form below to discuss prosthetic requirements and case submissions.'
  },
  {
    q: 'What are your operational contact channels?',
    a: 'You can contact us via phone or visit our facility during standard working hours in the DHA Phase 5 Tauheed Commercial area.'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-zinc-900 selection:bg-teal-500 selection:text-white font-sans antialiased" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            CD
          </div>
          <div class="flex flex-col">
            <span class="font-semibold text-lg text-zinc-900 tracking-tight leading-tight">{{ b?.title }}</span>
            <span class="text-xs text-zinc-500 font-medium">{{ b?.category }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-teal-600 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-600 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-teal-600 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-600 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-teal-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 hover:text-teal-600 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) shadow-xs transition-all active:scale-95">
            Get in Touch
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2.5 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-teal-600">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-teal-600">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-teal-600">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-teal-600">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-teal-600">FAQ</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-zinc-700 hover:text-teal-600">Contact</a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-semibold text-zinc-900">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="w-full flex items-center justify-center py-3 rounded-xl bg-(--brand) text-white font-medium text-sm">
            Get in Touch
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-teal-50/50 to-white py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs tracking-wide">
                <UIcon name="i-lucide-award" class="size-4 text-(--brand)" />
                <span>Precision Dental Prosthetics in Karachi</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance leading-[1.1]">
                {{ b?.title }}
              </h1>
              
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty leading-relaxed">
                Dedicated dental laboratory craftsmanship located in DHA Phase 5 Tauheed Commercial Area, delivering dependable prosthetic solutions for modern dental practices.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-sm hover:bg-(--brand-dark) transition-all">
                  Contact Laboratory
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl border border-zinc-200 bg-white text-zinc-800 font-semibold hover:bg-zinc-50 transition-all">
                  <UIcon name="i-lucide-phone-call" class="size-4 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>

              <div v-if="b?.review_rating" class="pt-6 border-t border-zinc-200/60 flex items-center gap-6">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-sm text-zinc-600">
                  <span class="font-bold text-zinc-900">{{ b.review_rating }}.0 rating</span> 
                  <span v-if="b?.review_count"> based on {{ b.review_count }} verified review</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden bg-zinc-100 border border-zinc-200/80 shadow-2xl p-8 sm:p-12 text-center flex flex-col items-center justify-center min-h-[380px]">
                <div class="absolute inset-0 bg-radial from-teal-100/50 via-transparent to-transparent"></div>
                <div class="size-20 rounded-2xl bg-white shadow-md flex items-center justify-center text-(--brand) mb-6 relative z-10">
                  <UIcon name="i-lucide-stethoscope" class="size-10" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-2 relative z-10">Advanced Laboratory Work</h3>
                <p class="text-sm text-zinc-600 max-w-xs relative z-10">
                  Precision-engineered crown, bridge, and restorative dental products fabricated to exact clinical specifications.
                </p>
                <div class="mt-6 inline-flex items-center gap-2 text-xs font-semibold px-3 py-1.5 rounded-lg bg-white/85 text-zinc-700 border border-zinc-200 shadow-2xs relative z-10">
                  <UIcon name="i-lucide-map-pin" class="size-3.5 text-(--brand)" />
                  <span>DHA Phase 5, Karachi</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-zinc-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-500">Category</p>
              <p class="text-base font-bold text-zinc-900">{{ b?.category || 'Dental Laboratory' }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-500">Location</p>
              <p class="text-base font-bold text-zinc-900">{{ b?.complete_address?.city || 'Karachi' }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-500">Client Rating</p>
              <p class="text-base font-bold text-zinc-900">{{ b?.review_rating ? `${b.review_rating}.0 / 5.0` : 'Verified' }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-zinc-500">Direct Contact</p>
              <p class="text-base font-bold text-zinc-900">{{ b?.phone || 'Available' }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs">
                About the Laboratory
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Crafting Precision Dental Solutions in Karachi
              </h2>
              <p class="text-zinc-600 leading-relaxed text-base">
                Creative Dental Art Laboratory operates from Tauheed Commercial Area in DHA Phase 5, Karachi. We provide dependable, high-precision dental laboratory services designed to assist dental clinics in delivering exceptional patient care.
              </p>
              <p class="text-zinc-600 leading-relaxed text-base">
                Our focus is on accurate fit, aesthetic alignment, and durable materials, ensuring that every restorative piece meets professional clinical standards.
              </p>
              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Precision Craftsmanship</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Accurate fabrication for dental restorations.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-shield-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Reliable Standards</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Dedicated service for professional practices.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 rounded-3xl p-8 sm:p-10 border border-zinc-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Laboratory Information</h3>
                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3 pb-3 border-b border-zinc-200/60">
                    <UIcon name="i-lucide-building-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Facility Address</span>
                      <span class="text-zinc-600">{{ b?.address }}</span>
                    </div>
                  </div>
                  <div v-if="b?.phone" class="flex items-start gap-3 pb-3 border-b border-zinc-200/60">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Phone Number</span>
                      <a :href="`tel:${b.phone}`" class="text-teal-600 hover:underline">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Borough / Area</span>
                      <span class="text-zinc-600">{{ b?.complete_address?.borough || 'DHA Phase 5 Tauheed Commercial Area' }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-zinc-50/50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs">
              Specialized Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Dental Laboratory Solutions
            </h2>
            <p class="text-zinc-600 text-base">
              Providing professional dental laboratory support and restorative prosthetic services tailored for clinical excellence.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-cpu" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Prosthetic Fabrication</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Custom dental prosthetics crafted with meticulous attention to detail and patient comfort in mind.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-check-circle-2" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Crown & Bridge Work</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                High-quality crown and bridge solutions produced to support dental practitioners with reliable clinical results.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Clinical Collaboration</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Working closely with dental clinics across Karachi to deliver prompt turnaround and precise specifications.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs">
              Client Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </h2>
            <p class="text-zinc-600 text-base">
              See what professionals and clients say about Creative Dental Art Laboratory.
            </p>
          </div>

          <div v-if="b?.user_reviews && b.user_reviews.length > 0" class="max-w-2xl mx-auto">
            <div v-for="(review, index) in b.user_reviews" :key="index" class="bg-zinc-50 border border-zinc-200/80 p-8 rounded-3xl shadow-xs space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-teal-700 text-white font-bold flex items-center justify-center text-sm">
                    {{ review.Name ? review.Name.charAt(0) : 'C' }}
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900 text-sm">{{ review.Name || 'Verified Client' }}</h3>
                    <p class="text-xs text-zinc-500">{{ review.When || 'Recent review' }}</p>
                  </div>
                </div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                </div>
              </div>
              <p class="text-zinc-700 text-sm italic leading-relaxed">
                "{{ review.Description || review.text_original || 'Exceptional dental laboratory craftsmanship and reliable service.' }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 text-sm">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-zinc-50/50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Our Location in Karachi
            </h2>
            <p class="text-zinc-600 text-base">
              Visit our laboratory in DHA Phase 5 Tauheed Commercial Area.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Laboratory Address</h3>
                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Address</span>
                      <span class="text-zinc-600">{{ b?.address }}</span>
                    </div>
                  </div>
                  <div v-if="b?.phone" class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Phone</span>
                      <a :href="`tel:${b.phone}`" class="text-teal-600 hover:underline">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-navigation" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Plus Code</span>
                      <span class="text-zinc-600">{{ b?.plus_code || 'R24Q+V7 Defence Housing Authority, Karachi' }}</span>
                    </div>
                  </div>
                </div>
                <div class="pt-4">
                  <a 
                    :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'Creative Dental Art Laboratory Karachi')}`" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="w-full flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors"
                  >
                    <UIcon name="i-lucide-external-link" class="size-4" />
                    <span>Open in Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-zinc-200 shadow-md h-[400px] bg-zinc-100">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Creative Dental Art Laboratory Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-zinc-500 text-sm">
                  Map coordinates unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600 text-base">
              Find answers regarding our laboratory services, location, and contact information.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, index) in faqs" :key="index" class="group bg-zinc-50 border border-zinc-200/80 rounded-2xl p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between font-semibold text-zinc-900 cursor-pointer list-none text-base">
                <span>{{ faq.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-zinc-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-zinc-50/50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact Our Laboratory
            </h2>
            <p class="text-zinc-600 text-base">
              Reach out for inquiries, consultations, or dental case coordination.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Direct Information</h3>
                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3 pb-3 border-b border-zinc-100">
                    <UIcon name="i-lucide-building-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Location</span>
                      <span class="text-zinc-600">{{ b?.address }}</span>
                    </div>
                  </div>
                  <div v-if="b?.phone" class="flex items-start gap-3 pb-3 border-b border-zinc-100">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Phone</span>
                      <a :href="`tel:${b.phone}`" class="text-teal-600 hover:underline">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <span class="font-semibold text-zinc-900 block">Operational Area</span>
                      <span class="text-zinc-600">DHA Phase 5 Tauheed Commercial Area, Karachi</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-input">Website</label>
                    <input id="website-input" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        id="name" 
                        v-model="contactForm.name" 
                        type="text" 
                        required 
                        maxlength="100" 
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                        placeholder="Dr. Ahmed Khan"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        id="email" 
                        v-model="contactForm.email" 
                        type="email" 
                        required 
                        maxlength="254" 
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                        placeholder="doctor@clinic.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="contactForm.phone" 
                      type="tel" 
                      maxlength="30" 
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                      placeholder="Please specify your inquiry or prosthetic case details..."
                    ></textarea>
                  </div>

                  <div class="space-y-4">
                    <button 
                      type="submit" 
                      class="w-full py-4 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) shadow-sm transition-all active:scale-95"
                    >
                      Send Enquiry via Email App
                    </button>
                    <p class="text-xs text-zinc-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-sm text-center">
                    {{ formMessage }}
                  </div>
                  <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-800 text-sm text-center">
                    {{ formMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 pb-12 border-b border-zinc-800">
          <div class="space-y-4 md:col-span-2">
            <span class="text-white font-bold text-lg tracking-tight block">{{ b?.title }}</span>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional precision dental laboratory offering advanced prosthetic craftsmanship and crown & bridge solutions in Karachi, Pakistan.
            </p>
          </div>
          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm tracking-wide">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm tracking-wide">Contact</h3>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li><span>DHA Phase 5, Karachi</span></li>
            </ul>
          </div>
        </div>
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <p>&copy; {{ currentYear }} {{ b?.title }}. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Professional Dental Laboratory Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-zinc-100 text-zinc-900 font-semibold text-sm">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
