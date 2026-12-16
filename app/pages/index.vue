<script setup lang="ts">
/**
 * Advocates Innovative lawyers form - Official Website
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Fetch Business Data
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Business Data Source with Defensive Defaults
const b = computed(() => {
  const data = live.value || {
    title: "Advocates Innovative lawyers form",
    category: "Law firm",
    categories: ["Law firm"],
    address: "Office #01, Advocates Innovative lawyers form, Shah Kamal Rd, near umer boys Hostel Secretariat choak, Gunj, Lahore, 54000, Pakistan",
    phone: "+92 308 4041925",
    open_hours: {
      Monday: ["9 AM–5 PM"],
      Tuesday: ["9 AM–5 PM"],
      Wednesday: ["9 AM–5 PM"],
      Thursday: ["9 AM–5 PM"],
      Friday: ["9 AM–5 PM"],
      Saturday: ["9 AM–5 PM"],
      Sunday: ["Closed"]
    },
    complete_address: {
      street: "Office #01, Shah Kamal Rd, near umer boys Hostel Secretariat choak",
      city: "Lahore",
      borough: "Gunj",
      postal_code: "54000",
      country: "PK"
    },
    latitude: 31.567526,
    longitude: 74.3824841,
    thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfl48K7yOlG2dIXp_2EXi5XufOOR_GAjOsI4nF6_dNqQJxI35Ffb2WHyEhn35rQIeQ-gmwICocIUCVabbUvLhbRgEY0jsx7QuCIifBOHQjqebbkF8QacfMWCCXZlBIr08gOS7PjT_cUM8Lo=w408-h906-k-no",
    timezone: "Asia/Karachi"
  }
  return data
})

// 3. Helper Utilities
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return (!cleaned || cleaned.toLowerCase() === 'n/a') ? '' : cleaned
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const formatPhone = (phone: string | undefined) => {
  if (!phone) return ''
  return phone.replace(/\s+/g, '')
}

// 4. Page Meta & SEO
const businessName = cleanString(b.value?.title) || 'Advocates Innovative lawyers form'
const city = cleanString(b.value?.complete_address?.city) || 'Lahore'
const category = cleanString(b.value?.category) || 'Law firm'

useSeoMeta({
  title: `${businessName} | ${category} in ${city}`,
  description: `Professional legal representation at ${businessName}. Expert ${category} services in ${city}, Pakistan. Strategic counsel for individuals and businesses.`,
  ogTitle: `${businessName} | ${category} in ${city}`,
  ogDescription: `Dedicated to providing innovative legal solutions. Located in ${city}, ${businessName} offers comprehensive legal support.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  ogImage: b.value?.thumbnail || undefined
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

definePageMeta({
  colorMode: 'light'
})

// 5. Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    }
  })
])

// 6. UI State & Logic
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const isMounted = ref(false)

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }

// 7. Contact Form Logic
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleFormSubmit = () => {
  if (formData.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.name || !formData.email || !formData.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@advocatesinnovative.com'
  const subject = encodeURIComponent(`Legal Inquiry from ${formData.name}`)
  const body = encodeURIComponent(
    `Name: ${formData.name}\n` +
    `Email: ${formData.email}\n` +
    `Phone: ${formData.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// 8. Visual Assets
const stockImages = {
  hero: "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop", // Legal Gavel
  consultation: "https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop", // Law Library
  office: "https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=2070&auto=format&fit=crop" // Professional Office
}

// Map logic
const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_COORDINATES&q=${lat},${lng}`
  }
  return ''
})

const directionsUrl = computed(() => {
  const address = encodeURIComponent(b.value?.address || '')
  return `https://www.google.com/maps/dir/?api=1&destination=${address}`
})

const serviceCategories = [
  { title: 'Civil Litigation', desc: 'Expert representation in civil disputes, property matters, and contract enforcement.', icon: 'i-lucide-balance-scale' },
  { title: 'Corporate Law', desc: 'Comprehensive legal support for businesses, including registration, compliance, and governance.', icon: 'i-lucide-briefcase' },
  { title: 'Family Law', desc: 'Sensitive handling of family matters, including domestic relations and inheritance.', icon: 'i-lucide-users' },
  { title: 'Criminal Defense', desc: 'Dedicated protection of legal rights and strategic defense in criminal proceedings.', icon: 'i-lucide-shield-check' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#1e3a8a',
    '--brand-dark': '#172554',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e40af'
  }">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center">
            <UIcon name="i-lucide-scale" class="text-white size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 hidden sm:block">
            {{ businessName }}
          </span>
          <span class="font-bold text-lg tracking-tight text-slate-900 sm:hidden">AI Lawyers</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton :to="`tel:${formatPhone(b?.phone)}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in ['about', 'services', 'hours', 'contact']" :key="link" :href="`#${link}`" @click="isMenuOpen = false" class="text-lg font-semibold text-slate-700 capitalize">
            {{ link }}
          </a>
          <UButton :to="`tel:${formatPhone(b?.phone)}`" block size="xl" class="bg-(--brand) text-white mt-4">
            {{ b?.phone }}
          </UButton>
        </div>
      </transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img :src="stockImages.hero" alt="Legal Gavel" class="w-full h-full object-cover opacity-15" loading="eager" fetchpriority="high" referrerpolicy="no-referrer">
          <div class="absolute inset-0 bg-linear-to-b from-white via-white/50 to-white"></div>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 w-full">
          <div class="max-w-3xl">
            <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink) mb-6 px-4 py-1.5 text-sm font-bold uppercase tracking-wider rounded-full">
              {{ category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 leading-[1.1] mb-8 text-balance">
              Innovative Legal Counsel for the Modern World
            </h1>
            <p class="text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
              At {{ businessName }}, we blend traditional legal expertise with forward-thinking strategies. Based in {{ city }}, we serve our clients with integrity, dedication, and precision.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton size="xl" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 font-bold text-lg rounded-xl shadow-lg transition-all hover:-translate-y-1">
                Consult an Expert
              </UButton>
              <UButton size="xl" variant="outline" :to="`tel:${formatPhone(b?.phone)}`" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-10 py-4 font-bold text-lg rounded-xl transition-all">
                Call +92 308 4041925
              </UButton>
            </div>

            <div class="mt-16 flex items-center gap-4 text-slate-500 font-medium">
              <div class="flex -space-x-2">
                <UAvatar v-for="i in 3" :key="i" :src="`https://i.pravatar.cc/100?img=${i+10}`" class="border-2 border-white ring-2 ring-slate-100" />
              </div>
              <span>Trusted by clients across Pakistan</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-black text-(--brand-ink) mb-1">Lahore</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Headquarters</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-(--brand-ink) mb-1">Sat-Mon</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Operating Days</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-(--brand-ink) mb-1">Modern</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Approach</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-(--brand-ink) mb-1">6 Days</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Weekly Support</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl relative z-10">
                <img :src="stockImages.consultation" alt="Lawyer Office" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer">
              </div>
              <div class="absolute -bottom-6 -right-6 w-64 h-64 bg-(--brand-soft) rounded-3xl -z-0"></div>
            </div>
            <div>
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Firm Overview</h2>
              <h3 class="text-4xl font-extrabold text-slate-900 mb-8 leading-tight">Advocating for your rights with innovation and integrity.</h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  {{ businessName }} is a premier legal institution located in the heart of Lahore. We pride ourselves on being more than just a law firm; we are strategic partners in our clients' success. 
                </p>
                <p>
                  Specializing in {{ category }}, our firm brings a modern perspective to complex legal challenges. Whether you are navigating individual legal hurdles or corporate complexities, our dedicated advocates provide the clarity and expertise required to achieve favorable outcomes.
                </p>
                <p v-if="b?.complete_address?.borough">
                  Conveniently situated in {{ b.complete_address.borough }}, near the Secretariat, we are positioned to offer accessible and professional legal assistance to the vibrant community of Lahore and beyond.
                </p>
              </div>
              <div class="mt-12 flex gap-8 border-t border-slate-100 pt-10">
                <div v-for="stat in [{l:'Client Focused', v:'100%'}, {l:'Expertise', v:'Diverse'}]" :key="stat.l">
                  <div class="text-2xl font-bold text-slate-900">{{ stat.v }}</div>
                  <div class="text-sm text-slate-500 uppercase tracking-tighter">{{ stat.l }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-20">
            <h2 class="text-sm font-bold tracking-widest text-blue-400 uppercase mb-4">Our Expertise</h2>
            <h3 class="text-4xl md:text-5xl font-bold mb-6">Comprehensive Legal Solutions</h3>
            <p class="text-xl text-slate-400 leading-relaxed">
              We offer a wide array of specialized legal services designed to protect your interests and provide peace of mind.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in serviceCategories" :key="service.title" class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-all hover:-translate-y-2">
              <div class="size-12 bg-blue-600/20 rounded-xl flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-6 text-blue-400" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-20 p-8 md:p-12 rounded-3xl bg-linear-to-r from-blue-900 to-indigo-900 border border-blue-800/50 flex flex-col md:flex-row items-center justify-between gap-8">
            <div class="max-w-2xl text-center md:text-left">
              <h4 class="text-2xl font-bold mb-2">Need a Specific Legal Advice?</h4>
              <p class="text-blue-100/70">Our advocates are ready to discuss your case in detail and provide a tailored legal strategy.</p>
            </div>
            <UButton size="xl" href="#contact" class="bg-white text-blue-900 hover:bg-blue-50 px-8 py-3 font-bold rounded-xl shrink-0">
              Request Consultation
            </UButton>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Today Status -->
      <section id="hours" class="py-24 scroll-mt-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Availability</h2>
              <h3 class="text-4xl font-extrabold text-slate-900 mb-8">Professional Operating Hours</h3>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                We maintain professional office hours to ensure our clients receive dedicated attention. Please find our weekly schedule below.
              </p>
              
              <div v-if="isMounted && todayDay" class="inline-flex items-center gap-3 px-6 py-3 rounded-2xl bg-white shadow-sm border border-slate-100 mb-10">
                <div class="size-3 rounded-full animate-pulse" :class="b?.open_hours?.[todayDay]?.[0]?.toLowerCase().includes('closed') ? 'bg-red-500' : 'bg-emerald-500'"></div>
                <span class="font-bold text-slate-700">
                  Today is {{ todayDay }}: {{ b?.open_hours?.[todayDay]?.[0] || 'Schedule Unavailable' }}
                </span>
              </div>

              <div class="aspect-video rounded-3xl overflow-hidden shadow-lg border border-slate-200">
                <img :src="stockImages.office" alt="Professional Meeting Space" class="w-full h-full object-cover">
              </div>
            </div>

            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                  class="flex items-center justify-between py-4 border-b border-slate-50 last:border-0"
                  :class="{'bg-(--brand-soft) -mx-4 px-4 rounded-xl': day === todayDay}">
                  <span class="font-bold text-slate-700">{{ day }}</span>
                  <span class="text-slate-600 font-medium">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                </div>
              </div>
              <div class="mt-8 p-4 bg-amber-50 rounded-xl border border-amber-100 flex gap-3">
                <UIcon name="i-lucide-info" class="size-5 text-amber-600 shrink-0" />
                <p class="text-sm text-amber-700">Please note that appointments are recommended for detailed legal consultations.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map & Location -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Location</h2>
            <h3 class="text-4xl font-extrabold text-slate-900 mb-6">Visit Our Chambers</h3>
            <p class="text-lg text-slate-600">{{ b?.address }}</p>
          </div>

          <div class="rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-slate-100 aspect-16/9 relative group">
            <iframe 
              v-if="b?.latitude && b?.longitude"
              :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude}&z=16&output=embed`"
              class="w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-700"
              allowfullscreen="" 
              loading="lazy" 
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
            <div v-else class="w-full h-full flex items-center justify-center bg-slate-100">
              <UButton :href="directionsUrl" target="_blank" size="xl" class="bg-(--brand) text-white px-8">
                View on Google Maps
              </UButton>
            </div>
          </div>
          
          <div class="mt-12 grid md:grid-cols-3 gap-8">
            <div class="flex items-start gap-4 p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="size-10 bg-blue-50 rounded-lg flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-600" />
              </div>
              <div>
                <h4 class="font-bold text-slate-900 mb-1">Office Address</h4>
                <p class="text-sm text-slate-500">{{ b?.address }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4 p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="size-10 bg-blue-50 rounded-lg flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-600" />
              </div>
              <div>
                <h4 class="font-bold text-slate-900 mb-1">Direct Contact</h4>
                <p class="text-sm text-slate-500">{{ b?.phone }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4 p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="size-10 bg-blue-50 rounded-lg flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-navigation" class="size-5 text-blue-600" />
              </div>
              <div>
                <h4 class="font-bold text-slate-900 mb-1">Directions</h4>
                <a :href="directionsUrl" target="_blank" class="text-sm font-bold text-(--brand-ink) hover:underline">Open in Google Maps</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-900 scroll-mt-24 relative overflow-hidden">
        <div class="absolute inset-0 z-0 opacity-10">
          <div class="absolute top-0 right-0 w-96 h-96 bg-blue-400 rounded-full blur-[100px]"></div>
          <div class="absolute bottom-0 left-0 w-96 h-96 bg-indigo-500 rounded-full blur-[100px]"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-sm font-bold tracking-widest text-blue-400 uppercase mb-4">Get in Touch</h2>
              <h3 class="text-4xl md:text-5xl font-bold text-white mb-8">Start Your Consultation</h3>
              <p class="text-xl text-slate-400 leading-relaxed mb-12">
                Have a legal question? Our advocates are here to provide clear, actionable advice. Fill out the form or contact us directly using the information provided.
              </p>
              
              <div class="space-y-8">
                <div class="flex items-center gap-6">
                  <div class="size-14 bg-white/5 rounded-2xl flex items-center justify-center border border-white/10 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-500 uppercase tracking-widest font-bold">Call Us Directly</div>
                    <div class="text-2xl font-bold text-white">{{ b?.phone }}</div>
                  </div>
                </div>
                <div class="flex items-center gap-6">
                  <div class="size-14 bg-white/5 rounded-2xl flex items-center justify-center border border-white/10 shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-500 uppercase tracking-widest font-bold">Email Our Team</div>
                    <div class="text-2xl font-bold text-white">info@advocateslaw.com</div>
                  </div>
                </div>
              </div>

              <div class="mt-16 pt-10 border-t border-white/10">
                <div class="flex items-center gap-4 text-slate-400">
                  <div class="size-12 rounded-full bg-emerald-500/20 flex items-center justify-center">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-emerald-500" />
                  </div>
                  <p class="text-sm">Our team typically reviews all legal inquiries within 24-48 business hours.</p>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 md:p-12 shadow-2xl">
              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="formData.website" type="text" name="website" class="hidden" autocomplete="off" aria-hidden="true" tabindex="-1">
                
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label class="block text-sm font-bold text-slate-700">Full Name</label>
                    <input v-model="formData.name" type="text" required placeholder="John Doe" 
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                  </div>
                  <div class="space-y-2">
                    <label class="block text-sm font-bold text-slate-700">Email Address</label>
                    <input v-model="formData.email" type="email" required placeholder="john@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                  </div>
                </div>
                
                <div class="space-y-2">
                  <label class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input v-model="formData.phone" type="tel" placeholder="+92 000 0000000" 
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                </div>

                <div class="space-y-2">
                  <label class="block text-sm font-bold text-slate-700">Message / Inquiry</label>
                  <textarea v-model="formData.message" rows="4" required placeholder="Tell us about your legal needs..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"></textarea>
                </div>

                <div class="bg-slate-50 p-4 rounded-xl flex items-start gap-3">
                  <UIcon name="i-lucide-info" class="size-5 text-slate-400 shrink-0 mt-0.5" />
                  <p class="text-xs text-slate-500 italic">This form will open your default email application with the message ready to send.</p>
                </div>

                <UButton type="submit" block size="xl" :disabled="formStatus === 'sending'" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all">
                  <span v-if="formStatus === 'sending'">Opening Mail App...</span>
                  <span v-else-if="formStatus === 'success'">Message Ready</span>
                  <span v-else>Send Legal Inquiry</span>
                </UButton>

                <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-700 text-sm font-medium rounded-xl border border-emerald-100 text-center">
                  Your email application should have opened. If not, contact us at info@advocateslaw.com
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white border-t border-slate-100">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">FAQ</h2>
            <h3 class="text-4xl font-extrabold text-slate-900">Common Questions</h3>
          </div>
          
          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl p-2 border border-transparent open:border-slate-200 open:bg-white transition-all duration-300">
              <summary class="flex items-center justify-between p-4 font-bold text-lg text-slate-800 cursor-pointer list-none">
                Do I need an appointment?
                <UIcon name="i-lucide-plus" class="size-5 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="px-4 pb-4 text-slate-600 leading-relaxed">
                Yes, we highly recommend scheduling an appointment to ensure that the appropriate advocate is available to discuss your case in detail.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl p-2 border border-transparent open:border-slate-200 open:bg-white transition-all duration-300">
              <summary class="flex items-center justify-between p-4 font-bold text-lg text-slate-800 cursor-pointer list-none">
                What areas of law do you cover?
                <UIcon name="i-lucide-plus" class="size-5 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="px-4 pb-4 text-slate-600 leading-relaxed">
                We specialize in Civil Litigation, Corporate Law, Family Law, and Criminal Defense, among other specialized legal categories.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl p-2 border border-transparent open:border-slate-200 open:bg-white transition-all duration-300">
              <summary class="flex items-center justify-between p-4 font-bold text-lg text-slate-800 cursor-pointer list-none">
                Where is your office located?
                <UIcon name="i-lucide-plus" class="size-5 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="px-4 pb-4 text-slate-600 leading-relaxed">
                Our office is located at Office #01, Shah Kamal Rd, near the Secretariat choak in Gunj, Lahore.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/5">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-8">
              <div class="size-10 bg-blue-600 rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="text-white size-6" />
              </div>
              <span class="text-2xl font-bold text-white">{{ businessName }}</span>
            </div>
            <p class="text-lg max-w-md leading-relaxed text-slate-400">
              Providing modern legal solutions for complex challenges. Dedicated to excellence, integrity, and our clients' success in Lahore and beyond.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 uppercase tracking-widest text-sm">Quick Links</h4>
            <ul class="space-y-4 font-medium">
              <li><a href="#about" class="hover:text-white transition-colors">Firm Overview</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Expertise</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Office Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Chambers Location</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 uppercase tracking-widest text-sm">Contact Info</h4>
            <ul class="space-y-4 font-medium">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-500 shrink-0" />
                <span>{{ b?.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-500 shrink-0" />
                <span>{{ b?.phone }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 flex flex-col md:flex-row items-center justify-between gap-6 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="b?.link" target="_blank" class="hover:text-white">Google Maps</a>
            <span class="text-white/10">|</span>
            <span class="italic text-slate-500">Professional Legal Counsel</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 p-4 flex gap-4 z-50 shadow-[0_-8px_30px_rgb(0,0,0,0.12)] pb-[env(safe-area-inset-bottom,16px)]">
      <UButton :to="`tel:${formatPhone(b?.phone)}`" size="xl" class="grow bg-(--brand) text-white font-bold justify-center rounded-xl">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call Now
      </UButton>
      <UButton :href="directionsUrl" target="_blank" size="xl" variant="outline" class="grow border-slate-200 text-slate-700 font-bold justify-center rounded-xl">
        <UIcon name="i-lucide-map" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Custom shadow for premium feel */
.shadow-2xl {
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.15);
}

/* Smooth link focus */
a:focus-visible, button:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 4px;
}

/* Hide scrollbar for clean layout during mobile menu */
.overflow-hidden {
  overflow: hidden;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>

</template>
