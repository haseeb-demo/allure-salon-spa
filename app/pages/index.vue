<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: 'Allure Salon & Spa',
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: 'Marina Commercial, Plaza # 16 Bahria, Corniche Road, opp. Mini Golf Club, Phase 4 Bahria Town, Rawalpindi, 48000, Pakistan',
  complete_address: {
    borough: 'Phase 4 Bahria Town',
    street: 'Marina Commercial, Plaza # 16 Bahria, Corniche Road, opp. Mini Golf Club',
    city: 'Rawalpindi',
    postal_code: '48000',
    country: 'PK'
  },
  latitude: 33.5465713,
  longitude: 73.1265252,
  phone: '+92 51 6101860',
  review_count: 813,
  review_rating: 4.4,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcTyZLBboULL914PRWSYSJEfDNllN_DGP5STpoP9aZ_5m0TodJv-h1qyA4IUBc6All4y39ySzDlm1eOrmqDzmHLYILnMmt_x-ioLX2lFSfli6TnjFoc1zKyg9xwYcJWNDSqAn0=w408-h408-k-no',
  open_hours: {
    Monday: ['10:30 AM–8 PM'],
    Tuesday: ['10:30 AM–8 PM'],
    Wednesday: ['10:30 AM–8 PM'],
    Thursday: ['10:30 AM–8 PM'],
    Friday: ['10:30 AM–8 PM'],
    Saturday: ['10:30 AM–8 PM'],
    Sunday: ['10:30 AM–8 PM']
  },
  user_reviews: [],
  about: [{ id: 'accessibility', name: 'Accessibility', options: [{ name: 'Wheelchair accessible restroom', enabled: true }] }]
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const metaTitle = computed(() => `${b.value?.title || 'Allure Salon & Spa'} | ${b.value?.category || 'Beauty Salon'} in ${b.value?.complete_address?.city || 'Rawalpindi'}`)
const metaDescription = computed(() => `${b.value?.title || 'Allure Salon & Spa'} is a premier ${b.value?.category?.toLowerCase() || 'beauty salon'} located in ${b.value?.complete_address?.borough || 'Bahria Town'}, ${b.value?.complete_address?.city || 'Rawalpindi'}. Rated ${b.value?.review_rating || 4.4} out of 5 from over ${b.value?.review_count || 800}+ reviews.`)

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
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

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    image: b.value?.thumbnail,
    telephone: b.value?.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  }),
  defineWebPage({
    name: metaTitle
  })
])

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  activeDay.value = days[todayIndex] || ''
})

const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  if (cats.length > 0) return cats
  const cat = cleanString(b.value?.category)
  return cat ? [cat] : ['Beauty Salon & Spa']
})

const servicesList = [
  {
    name: 'Signature Haircuts & Styling',
    description: 'Expert styling, precision cuts, and bouncy blow-drys tailored to your hair type and personal preference.',
    icon: 'i-lucide-scissors'
  },
  {
    name: 'Advanced Hair Treatments',
    description: 'Professional treatments designed to smooth frizzy, rough, or damaged hair, leaving it silky and manageable.',
    icon: 'i-lucide-sparkles'
  },
  {
    name: 'Professional Makeup Artistry',
    description: 'Flawless makeup applications for special occasions, parties, and bridal events by skilled artists.',
    icon: 'i-lucide-brush'
  },
  {
    name: 'Nail Care & Extensions',
    description: 'Detailed manicure and pedicure services with careful application standards and expert aftercare guidance.',
    icon: 'i-lucide-hand'
  }
]

const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const thumb = cleanString(b.value?.thumbnail)
  const reviewImgs = safeArray(b.value?.user_reviews).flatMap((r: any) => safeArray<string>(r?.Images))
  const combined = [...imgs, ...(thumb ? [thumb] : []), ...reviewImgs]
  return Array.from(new Set(combined.filter(Boolean))).slice(0, 9)
})

const reviewsList = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  return raw
    .filter((r: any) => cleanString(r?.Description || r?.text_original))
    .slice(0, 6)
    .map((r: any) => ({
      name: cleanString(r?.Name) || 'Verified Client',
      rating: Number(r?.Rating) || 5,
      date: cleanString(r?.When) || 'Recent review',
      text: cleanString(r?.Description || r?.text_original),
      avatar: cleanString(r?.ProfilePicture)
    }))
})

