<script setup lang="ts">
/**
 * Advocates Innovative Lawyers Form - Landing Page
 * Built with Nuxt 4, Vue 3, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null,
  // Fallback if the path is slightly different in the environment
  onResponseError: async () => {
    const { data: fallback } = await useFetch('api/info.json')
    if (fallback.value) live.value = fallback.value
  }
})

// Helper to sanitize and normalize inputs
const clean = (val: any): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

const safeArr = <T>(val: any): T[] => Array.isArray(val) ? val : []

const b = computed(() => {
  const d = live.value || {}
  return {
    title: clean(d.title) || 'Advocates Innovative Lawyers Form',
    category: clean(d.category) || 'Law Firm',
    categories: safeArr<string>(d.categories),
    phone: clean(d.phone),
    address: clean(d.address),
    city: clean(d.complete_address?.city) || 'Lahore',
    street: clean(d.complete_address?.street),
    postalCode: clean(d.complete_address?.postal_code),
    country: clean(d.complete_address?.country) || 'PK',
    lat: typeof d.latitude === 'number' ? d.latitude : null,
    lng: typeof (d.longitude ?? d.longtitude) === 'number' ? (d.longitude ?? d.longtitude) : null,
    hours: d.open_hours || null,
    thumbnail: d.thumbnail || '',
    timezone: d.timezone || 'Asia/Karachi',
    email: safeArr<string>(d.emails)?.[0] || '',
    website: clean(d.web_site),
    images: safeArr<string>(d.images).filter(i => typeof i === 'string' && i.startsWith('http')),
    reviewsCount: d.review_count || 0,
    rating: d.review_rating || 0
  }
})

// --- SEO & Metadata ---

const seoTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const seoDesc = `Expert legal counsel and innovative advocacy at ${b.value.title}. Located in ${b.value.city}, Pakistan. Dedicated to professional excellence and client success.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.street,
      addressLocality: b.value.city,
      postalCode: b.value.postalCode,
      addressCountry: b.value.country
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    url: b.value.website || undefined
  })
])

// Mandatory OG Images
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

// --- State & Logic ---

const isMounted = ref(false)
const mobileMenuOpen = ref(false)
const todayDay = ref('')

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getUTCDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') mobileMenuOpen.value = false
  })
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Location', href: '#location' },
  { name: 'FAQ', href: '#faq' },
  { name: 'Contact', href: '#contact' }
]

// Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submissionStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const handleContact = () => {
  // Honeypot check
  if (form.website) {
    submissionStatus.value = 'success'
    return
  }

  // Basic validation
  formErrors.name = form.name.trim() ? '' : 'Name is required'
  formErrors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? '' : 'Valid email is required'
  formErrors.message = form.message.trim() ? '' : 'Message is required'

  if (formErrors.name || formErrors.email || formErrors.message) return

  submissionStatus.value = 'sending'

  const subject = encodeURIComponent(`Legal Inquiry from ${form.name.trim()}`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )

  const mailtoUrl = `mailto:${b.value.email || 'advocatesinnovative@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    submissionStatus.value = 'success'
  }, 500)
}

// Map Helper
const mapsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/view?key=&center=${b.value.lat},${b.value.lng}&zoom=16`
  }
  const query = encodeURIComponent(`${b.value.title} ${b.value.address}`)
  return `https://www.google.com/maps?q=${query}&output=embed`
})

const externalMapsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

// Stock Image Fallbacks (Professional Legal & Lahore Theme)
const stockHero = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=2070" // Law library
const stockConsult = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=1000" // Office meeting
const stockCity = "https://images.unsplash.com/photo-1622547748225-3fc4abd2cca0?auto=format&fit=crop&q=80&w=1000" // Lahore/Pakistan architecture feel

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  return imgs.slice(0, 9)
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-amber-100 selection:text-amber-900"
    style="--brand: #0f172a; --brand-dark: #1e293b; --brand-soft: #f1f5f9; --brand-ink: #b45309;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-18 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <a href="#" class="flex items-center gap-2 group">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 sm:text-2xl">{{ b.title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" 
            class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.name }}
          </a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="neutral" variant="solid" size="md" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6">
            Call Office
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button class="md:hidden p-2 text-slate-600 focus:outline-hidden" @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="mobileMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-18 z-40 bg-white border-b border-slate-100 shadow-xl md:hidden">
          <div class="space-y-1 px-4 pt-2 pb-6">
            <a v-for="link in navLinks" :key="link.name" :href="link.href"
              @click="mobileMenuOpen = false"
              class="block rounded-md px-3 py-4 text-base font-medium text-slate-900 hover:bg-slate-50 active:bg-slate-100">
              {{ link.name }}
            </a>
            <div class="mt-4 px-3">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" block size="lg" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl">
                Call Us Now
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero -->
      <section class="relative flex min-h-[85dvh] items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0 opacity-40">
          <img :src="stockHero" alt="Professional Law Library" class="h-full w-full object-cover" 
            fetchpriority="high" loading="eager" referrerpolicy="no-referrer" />
          <div class="absolute inset-0 bg-linear-to-b from-slate-900/80 via-slate-900/40 to-slate-900"></div>
        </div>

        <div class="mx-auto w-full max-w-7xl px-4 py-24 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-3xl">
            <div class="mb-6 inline-flex items-center gap-2 rounded-full bg-amber-500/10 px-4 py-1.5 text-sm font-semibold text-amber-400 backdrop-blur-xs">
              <UIcon name="i-lucide-award" class="size-4" />
              <span>Innovative Advocacy in Lahore</span>
            </div>
            <h1 class="text-4xl font-extrabold tracking-tight text-white sm:text-6xl lg:text-7xl text-balance">
              {{ b.title }}
            </h1>
            <p class="mt-8 text-xl leading-relaxed text-slate-300 text-pretty">
              Comprehensive legal solutions built on integrity, innovation, and a commitment to justice. 
              Serving clients in {{ b.city }} with modern expertise and dedicated representation.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" 
                class="bg-amber-500 hover:bg-amber-600 text-slate-900 font-bold rounded-xl shadow-lg px-8 py-4">
                Consult With Us
              </UButton>
              <UButton to="#about" variant="ghost" size="xl" 
                class="text-white hover:bg-white/10 rounded-xl px-8 py-4 border border-white/20">
                Our Firm
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-white py-12 border-b border-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center md:items-start md:text-left">
              <span class="text-sm font-bold uppercase tracking-widest text-amber-600">Location</span>
              <span class="mt-2 text-lg font-medium text-slate-900">{{ b.city }}, {{ b.country }}</span>
            </div>
            <div class="flex flex-col items-center text-center md:items-start md:text-left">
              <span class="text-sm font-bold uppercase tracking-widest text-amber-600">Expertise</span>
              <span class="mt-2 text-lg font-medium text-slate-900">{{ b.category }}</span>
            </div>
            <div class="flex flex-col items-center text-center md:items-start md:text-left">
              <span class="text-sm font-bold uppercase tracking-widest text-amber-600">Availability</span>
              <span class="mt-2 text-lg font-medium text-slate-900">Mon - Sat, 9am - 5pm</span>
            </div>
            <div class="flex flex-col items-center text-center md:items-start md:text-left">
              <span class="text-sm font-bold uppercase tracking-widest text-amber-600">Client Focus</span>
              <span class="mt-2 text-lg font-medium text-slate-900">Result Oriented</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2 items-center">
            <div class="relative">
              <div class="aspect-4/5 overflow-hidden rounded-3xl shadow-2xl">
                <img :src="stockConsult" alt="Legal consultation" class="h-full w-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
              </div>
              <div class="absolute -bottom-6 -right-6 hidden sm:block size-48 overflow-hidden rounded-2xl border-8 border-white shadow-xl">
                <img :src="stockCity" alt="Lahore Office District" class="h-full w-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
              </div>
            </div>
            
            <div>
              <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Our Professional Legacy</h2>
              <p class="mt-4 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
                Redefining Advocacy with Innovative Legal Solutions
              </p>
              <div class="mt-8 space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  {{ b.title }} is a distinguished law firm situated in {{ b.city }}, Pakistan. Our firm was established on the principles of thorough research, strategic thinking, and a commitment to protecting the rights of our clients through innovative legal pathways.
                </p>
                <p>
                  Located near the Secretariat choak, we are strategically positioned to handle diverse legal matters ranging from civil litigation to corporate consultation. We believe that every legal challenge requires a unique, well-researched perspective, which is why we emphasize "innovation" in our practice.
                </p>
                <p>
                  Whether you are seeking consultation on commercial contracts or requiring representation in judicial proceedings, our team of dedicated advocates brings professional rigor and a client-first approach to every case.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-1 gap-6 sm:grid-cols-2">
                <div class="flex items-start gap-3">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-amber-100 text-amber-700">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Personalized Strategy</h3>
                    <p class="text-sm text-slate-500">Every client receives a custom legal roadmap.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-amber-100 text-amber-700">
                    <UIcon name="i-lucide-search" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Research Driven</h3>
                    <p class="text-sm text-slate-500">Decisions backed by rigorous case law study.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Areas of Practice</h2>
            <p class="mt-4 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Comprehensive Legal Representation</p>
            <p class="mt-6 text-lg text-slate-600">As a full-service law firm, we provide expert guidance across multiple legal disciplines, ensuring your interests are protected at every level.</p>
          </div>

          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div class="group relative rounded-2xl border border-slate-100 bg-slate-50 p-8 transition-all hover:shadow-xl hover:border-amber-200">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-slate-900 text-white transition-transform group-hover:scale-110">
                <UIcon name="i-lucide-gavel" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Civil Litigation</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">Dedicated advocacy for property disputes, contract enforcement, and civil rights matters in Lahore's judicial system.</p>
            </div>

            <div class="group relative rounded-2xl border border-slate-100 bg-slate-50 p-8 transition-all hover:shadow-xl hover:border-amber-200">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-slate-900 text-white transition-transform group-hover:scale-110">
                <UIcon name="i-lucide-briefcase" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Corporate & Commercial</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">Providing businesses with legal frameworks, regulatory compliance support, and innovative contractual solutions.</p>
            </div>

            <div class="group relative rounded-2xl border border-slate-100 bg-slate-50 p-8 transition-all hover:shadow-xl hover:border-amber-200">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-slate-900 text-white transition-transform group-hover:scale-110">
                <UIcon name="i-lucide-users" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Family & Personal Law</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">Sensitive handling of personal legal matters, including inheritance, family disputes, and documentation.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="bg-(--brand) py-20 text-white">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold sm:text-4xl">Secure Your Legal Future Today</h2>
          <p class="mt-6 text-xl text-slate-300 max-w-2xl mx-auto">
            Legal challenges don't wait. Our innovative approach provides the clarity and direction you need to move forward with confidence.
          </p>
          <div class="mt-10 flex flex-wrap justify-center gap-4">
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" 
              class="bg-amber-500 hover:bg-amber-600 text-slate-900 font-bold rounded-xl px-10">
              Start Your Consultation
            </UButton>
            <UButton to="#contact" variant="ghost" size="xl" 
              class="text-white border border-white/20 hover:bg-white/10 rounded-xl px-10">
              Send Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" class="py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12">
            <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Firm Gallery</h2>
            <p class="mt-2 text-3xl font-bold text-slate-900">Inside Our Practice</p>
          </div>
          <div class="grid grid-cols-2 gap-4 md:grid-cols-3 lg:grid-cols-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
              class="group relative aspect-square overflow-hidden rounded-2xl bg-slate-100 shadow-sm">
              <img :src="img" :alt="`Gallery image ${idx + 1}`" class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110" 
                loading="lazy" referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <div>
              <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Visit Our Office</h2>
              <p class="mt-4 text-3xl font-bold text-slate-900">Conveniently Located in Gunj</p>
              <p class="mt-6 text-lg text-slate-600">Our office is situated near the Secretariat choak on Shah Kamal Road, making it easily accessible for clients throughout Lahore.</p>
              
              <div class="mt-10 space-y-8">
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-white shadow-sm text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-slate-900">Office Address</h3>
                    <p class="mt-1 text-slate-600 leading-relaxed">{{ b.address }}</p>
                    <a :href="externalMapsUrl" target="_blank" rel="noopener noreferrer" 
                      class="mt-3 inline-flex items-center gap-1 text-sm font-bold text-amber-600 hover:text-amber-700">
                      Get Driving Directions <UIcon name="i-lucide-external-link" class="size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-white shadow-sm text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="w-full">
                    <h3 class="text-lg font-bold text-slate-900">Standard Office Hours</h3>
                    <div class="mt-4 grid grid-cols-1 gap-2 sm:grid-cols-2">
                      <div v-for="(hours, day) in b.hours" :key="day" 
                        class="flex justify-between rounded-lg px-3 py-2 text-sm"
                        :class="[isMounted && todayDay === day ? 'bg-amber-100 text-amber-900 font-bold' : 'bg-white text-slate-600 border border-slate-100']">
                        <span>{{ day }}</span>
                        <span>{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-[500px] overflow-hidden rounded-3xl shadow-xl bg-white border border-slate-100 p-2">
              <iframe :src="mapsUrl" width="100%" height="100%" style="border:0;" allowfullscreen="true" loading="lazy" referrerpolicy="no-referrer-when-downgrade" class="rounded-2xl"></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Common Inquiries</h2>
            <p class="mt-2 text-3xl font-bold text-slate-900">Frequently Asked Questions</p>
          </div>
          
          <div class="space-y-4">
            <details class="group rounded-2xl border border-slate-100 bg-slate-50 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4">
                <h3 class="text-lg font-bold text-slate-900">Do you offer initial legal consultations?</h3>
                <span class="shrink-0 transition duration-300 group-open:-rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes, we provide professional legal consultations. We recommend booking an appointment in advance so our advocates can thoroughly review your specific situation before the meeting.
              </p>
            </details>

            <details class="group rounded-2xl border border-slate-100 bg-slate-50 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4">
                <h3 class="text-lg font-bold text-slate-900">What areas of law do you specialize in?</h3>
                <span class="shrink-0 transition duration-300 group-open:-rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Advocates Innovative Lawyers Form handles a wide range of civil, corporate, and family law matters. We are particularly recognized for our innovative research-led approach to complex litigation.
              </p>
            </details>

            <details class="group rounded-2xl border border-slate-100 bg-slate-50 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4">
                <h3 class="text-lg font-bold text-slate-900">Are you open on weekends?</h3>
                <span class="shrink-0 transition duration-300 group-open:-rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Our office is open on Saturdays from 9:00 AM to 5:00 PM. We are closed on Sundays, but you can always leave us an email or message, and we will respond during our business hours.
              </p>
            </details>

            <details class="group rounded-2xl border border-slate-100 bg-slate-50 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4">
                <h3 class="text-lg font-bold text-slate-900">Where is your office located?</h3>
                <span class="shrink-0 transition duration-300 group-open:-rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We are located at Office #01 on Shah Kamal Road, near the Umer Boys Hostel and the Secretariat choak in Gunj, Lahore. You can find precise directions in our location section above.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24 bg-slate-900 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-sm font-bold uppercase tracking-widest text-amber-500">Contact Us</h2>
              <p class="mt-4 text-4xl font-bold tracking-tight">Speak With a Professional Advocate</p>
              <p class="mt-6 text-lg text-slate-400">Whether you're facing a legal dispute or seeking proactive legal advice, our team is here to provide the innovation and advocacy your case deserves.</p>
              
              <div class="mt-12 space-y-8">
                <a v-if="b.phone" :href="`tel:${b.phone}`" class="flex items-center gap-6 group">
                  <div class="flex size-14 items-center justify-center rounded-2xl bg-slate-800 text-amber-500 transition-colors group-hover:bg-amber-500 group-hover:text-slate-900">
                    <UIcon name="i-lucide-phone" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400">Call Us Directly</p>
                    <p class="text-2xl font-bold">{{ b.phone }}</p>
                  </div>
                </a>

                <div v-if="b.email" class="flex items-center gap-6">
                  <div class="flex size-14 items-center justify-center rounded-2xl bg-slate-800 text-amber-500">
                    <UIcon name="i-lucide-mail" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400">Email Our Office</p>
                    <p class="text-2xl font-bold">{{ b.email }}</p>
                  </div>
                </div>

                <div class="flex items-center gap-6">
                  <div class="flex size-14 items-center justify-center rounded-2xl bg-slate-800 text-amber-500">
                    <UIcon name="i-lucide-map" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400">Visit Lahore Office</p>
                    <p class="text-xl font-bold">{{ b.city }}, Pakistan</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="rounded-3xl bg-white p-8 text-slate-900 shadow-2xl">
              <h3 class="text-2xl font-bold mb-2">Inquiry Form</h3>
              <p class="text-slate-500 mb-8">This form prepares an email message for our office in your default email app.</p>
              
              <form @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" tabindex="-1" autocomplete="off" type="text" />
                </div>

                <div class="grid gap-5 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                      class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition-all focus:border-amber-500 focus:ring-4 focus:ring-amber-500/10 outline-hidden"
                      :class="{'border-red-500': formErrors.name}" />
                    <p v-if="formErrors.name" class="text-xs text-red-500" aria-live="polite">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                      class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition-all focus:border-amber-500 focus:ring-4 focus:ring-amber-500/10 outline-hidden"
                      :class="{'border-red-500': formErrors.email}" />
                    <p v-if="formErrors.email" class="text-xs text-red-500" aria-live="polite">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition-all focus:border-amber-500 focus:ring-4 focus:ring-amber-500/10 outline-hidden" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Brief Message or Case Inquiry</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                    class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition-all focus:border-amber-500 focus:ring-4 focus:ring-amber-500/10 outline-hidden resize-none"
                    :class="{'border-red-500': formErrors.message}"></textarea>
                  <p v-if="formErrors.message" class="text-xs text-red-500" aria-live="polite">{{ formErrors.message }}</p>
                </div>

                <UButton type="submit" block size="xl" :disabled="submissionStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl py-4 shadow-lg disabled:opacity-70">
                  <UIcon v-if="submissionStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin mr-2" />
                  Prepare Email Enquiry
                </UButton>

                <div v-if="submissionStatus === 'success'" class="rounded-xl bg-emerald-50 p-4 text-emerald-800 text-center" aria-live="polite">
                  <p class="font-bold">Message Drafted Successfully</p>
                  <p class="text-sm mt-1">Please confirm and send the email in your app. We will get back to you shortly.</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-20 pb-10 border-t border-slate-200">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <a href="#" class="flex items-center gap-2 mb-6">
              <div class="flex size-8 items-center justify-center rounded bg-slate-900 text-white">
                <UIcon name="i-lucide-scale" class="size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
            </a>
            <p class="text-slate-500 leading-relaxed text-sm">
              Dedicated to professional excellence and client success through innovative legal strategies and thorough advocacy in Lahore, Pakistan.
            </p>
          </div>

          <div>
            <h3 class="text-sm font-bold uppercase tracking-widest text-slate-900 mb-6">Navigation</h3>
            <ul class="space-y-4 text-sm text-slate-500">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="hover:text-(--brand-ink) transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold uppercase tracking-widest text-slate-900 mb-6">Contact Info</h3>
            <ul class="space-y-4 text-sm text-slate-500">
              <li v-if="b.phone" class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-amber-600" />
                <span>{{ b.phone }}</span>
              </li>
              <li v-if="b.email" class="flex items-start gap-3">
                <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-amber-600" />
                <span>{{ b.email }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-amber-600" />
                <span>{{ b.address }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold uppercase tracking-widest text-slate-900 mb-6">Our Location</h3>
            <div class="aspect-square rounded-xl overflow-hidden bg-slate-200 border border-slate-200">
               <iframe :src="mapsUrl" width="100%" height="100%" style="border:0;" loading="lazy" referrerpolicy="no-referrer"></iframe>
            </div>
          </div>
        </div>

        <div class="mt-20 pt-10 border-t border-slate-200 text-center text-sm text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved. Innovative Legal Advocacy in Lahore.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 inset-x-0 z-50 md:hidden bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 pt-3 pb-[calc(env(safe-area-inset-bottom)+12px)] flex gap-3 shadow-2xl">
      <UButton v-if="b.phone" :to="`tel:${b.phone}`" block size="lg" 
        class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl h-12">
        <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
      </UButton>
      <UButton :to="externalMapsUrl" target="_blank" block size="lg" variant="ghost"
        class="grow border border-slate-200 text-slate-900 font-bold rounded-xl h-12">
        <UIcon name="i-lucide-map" class="mr-2" /> Directions
      </UButton>
    </div>

    <!-- Skip to content link for a11y -->
    <a href="#about" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-100 focus:bg-white focus:p-4 focus:rounded-lg focus:shadow-xl focus:text-(--brand-ink) font-bold">
      Skip to content
    </a>
  </div>
</template>

<style>
/* Nuxt UI Overrides & Custom Styles */
:root {
  --ui-primary: 15 23 42; /* Slate 900 */
}

/* Ensure no horizontal overflow */
body {
  overflow-x: hidden;
}

.text-pretty {
  text-wrap: pretty;
}

.text-balance {
  text-wrap: balance;
}

/* Custom Scroll Margin for smooth anchors */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Layout transition for mobile menu */
@media (prefers-reduced-motion: reduce) {
  .transition-transform, .transition-all, .transition-colors, .group-hover\:scale-110 {
    transition: none !important;
    transform: none !important;
  }
}
</style>
</template>
