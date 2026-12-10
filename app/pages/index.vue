<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "Allure Salon & Spa",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Marina Commercial, Plaza # 16 Bahria, Corniche Road, opp. Mini Golf Club, Phase 4 Bahria Town, Rawalpindi, 48000, Pakistan",
  open_hours: {
    Friday: ["10:30 AM–8 PM"],
    Monday: ["10:30 AM–8 PM"],
    Saturday: ["10:30 AM–8 PM"],
    Sunday: ["10:30 AM–8 PM"],
    Thursday: ["10:30 AM–8 PM"],
    Tuesday: ["10:30 AM–8 PM"],
    Wednesday: ["10:30 AM–8 PM"]
  },
  phone: "+92 51 6101860",
  review_count: 813,
  review_rating: 4.4,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcTyZLBboULL914PRWSYSJEfDNllN_DGP5STpoP9aZ_5m0TodJv-h1qyA4IUBc6All4y39ySzDlm1eOrmqDzmHLYILnMmt_x-ioLX2lFSfli6TnjFoc1zKyg9xwYcJWNDSqAn0=w408-h408-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Phase 4 Bahria Town",
    street: "Marina Commercial, Plaza # 16 Bahria, Corniche Road, opp. Mini Golf Club",
    city: "Rawalpindi",
    postal_code: "48000",
    country: "PK"
  },
  latitude: 33.5465713,
  longitude: 73.1265252,
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Atiya Urooj",
      Rating: 5,
      Description: "I got my PR hair treatment done at allure salon and spa..! Hairstylist issma recommended me for my frizzy and rough hair.. So professional and humble,, She treated me nicely ❤️✨ Now my hairs feel so smooth and detangled👍🏻✨",
      When: "3 months ago",
      published_at: "2026-08-23T12:14:13.458156Z"
    },
    {
      Name: "RUMAISA RIZWAN",
      Rating: 5,
      Description: "I had such a wonderful experience at Allure Salon Bahria! ✨ I got the Signature Haircut with Blow Dry from Nimra, and she did an amazing job. She asked me properly about what I wanted, guided me according to my hair, and made sure she understood my preferences before starting.",
      When: "3 months ago",
      published_at: "2026-08-17T06:09:48.204505Z"
    },
    {
      Name: "Najia Mahmood",
      Rating: 5,
      Description: "I had an amazing experience at Allure Salon. The staff was incredibly professional, welcoming, and attentive throughout my visit. The salon itself was clean, relaxing, and beautifully maintained.",
      When: "4 months ago",
      published_at: "2026-07-20T11:07:52.671825Z"
    }
  ]
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Allure Salon & Spa')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Beauty salon')
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Rawalpindi')
const bizBorough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Phase 4 Bahria Town')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 51 6101860')
const bizAddress = computed(() => cleanString(b.value?.address) || 'Marina Commercial, Plaza # 16 Bahria, Corniche Road, Phase 4 Bahria Town, Rawalpindi')
const bizRating = computed(() => Number(b.value?.review_rating) || 4.4)
const bizReviewCount = computed(() => Number(b.value?.review_count) || 813)
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Experience professional beauty treatments, hair styling, and spa services at ${bizTitle.value} in ${bizBorough}, ${bizCity}. Rated ${bizRating.value} out of 5 stars by over ${bizReviewCount.value} clients.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  ogDescription: `Professional beauty treatments and spa care at ${bizTitle.value}. Book your visit today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | ${bizCategory.value}`,
  twitterDescription: `Professional beauty treatments and spa care at ${bizTitle.value}.`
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

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = cleanString(b.value?.timezone) || undefined
    const d = new Date()
    todayName.value = tz ? new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz }).format(d) : days[d.getDay()]
  } catch {
    todayName.value = ''
  }
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return []
  return Object.entries(oh).map(([day, hours]) => ({
    day,
    hours: Array.isArray(hours) ? hours.join(', ') : String(hours || '')
  }))
})