const hoursRecord = computed(() => {
  const h = b.value?.open_hours
  if (!h || typeof h !== 'object') return []
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => ({
    day,
    times: safeArray<string>((h as Record<string, any>)[day])
  })).filter(item => item.times.length > 0)
})

const faqsList = [
  {
    q: 'What are your operating hours?',
    a: `We are open every day of the week from 10:30 AM to 8:00 PM to accommodate your schedule.`
  },
  {
    q: 'Where are you located?',
    a: `Our salon is situated at ${cleanString(b.value?.complete_address?.street) || cleanString(b.value?.address)}, ${cleanString(b.value?.complete_address?.borough) || ''} ${cleanString(b.value?.complete_address?.city) || 'Rawalpindi'}.`
  },
  {
    q: 'How can I book an appointment or contact you?',
    a: `You can reach our reception directly by phone at ${cleanString(b.value?.phone) || 'our listed contact number'} or send us a direct enquiry using our contact form.`
  },
  {
    q: 'Is wheelchair access available?',
    a: `Yes, we feature wheelchair accessible restroom facilities to ensure comfort for all our valued guests.`
  }
]

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // honeypot triggered silently
    formStatus.value = 'success'
    formMessage.value = 'Your message has been prepared in your email application.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields correctly.'
    return
  }

  formStatus.value = 'sending'
  const recipient = 'info@alluresalon.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email application should have opened with your message ready. If it did not, please contact us directly by phone or visit our location.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Unable to launch email application. Please use the direct phone number or email provided on this page.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-600 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-semibold tracking-tight text-stone-900">
          <span class="size-9 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">A</span>
          <span>{{ cleanString(b?.title) || 'Allure Salon & Spa' }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-(--brand-ink) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <UButton
            v-if="cleanString(b?.phone)"
            :to="`tel:${b.phone}`"
            variant="solid"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl shadow-xs px-5 py-2.5"
            icon="i-lucide-phone"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-rose-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          v-if="galleryImages.length > 0"
          href="#gallery"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block py-2 text-stone-700 font-medium hover:text-(--brand-ink)"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div v-if="cleanString(b?.phone)" class="pt-2">
          <UButton
            :to="`tel:${b.phone}`"
            block
            size="md"
            class="bg-(--brand) text-white rounded-xl py-3"
            icon="i-lucide-phone"
          >
            Call {{ b.phone }}
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-50 py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-4" />
                <span>{{ cleanString(b?.category) || 'Beauty Salon & Spa' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ cleanString(b?.title) || 'Allure Salon & Spa' }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 text-pretty max-w-2xl">
                Experience premium personal care, expert hair styling, and professional spa treatments in the heart of {{ cleanString(b?.complete_address?.borough) || cleanString(b?.complete_address?.city) || 'Rawalpindi' }}. Rated {{ b?.review_rating || '4.4' }} out of 5 stars by over {{ b?.review_count || '800' }} satisfied clients.
              </p>

              <!-- Rating badge if available -->
              <div v-if="b?.review_rating" class="flex items-center gap-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-medium text-stone-700">
                  <strong class="text-stone-900 font-semibold">{{ b.review_rating }}</strong> / 5.0 rating across <strong class="text-stone-900 font-semibold">{{ b.review_count }}</strong> Google reviews
                </span>
              </div>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <UButton
                  v-if="cleanString(b?.phone)"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl px-8 py-4 justify-center shadow-sm"
                  icon="i-lucide-phone-call"
                >
                  Call for Appointment
                </UButton>
                <UButton
                  to="#contact"
                  size="xl"
                  variant="outline"
                  class="border-stone-300 text-stone-700 hover:bg-stone-100 font-medium rounded-xl px-8 py-4 justify-center"
                  icon="i-lucide-mail"
                >
                  Send Enquiry
                </UButton>
              </div>

              <div class="flex items-center gap-6 pt-6 text-sm text-stone-500 border-t border-stone-200">
                <div v-if="cleanString(b?.complete_address?.city)" class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-stone-400 shrink-0" />
                  <span>{{ b.complete_address.city }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-stone-400 shrink-0" />
                  <span>Open Daily 10:30 AM – 8:00 PM</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-stone-200 aspect-4/3 sm:aspect-square">
                <img
                  v-if="cleanString(b?.thumbnail)"
                  :src="b.thumbnail"
                  :alt="cleanString(b?.title) || 'Salon interior'"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-stone-400 bg-stone-100">
                  <UIcon name="i-lucide-sparkles" class="size-16 mb-2 text-stone-300" />
                  <span class="text-sm font-medium">Professional Salon & Spa Experience</span>
                </div>
                <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent"></div>
                <div class="absolute bottom-4 left-4 right-4 text-white">
                  <p class="text-xs font-semibold tracking-wider uppercase text-rose-200">Bahria Town Phase 4</p>
                  <p class="text-lg font-bold">Marina Commercial, Plaza # 16</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-stone-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-stone-900">{{ b?.review_rating || '4.4' }} / 5</p>
              <p class="text-xs sm:text-sm text-stone-500 font-medium">Client Rating</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-stone-900">{{ b?.review_count || '800+' }}</p>
              <p class="text-xs sm:text-sm text-stone-500 font-medium">Verified Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-stone-900">7 Days</p>
              <p class="text-xs sm:text-sm text-stone-500 font-medium">Open Every Week</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-stone-900">Accessible</p>
              <p class="text-xs sm:text-sm text-stone-500 font-medium">Wheelchair Restroom</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-sm uppercase tracking-wider">
                <span>About Our Salon</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Dedicated to professional care and relaxing experiences
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Located conveniently at Marina Commercial, Plaza # 16 Bahria, Corniche Road (opposite the Mini Golf Club) in Phase 4 Bahria Town, Rawalpindi, {{ cleanString(b?.title) || 'Allure Salon & Spa' }} provides a welcoming and clean environment for all your beauty and personal care needs.
              </p>
              <p class="text-stone-600 leading-relaxed">
                Our experienced stylists and beauty professionals take the time to understand your individual preferences, ensuring every haircut, treatment, and session leaves you looking and feeling your absolute best.
              </p>

              <div class="pt-2 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-stone-50 border border-stone-200">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Professional Team</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Skilled stylists dedicated to detail.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-4 rounded-xl bg-stone-50 border border-stone-200">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-shield-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Clean & Maintained</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Relaxing and hygienic atmosphere.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-stone-100 rounded-2xl p-8 border border-stone-200 space-y-6">
                <h3 class="text-xl font-bold text-stone-900 flex items-center gap-2">
                  <UIcon name="i-lucide-info" class="size-5 text-(--brand-ink)" />
                  <span>Visit Information</span>
                </h3>
                
                <div class="space-y-4 text-sm text-stone-600 divide-y divide-stone-200">
                  <div class="flex items-start gap-3 pt-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-stone-400 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-stone-900">Address</strong>
                      <span>{{ cleanString(b?.complete_address?.street) || cleanString(b?.address) }}</span>
                      <span class="block text-xs text-stone-500 mt-0.5">Opposite Mini Golf Club, Phase 4 Bahria Town, Rawalpindi</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3 pt-4">
                    <UIcon name="i-lucide-phone" class="size-5 text-stone-400 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-stone-900">Phone Contact</strong>
                      <a v-if="cleanString(b?.phone)" :to="`tel:${b.phone}`" class="text-(--brand-ink) hover:underline font-medium">{{ b.phone }}</a>
                      <span v-else class="text-stone-400">Not provided</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3 pt-4">
                    <UIcon name="i-lucide-clock" class="size-5 text-stone-400 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-stone-900">Operating Hours</strong>
                      <span>Open Daily: 10:30 AM – 8:00 PM</span>
                    </div>
                  </div>
                </div>

                <div v-if="cleanString(b?.phone)" class="pt-2">
                  <UButton
                    :to="`tel:${b.phone}`"
                    block
                    size="lg"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl py-3"
                    icon="i-lucide-phone"
                  >
                    Call to Book Appointment
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Our Professional Services
            </h2>
            <p class="text-stone-600 text-lg">
              Expert care and styling services tailored to help you look and feel your confident best.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="(service, index) in servicesList"
              :key="index"
              class="bg-white rounded-2xl p-6 border border-stone-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">{{ service.name }}</h3>
                <p class="text-sm text-stone-600 leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-100">
                <a
                  v-if="cleanString(b?.phone)"
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>Inquire or Book</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Salon Gallery & Client Work
            </h2>
            <p class="text-stone-600 text-lg">
              A glimpse into our salon atmosphere and professional styling sessions.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="relative rounded-2xl overflow-hidden aspect-square bg-stone-100 border border-stone-200 shadow-xs"
            >
              <img
                :src="img"
                :alt="`Salon photo ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-3">
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Selected Client Reviews
              </h2>
              <p class="text-stone-600 text-lg">
                Read authentic experiences shared by our valued clients on Google.
              </p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 bg-white px-6 py-4 rounded-2xl border border-stone-200 shadow-xs">
              <div class="text-3xl font-bold text-stone-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-stone-500 font-medium mt-0.5">Based on {{ b.review_count }} reviews</div>
              </div>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(rev, idx) in reviewsList"
              :key="idx"
              class="bg-white rounded-2xl p-6 border border-stone-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.avatar"
                      :src="rev.avatar"
                      :alt="rev.name"
                      class="size-10 rounded-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">{{ rev.name }}</h3>
                      <p class="text-xs text-stone-400">{{ rev.date }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                  </div>
                </div>

                <p class="text-sm text-stone-600 leading-relaxed line-clamp-6">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="pt-4 border-t border-stone-100 flex items-center justify-between text-xs text-stone-400">
                <span>Verified Google Review</span>
                <span class="text-stone-500 font-medium">★★★★★</span>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-stone-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-lg">
              Visit us during our regular operating hours throughout the week.
            </p>
          </div>

          <div class="bg-stone-50 rounded-2xl p-6 sm:p-8 border border-stone-200 shadow-xs">
            <div v-if="hoursRecord.length > 0" class="divide-y divide-stone-200">
              <div
                v-for="(item, idx) in hoursRecord"
                :key="idx"
                class="py-3.5 flex items-center justify-between text-sm sm:text-base"
                :class="item.day === activeDay ? 'font-bold text-(--brand-ink) bg-(--brand-soft)/50 -mx-4 px-4 rounded-lg' : 'text-stone-700'"
              >
                <div class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span v-if="item.day === activeDay" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
                </div>
                <div class="font-medium text-stone-900">
                  <span v-for="(time, tIdx) in item.times" :key="tIdx">{{ time }}</span>
                </div>
              </div>
            </div>
            <div v-else class="text-center py-8 text-stone-500">
              Operating hours information is currently unavailable.
            </div>

            <div v-if="cleanString(b?.phone)" class="mt-8 pt-6 border-t border-stone-200 text-center">
              <p class="text-sm text-stone-600 mb-4">Have questions about our availability or services?</p>
              <UButton
                :to="`tel:${b.phone}`"
                size="lg"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl px-8"
                icon="i-lucide-phone"
              >
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Our Location & Directions
            </h2>
            <p class="text-stone-600 text-lg">
              Easily find our salon in Bahria Town, Rawalpindi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-2xl border border-stone-200 shadow-xs">
              <div class="space-y-2">
                <span class="text-xs font-semibold text-(--brand-ink) uppercase tracking-wider">Address Details</span>
                <h3 class="text-xl font-bold text-stone-900">{{ cleanString(b?.title) || 'Allure Salon & Spa' }}</h3>
              </div>

              <div class="space-y-4 text-sm text-stone-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-stone-400 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-medium text-stone-900">{{ cleanString(b?.complete_address?.street) || cleanString(b?.address) }}</p>
                    <p class="text-stone-500 mt-0.5">Opposite Mini Golf Club, Phase 4 Bahria Town, Rawalpindi, 48000</p>
                  </div>
                </div>

                <div v-if="cleanString(b?.phone)" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-stone-400 shrink-0" />
                  <a :href="`tel:${b.phone}`" class="font-medium text-(--brand-ink) hover:underline">{{ b.phone }}</a>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  v-if="b?.latitude && b?.longitude"
                  :to="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  block
                  size="lg"
                  variant="outline"
                  class="border-stone-300 text-stone-700 hover:bg-stone-100 rounded-xl"
                  icon="i-lucide-external-link"
                >
                  Open in Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-stone-200 shadow-xs bg-stone-200 h-[400px]">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Salon Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-stone-500 bg-stone-100">
                  <p class="text-sm">Map coordinates unavailable.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-lg">
              Quick answers about our salon, location, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details
               v-for="(faq, idx) in faqsList"
              :key="idx"
              class="group bg-stone-50 rounded-2xl p-6 border border-stone-200 open:bg-white open:shadow-xs transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg list-none">
                <span>{{ faq.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Get in Touch
            </h2>
            <p class="text-stone-600 text-lg">
              Contact our reception or send us an enquiry directly.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8 bg-white p-8 rounded-2xl border border-stone-200 shadow-xs">
              <div class="space-y-2">
                <span class="text-xs font-semibold text-(--brand-ink) uppercase tracking-wider">Direct Contact</span>
                <h3 class="text-2xl font-bold text-stone-900">We'd love to hear from you</h3>
                <p class="text-sm text-stone-600">
                  Reach out by phone or visit us during operating hours for prompt assistance.
                </p>
              </div>

              <div class="space-y-6 text-sm">
                <div v-if="cleanString(b?.phone)" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-stone-900 text-base">Phone</strong>
                    <a :href="`tel:${b.phone}`" class="text-(--brand-ink) hover:underline font-medium text-base">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-stone-900 text-base">Location</strong>
                    <span class="text-stone-600">{{ cleanString(b?.complete_address?.street) || cleanString(b?.address) }}</span>
                    <span class="block text-stone-500 mt-0.5">Phase 4 Bahria Town, Rawalpindi</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-stone-900 text-base">Hours</strong>
                    <span class="text-stone-600">Open Daily: 10:30 AM – 8:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-stone-200 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="space-y-2">
                  <h3 class="text-xl font-bold text-stone-900">Send a Message</h3>
                  <p class="text-sm text-stone-600">Fill out the form below to prepare your enquiry message.</p>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-stone-900">Your Name <span class="text-rose-600">*</span></label>
                    <input
                      type="text"
                      id="name"
                      v-model="contactForm.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full rounded-xl border border-stone-300 px-4 py-3 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500"
                      placeholder="Enter your name"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-stone-900">Your Email <span class="text-rose-600">*</span></label>
                    <input
                      type="email"
                      id="email"
                      v-model="contactForm.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full rounded-xl border border-stone-300 px-4 py-3 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500"
                      placeholder="name@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-stone-900">Phone Number (Optional)</label>
                  <input
                    type="tel"
                    id="phone"
                    v-model="contactForm.phone"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full rounded-xl border border-stone-300 px-4 py-3 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500"
                    placeholder="+92 ..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-stone-900">Message <span class="text-rose-600">*</span></label>
                  <textarea
                    id="message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full rounded-xl border border-stone-300 px-4 py-3 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div v-if="formMessage" :class="formStatus === 'error' ? 'text-rose-600 bg-rose-50 border-rose-200' : 'text-emerald-700 bg-emerald-50 border-emerald-200'" class="p-4 rounded-xl border text-sm font-medium" aria-live="polite">
                  {{ formMessage }}
                </div>

                <div class="space-y-3 pt-2">
                  <button
                    type="submit"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl py-3.5 px-6 shadow-sm transition-colors text-base flex items-center justify-center gap-2 cursor-pointer min-h-[44px]"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-stone-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center">A</span>
              <span>{{ cleanString(b?.title) || 'Allure Salon & Spa' }}</span>
            </div>
            <p class="text-sm text-stone-400 leading-relaxed">
              Professional beauty salon and spa services located in Bahria Town, Rawalpindi. Dedicated to quality care and client comfort.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Location</h3>
            <p class="text-sm text-stone-400 leading-relaxed">
              {{ cleanString(b?.complete_address?.street) || cleanString(b?.address) }}<br />
              Phase 4 Bahria Town, Rawalpindi, 48000
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Contact</h3>
            <p v-if="cleanString(b?.phone)" class="text-sm text-stone-400">
              Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a>
            </p>
            <p class="text-sm text-stone-400">
              Open Daily: 10:30 AM – 8:00 PM
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ cleanString(b?.title) || 'Allure Salon & Spa' }}. All rights reserved.</p>
          <p>Professional beauty salon services in Rawalpindi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-stone-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <UButton
        v-if="cleanString(b?.phone)"
        :to="`tel:${b.phone}`"
        block
        size="lg"
        class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl py-3 justify-center shadow-xs"
        icon="i-lucide-phone"
      >
        Call Now
      </UButton>
      <UButton
        to="#contact"
        block
        size="lg"
        variant="outline"
        class="flex-1 border-stone-300 text-stone-700 hover:bg-stone-100 font-medium rounded-xl py-3 justify-center"
        icon="i-lucide-mail"
      >
        Enquiry
      </UButton>
    </div>

  </div>
</template>