const servicesList = [
  {
    title: 'Signature Haircuts & Blow Dry',
    description: 'Expert styling tailored to your face shape, hair texture, and personal preference, delivering bouncy, healthy, and manageable hair.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Advanced Hair Treatments',
    description: 'Specialized treatments including smoothing therapies, frizz control, and deep restoration to revitalize damaged or rough hair.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Professional Makeup Artistry',
    description: 'Flawless makeup applications for special occasions, events, and bridal celebrations by experienced makeup artists.',
    icon: 'i-lucide-brush'
  },
  {
    title: 'Relaxing Spa & Care',
    description: 'Rejuvenating services designed to help you unwind, refresh, and maintain healthy personal grooming standards.',
    icon: 'i-lucide-heart-handshake'
  }
]

const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const thumb = cleanString(b.value?.thumbnail)
  const reviews = safeArray<any>(b.value?.user_reviews)
  
  const collected: string[] = []
  if (thumb) collected.push(thumb)
  for (const img of imgs) {
    if (img && typeof img === 'string') collected.push(img)
  }
  for (const rev of reviews) {
    const revImgs = safeArray<string>(rev?.Images)
    for (const ri of revImgs) {
      if (ri && typeof ri === 'string') collected.push(ri)
    }
  }
  return Array.from(new Set(collected)).slice(0, 9)
})

const reviewsList = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  return revs.map(r => ({
    name: cleanString(r?.Name) || 'Verified Client',
    rating: Number(r?.Rating) || 5,
    text: cleanString(r?.Description || r?.text_original) || '',
    when: cleanString(r?.When || r?.published_at) || 'Recent'
  })).filter(r => r.text.length > 0).slice(0, 6)
})

const enabledAttributes = computed(() => {
  const aboutArr = safeArray<any>(b.value?.about)
  const attrs: string[] = []
  for (const group of aboutArr) {
    const options = safeArray<any>(group?.options)
    for (const opt of options) {
      if (opt?.enabled && opt?.name) {
        attrs.push(String(opt.name))
      }
    }
  }
  return attrs
})

const mapEmbedUrl = computed(() => {
  const lat = Number(b.value?.latitude)
  const lon = Number(b.value?.longitude || b.value?.longtitude)
  if (Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const mapExternalUrl = computed(() => {
  const lat = Number(b.value?.latitude)
  const lon = Number(b.value?.longitude || b.value?.longtitude)
  if (Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lon}`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
  }
  return 'https://maps.google.com'
})

const faqList = [
  {
    q: 'What services does Allure Salon & Spa offer?',
    a: 'We offer professional beauty salon services including signature haircuts, blow dries, advanced hair treatments, and expert makeup artistry.'
  },
  {
    q: 'What are your operating hours?',
    a: 'We are open every day of the week from 10:30 AM to 8:00 PM to accommodate your schedule.'
  },
  {
    q: 'Where is the salon located?',
    a: `We are conveniently located at ${bizAddress.value}.`
  },
  {
    q: 'How can I book an appointment or contact the salon?',
    a: `You can reach us directly by calling ${bizPhone} or by sending an enquiry using our contact form below.`
  }
]

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function handleContactSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been prepared.'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill out all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formFeedback.value = 'Input exceeds maximum allowed length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formFeedback.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'contact@example.com' // fallback since emails array is empty
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${formPhone.value.trim() || 'Not provided'}\n\nMessage:\n${message}`)
  
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = `Your email app should have opened. If it did not, contact us directly at ${bizPhone}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Unable to open email client. Please call us directly at ${bizPhone}.`
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-rose-100 selection:text-rose-900 antialiased [--brand:#e11d48] [--brand-dark:#be123c] [--brand-soft:#fff1f2] [--brand-ink:#9f1239]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-600">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-semibold tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="inline-block size-8 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-sans text-sm font-bold">A</span>
          {{ bizTitle }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`" class="text-sm font-medium text-zinc-700 hover:text-rose-600 transition-colors flex items-center gap-1.5">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton :to="`tel:${bizPhone}`" color="neutral" variant="solid" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-full px-5">
            Book Appointment
          </UButton>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#gallery" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Gallery</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-2 flex flex-col gap-3">
          <a :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-zinc-50 font-medium text-zinc-800">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton :to="`tel:${bizPhone}`" color="neutral" block size="lg" class="bg-(--brand) text-white font-medium rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-(--brand-soft)/50 to-white py-16 sm:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-medium">
                <UIcon name="i-lucide-sparkles" class="size-4" />
                <span>{{ bizCategory }} in {{ bizBorough }}, {{ bizCity }}</span>
              </div>
              
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                Elevate your personal care at <span class="text-(--brand)">{{ bizTitle }}</span>
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Discover professional beauty treatments, expert hair styling, and relaxing spa care tailored to your unique preferences in a clean and welcoming environment.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton :to="`tel:${bizPhone}`" size="xl" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-full px-8 shadow-sm">
                  Call to Book
                </UButton>
                <UButton to="#services" variant="outline" size="xl" class="w-full sm:w-auto border-zinc-300 text-zinc-700 hover:bg-zinc-50 font-medium rounded-full px-8">
                  Explore Services
                </UButton>
              </div>

              <div class="pt-4 flex items-center justify-center lg:justify-start gap-6 text-sm text-zinc-600 border-t border-zinc-200/60 max-w-lg mx-auto lg:mx-0">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="font-semibold text-zinc-900">{{ bizRating }}</span>
                  <span class="text-zinc-500">({{ bizReviewCount }} reviews)</span>
                </div>
                <div class="flex items-center gap-1.5 text-zinc-600">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ bizBorough }}, {{ bizCity }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-square rounded-3xl overflow-hidden shadow-xl bg-zinc-100 border border-zinc-200/80">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    :alt="bizTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-scissors" class="size-16 mb-3 opacity-60" />
                    <span class="font-serif text-xl font-semibold">{{ bizTitle }}</span>
                    <span class="text-sm opacity-80 mt-1">{{ bizCategory }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick facts -->
      <section class="border-y border-zinc-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-zinc-50">
              <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Client Rating</p>
              <p class="mt-1 font-serif text-2xl font-bold text-zinc-900 flex items-center justify-center gap-1">
                <span>{{ bizRating }}</span>
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500 text-amber-500" />
              </p>
              <p class="text-xs text-zinc-500 mt-0.5">Based on {{ bizReviewCount }} ratings</p>
            </div>

            <div class="p-4 rounded-2xl bg-zinc-50">
              <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Specialty</p>
              <p class="mt-1 font-serif text-lg font-bold text-zinc-900 truncate">{{ bizCategory }}</p>
              <p class="text-xs text-zinc-500 mt-0.5">Professional Care</p>
            </div>

            <div class="p-4 rounded-2xl bg-zinc-50">
              <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Location</p>
              <p class="mt-1 font-serif text-lg font-bold text-zinc-900 truncate">{{ bizBorough }}</p>
              <p class="text-xs text-zinc-500 mt-0.5">{{ bizCity }}</p>
            </div>

            <div class="p-4 rounded-2xl bg-zinc-50">
              <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Accessibility</p>
              <p class="mt-1 font-serif text-lg font-bold text-zinc-900 truncate">Wheelchair Accessible</p>
              <p class="text-xs text-zinc-500 mt-0.5">Restroom available</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wider uppercase text-(--brand)">
                About Our Salon
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated to professional styling, care, and comfort
              </h2>
              <p class="text-zinc-600 text-base sm:text-lg leading-relaxed">
                Located in the heart of {{ bizBorough }}, {{ bizTitle }} is a premier destination dedicated to delivering exceptional beauty and personal care services. Our experienced stylists and staff take the time to understand your unique preferences and hair type, ensuring you leave feeling confident and refreshed.
              </p>
              <p class="text-zinc-600 text-base leading-relaxed">
                We maintain a clean, comfortable, and well-maintained environment where attention to detail and client satisfaction remain our top priorities.
              </p>

              <div v-if="enabledAttributes.length > 0" class="pt-4">
                <h3 class="text-sm font-semibold text-zinc-900 mb-3">Salon Amenities & Features</h3>
                <div class="flex flex-wrap gap-2">
                  <span v-for="attr in enabledAttributes" :key="attr" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-zinc-100 text-zinc-700 text-xs font-medium">
                    <UIcon name="i-lucide-check" class="size-3.5 text-(--brand)" />
                    <span>{{ attr }}</span>
                  </span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-[4/5] rounded-2xl overflow-hidden bg-zinc-100 shadow-md">
                    <img v-if="galleryImages[0]" :src="galleryImages[0]" alt="Salon interior or service" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-[4/5] rounded-2xl overflow-hidden bg-zinc-100 shadow-md">
                    <img v-if="galleryImages[1]" :src="galleryImages[1]" alt="Styling work" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-28 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Our Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Professional services tailored for you
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Explore our range of specialized beauty treatments and styling services designed to enhance your natural look.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="srv in servicesList" :key="srv.title" class="bg-white p-8 rounded-3xl border border-zinc-200/70 shadow-xs flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon :name="srv.icon" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-semibold text-zinc-900">{{ srv.title }}</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">{{ srv.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-zinc-100 flex items-center justify-between">
                <span class="text-xs font-medium text-zinc-500">Professional Care</span>
                <a :href="`tel:${bizPhone}`" class="text-xs font-semibold text-(--brand) hover:underline flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Visual Showcase</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Moments and work from our salon
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Browse photos capturing our salon environment and client transformations.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-square rounded-2xl overflow-hidden bg-zinc-100 shadow-xs border border-zinc-200/60">
              <img :src="img" :alt="`${bizTitle} photo ${idx + 1}`" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" loading="lazy" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Why Choose Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Experience the difference in every visit
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Our clients consistently highlight our attentive service, professional expertise, and welcoming atmosphere. We strive to provide a relaxing space where your personal care needs are met with high standards.
              </p>
              <div class="pt-2">
                <UButton :to="`tel:${bizPhone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-full px-6">
                  Schedule Your Visit
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-white p-6 rounded-2xl border border-zinc-200/70 shadow-xs space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-semibold text-zinc-900">Experienced Stylists</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Skilled professionals who listen carefully to your preferences and guide you on styling.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200/70 shadow-xs space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-semibold text-zinc-900">Clean & Well-Maintained</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">A pristine environment prioritizing hygiene and your comfort throughout your service.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200/70 shadow-xs space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-heart" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-semibold text-zinc-900">Welcoming Atmosphere</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Friendly and cooperative staff dedicated to making your salon visit enjoyable.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-zinc-200/70 shadow-xs space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-semibold text-zinc-900">Highly Rated</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Backed by hundreds of positive client reviews praising our quality and attention to detail.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready to refresh your look at {{ bizTitle }}?
          </h2>
          <p class="text-rose-100 text-base sm:text-lg max-w-2xl mx-auto text-pretty">
            Contact us today to book an appointment or inquire about our professional beauty and spa services.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <UButton :to="`tel:${bizPhone}`" size="xl" class="bg-white hover:bg-zinc-100 text-zinc-900 font-semibold rounded-full px-8 shadow-sm">
              Call {{ bizPhone }}
            </UButton>
            <UButton to="#contact" variant="outline" size="xl" class="border-white/30 text-white hover:bg-white/10 font-medium rounded-full px-8">
              Send an Enquiry
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Client Feedback</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Selected reviews from our clients
              </h2>
              <p class="text-zinc-600 text-base sm:text-lg">
                Read what our visitors have to say about their experiences at our salon.
              </p>
            </div>
            <div class="flex items-center gap-4 p-4 rounded-2xl bg-zinc-50 border border-zinc-200/60 shrink-0">
              <div class="text-3xl font-serif font-bold text-zinc-900">{{ bizRating }}</div>
              <div>
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <p class="text-xs text-zinc-500 mt-1">Based on {{ bizReviewCount }} Google reviews</p>
              </div>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviewsList" :key="idx" class="bg-zinc-50 p-8 rounded-3xl border border-zinc-200/70 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5" :class="i <= rev.rating ? 'fill-amber-500' : 'text-zinc-300'" />
                  </div>
                  <span class="text-xs text-zinc-500">{{ rev.when }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic line-clamp-6">"{{ rev.text }}"</p>
              </div>
              <div class="pt-4 border-t border-zinc-200/60 flex items-center gap-3">
                <div class="size-9 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-serif font-semibold text-sm">
                  {{ rev.name.charAt(0) }}
                </div>
                <div>
                  <p class="text-sm font-semibold text-zinc-900">{{ rev.name }}</p>
                  <p class="text-xs text-zinc-500">Verified Client</p>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-zinc-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 sm:py-28 bg-zinc-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Operating Hours</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              When we are open
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Visit us during our standard weekly operating hours.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-zinc-200/70 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-100">
              <div v-for="item in openHoursMap" :key="item.day" class="px-6 sm:px-8 py-4 flex items-center justify-between text-sm sm:text-base" :class="item.day === todayName ? 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)' : 'text-zinc-700'">
                <div class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span v-if="item.day === todayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
                </div>
                <span class="font-medium text-zinc-900">{{ item.hours }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Find Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Conveniently located in {{ bizBorough }}
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                {{ bizAddress }}
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Phone Number</p>
                    <a :href="`tel:${bizPhone}`" class="text-sm font-semibold text-zinc-900 hover:text-(--brand)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Directions</p>
                    <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="text-sm font-semibold text-(--brand) hover:underline flex items-center gap-1">
                      <span>Open in Google Maps</span>
                      <UIcon name="i-lucide-external-link" class="size-3.5" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-video w-full rounded-3xl overflow-hidden shadow-md border border-zinc-200/70 bg-zinc-100">
                <iframe 
                  v-if="mapEmbedUrl" 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Salon Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-zinc-500">
                  Map location unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28 bg-zinc-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">FAQ</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently asked questions
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Find quick answers about our services, location, and operating hours.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(item, idx) in faqList" :key="idx" class="group bg-white rounded-2xl border border-zinc-200/70 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-serif text-lg font-semibold text-zinc-900">
                <span>{{ item.q }}</span>
                <span class="size-8 rounded-full bg-zinc-100 text-zinc-600 flex items-center justify-center group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wider uppercase text-(--brand)">Get in Touch</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                We would love to hear from you
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Have questions about our services or want to book an appointment? Reach out to us via phone or send a message using our contact form.
              </p>

              <div class="space-y-4 pt-4 border-t border-zinc-100">
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Phone</p>
                    <a :href="`tel:${bizPhone}`" class="text-sm font-semibold text-zinc-900 hover:text-(--brand)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Address</p>
                    <p class="text-sm font-semibold text-zinc-900">{{ bizAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200/70 shadow-xs">
              <h3 class="font-serif text-2xl font-bold text-zinc-900 mb-2">Send us a message</h3>
              <p class="text-zinc-600 text-sm mb-6">Fill out the form below to prepare your enquiry.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-zinc-700">Your Name <span class="text-rose-600">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100" 
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="Enter your full name"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-zinc-700">Email Address <span class="text-rose-600">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254" 
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="your.email@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-zinc-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30" 
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="+92..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-zinc-700">Message <span class="text-rose-600">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors shadow-xs flex items-center justify-center gap-2"
                  >
                    <span>Send Enquiry</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="mt-2 text-xs text-zinc-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formFeedback" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'">
                  {{ formFeedback }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <h3 class="font-serif text-xl font-semibold text-white">{{ bizTitle }}</h3>
            <p class="text-sm leading-relaxed text-zinc-400">
              Professional beauty treatments, hair styling, and spa services in {{ bizBorough }}, {{ bizCity }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                <a :href="`tel:${bizPhone}`" class="hover:text-white">{{ bizPhone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) mt-0.5 shrink-0" />
                <span>{{ bizAddress }}</span>
              </li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Hours</h4>
            <p class="text-sm leading-relaxed text-zinc-400">
              Open Daily<br />
              10:30 AM – 8:00 PM
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 text-center text-xs text-zinc-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a :href="`tel:${bizPhone}`" class="flex-1 py-3 px-4 rounded-xl bg-zinc-100 text-zinc-900 font-semibold text-sm flex items-center justify-center gap-2">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton :to="`tel:${bizPhone}`" color="neutral" size="lg" class="flex-1 bg-(--brand) text-white font-semibold rounded-xl flex items-center justify-center gap-2">
        <span>Book Visit</span>
      </UButton>
    </div>
  </div>
</template>
