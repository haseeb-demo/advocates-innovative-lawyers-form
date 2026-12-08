<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * ARCHETYPE: Legal Service / Law Firm
 * BRAND DIRECTION: Professional, Authoritative, Trustworthy.
 * PALETTE: Deep Navy (#1e3a8a), Gold Accents (#b45309), Clean Slate.
 */

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value)

// Helper: Clean strings for display
const clean = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

// Helper: Format Phone for tel: link
const formatTel = (phone: string | undefined) => {
  if (!phone) return ''
  return `tel:${phone.replace(/\s+/g, '')}`
}

// SEO & Metadata
const businessName = computed(() => clean(b.value?.title) || 'Advocates Innovative Law Firm')
const city = computed(() => clean(b.value?.complete_address?.city))
const category = computed(() => clean(b.value?.category) || 'Law Firm')
const phone = computed(() => clean(b.value?.phone))
const email = computed(() => b.value?.emails?.[0] || '')

const metaTitle = computed(() => {
  if (city.value) return `${businessName.value} | ${category.value} in ${city.value}`
  return `${businessName.value} | ${category.value}`
})

const metaDescription = computed(() => {
  const loc = city.value ? ` based in ${city.value}` : ''
  return `Expert legal representation with ${businessName.value}. Providing professional ${category.value.toLowerCase()} services${loc}. Contact us at ${phone.value || 'our office'} for legal advocacy.`
})

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription,
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude,
    } : undefined,
    telephone: phone.value,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: Array.isArray(times) ? times[0]?.split('–')[0] : undefined,
      closes: Array.isArray(times) ? times[0]?.split('–')[1] : undefined,
    })),
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Interaction & Lifecycle
const mounted = ref(false)
const today = ref('')
onMounted(() => {
  mounted.value = true
  today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

// Navigation & Sections Logic
const hasHours = computed(() => b.value?.open_hours && Object.keys(b.value.open_hours).length > 0)
const hasLocation = computed(() => !!(b.value?.latitude && (b.value?.longitude || b.value?.longtitude)))

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const submissionStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive<Record<string, string>>({})

const validateForm = () => {
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  return !Object.values(formErrors).some(e => e !== '')
}

const handleContactSubmit = () => {
  if (form.website) {
    submissionStatus.value = 'success'
    return
  }
  
  if (!validateForm()) return

  submissionStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${email.value}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  submissionStatus.value = 'success'
}

// Map Configuration
const googleMapsEmbedUrl = computed(() => {
  if (!hasLocation.value) return ''
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  return `https://www.google.com/maps?q=${lat},${lng}&hl=en&z=15&output=embed`
})

const directionsUrl = computed(() => {
  const addr = b.value?.address
  if (hasLocation.value) {
    const lat = b.value?.latitude
    const lng = b.value?.longitude || b.value?.longtitude
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return addr ? `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}` : '#'
})

// Icons
const icons = {
  phone: 'i-lucide-phone',
  map: 'i-lucide-map-pin',
  clock: 'i-lucide-clock',
  mail: 'i-lucide-mail',
  scale: 'i-lucide-scale',
  shield: 'i-lucide-shield-check',
  briefcase: 'i-lucide-briefcase',
  gavel: 'i-lucide-gavel',
  check: 'i-lucide-check-circle-2',
  chevron: 'i-lucide-chevron-right',
  menu: 'i-lucide-menu',
  close: 'i-lucide-x'
}

// Features/Services inferred from Law Firm context
const services = [
  { title: 'Civil Litigation', desc: 'Expert advocacy in civil disputes and courtroom proceedings.', icon: icons.gavel },
  { title: 'Corporate Law', desc: 'Comprehensive legal support for businesses and innovative startups.', icon: icons.briefcase },
  { title: 'Legal Consultation', desc: 'Strategic advice tailored to complex legal challenges.', icon: icons.shield },
  { title: 'Family Advocacy', desc: 'Compassionate representation for domestic and family matters.', icon: icons.scale }
]

const faqs = computed(() => {
  const items = [
    { q: `Where is ${businessName.value} located?`, a: `We are located at ${b.value?.address || 'our office in Lahore'}.` },
    { q: 'What are your working hours?', a: `Our office is open from 9:00 AM to 5:00 PM, Monday through Saturday. We are closed on Sundays.` },
    { q: 'How can I schedule a consultation?', a: `You can reach us via phone at ${phone.value || 'our listed number'} or send us an enquiry through our contact section.` }
  ]
  if (b.value?.complete_address?.borough) {
    items.push({ q: `Which area of Lahore do you serve?`, a: `We are primarily based in ${b.value.complete_address.borough}, serving clients across Lahore.` })
  }
  return items
})
</script>

<template>
  <div class="min-h-screen font-sans text-slate-900 bg-white selection:bg-blue-100" :style="{
    '--brand': '#1e3a8a',
    '--brand-dark': '#172554',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 md:h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <span class="text-xl md:text-2xl font-bold tracking-tight text-(--brand-ink)">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a v-if="hasHours" href="#hours" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton :to="formatTel(phone)" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 rounded-lg">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 hover:text-(--brand-ink) outline-hidden" 
          @click="toggleMenu"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? icons.close : icons.menu" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl md:hidden">
          <div class="flex flex-col p-6 gap-6">
            <a href="#about" @click="closeMenu" class="text-lg font-medium">About</a>
            <a href="#services" @click="closeMenu" class="text-lg font-medium">Services</a>
            <a v-if="hasHours" href="#hours" @click="closeMenu" class="text-lg font-medium">Hours</a>
            <a href="#contact" @click="closeMenu" class="text-lg font-medium">Contact</a>
            <UButton :to="formatTel(phone)" block color="primary" class="bg-(--brand) text-white py-4 text-lg">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-950 text-white">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            :alt="businessName"
            class="w-full h-full object-cover"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <img 
            v-else
            src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=2000" 
            alt="Law office background"
            class="w-full h-full object-cover"
            fetchpriority="high"
            decoding="async"
          />
          <div class="absolute inset-0 bg-linear-to-b from-slate-950/80 via-slate-950/60 to-slate-950"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 py-20 md:py-32 lg:py-44">
          <div class="max-w-3xl">
            <UBadge v-if="category" color="primary" variant="subtle" class="mb-6 px-3 py-1 text-sm bg-white/10 text-blue-200 border-none">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold tracking-tight mb-8 text-balance">
              {{ businessName }}
            </h1>
            <p class="text-xl md:text-2xl text-slate-300 mb-10 leading-relaxed text-pretty">
              Strategic advocacy and innovative legal solutions for Lahore's most complex challenges. Dedicated to professional excellence in every case.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="phone" :to="formatTel(phone)" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-10 py-4 rounded-xl shadow-lg">
                Consult an Advocate
              </UButton>
              <UButton v-if="hasLocation" :to="directionsUrl" target="_blank" variant="outline" size="xl" class="border-white/30 text-white hover:bg-white/10 px-10 py-4 rounded-xl backdrop-blur-sm">
                Visit Our Office
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 py-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex items-center gap-3">
              <UIcon :name="icons.shield" class="size-8 text-(--brand-ink) shrink-0" />
              <div>
                <span class="block font-bold text-lg">Trusted</span>
                <span class="text-sm text-slate-500">Legal Firm</span>
              </div>
            </div>
            <div v-if="city" class="flex items-center gap-3">
              <UIcon :name="icons.map" class="size-8 text-(--brand-ink) shrink-0" />
              <div>
                <span class="block font-bold text-lg">{{ city }}</span>
                <span class="text-sm text-slate-500">Primary Location</span>
              </div>
            </div>
            <div v-if="mounted && today && hasHours" class="flex items-center gap-3">
              <UIcon :name="icons.clock" class="size-8 text-(--brand-ink) shrink-0" />
              <div>
                <span class="block font-bold text-lg">Today</span>
                <span class="text-sm text-slate-500">{{ b?.open_hours?.[today]?.[0] || 'Closed' }}</span>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <UIcon :name="icons.check" class="size-8 text-(--brand-ink) shrink-0" />
              <div>
                <span class="block font-bold text-lg">Innovative</span>
                <span class="text-sm text-slate-500">Legal Approach</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl aspect-4/3">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  class="w-full h-full object-cover" 
                  loading="lazy" 
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <img 
                  v-else
                  src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=1200" 
                  class="w-full h-full object-cover" 
                  loading="lazy" 
                  decoding="async"
                />
                <div class="absolute inset-0 bg-linear-to-tr from-(--brand-ink)/40 to-transparent"></div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-blue-600 font-bold uppercase tracking-widest text-sm mb-4">Firm Overview</h2>
              <h3 class="text-3xl md:text-4xl font-extrabold mb-6 leading-tight">
                Innovative Advocacy for Modern Legal Challenges
              </h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  {{ businessName }} is a premier legal firm based in Lahore, Pakistan. We specialize in providing forward-thinking legal strategies that adapt to the evolving complexities of the legal landscape.
                </p>
                <p v-if="b?.complete_address?.borough">
                  Our presence in {{ b.complete_address.borough }} allows us to stay deeply connected to the pulse of the city, offering accessible and professional advocacy to individuals and businesses alike.
                </p>
                <p>
                  We believe in a client-centric approach, ensuring that every case is handled with the utmost integrity, precision, and dedication to achieving the best possible outcome.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-blue-600 font-bold uppercase tracking-widest text-sm mb-4">Areas of Expertise</h2>
            <p class="text-3xl md:text-4xl font-extrabold mb-6">Comprehensive Legal Services</p>
            <p class="text-lg text-slate-500">Delivering professional excellence across diverse legal categories with a focus on strategic results.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-all duration-300 group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="service.icon" class="size-7 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold mb-3">{{ service.title }}</h4>
              <p class="text-slate-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="py-16 md:py-24 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl md:text-5xl font-extrabold mb-8">Ready to Discuss Your Case?</h2>
          <p class="text-xl text-blue-100 mb-10 text-pretty">
            Contact us today for a professional legal consultation. Our team of advocates is ready to provide the guidance you need.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton v-if="phone" :to="formatTel(phone)" size="xl" class="bg-white text-(--brand-ink) hover:bg-blue-50 font-bold px-12 py-5 rounded-xl">
              Call {{ phone }}
            </UButton>
            <UButton href="#contact" size="xl" variant="outline" class="border-white/40 text-white hover:bg-white/10 px-12 py-5 rounded-xl">
              Send a Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & FAQ -->
      <section class="py-20 md:py-32">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Opening Hours -->
            <div v-if="hasHours" id="hours" class="scroll-mt-20">
              <h2 class="text-2xl font-extrabold mb-8 flex items-center gap-3">
                <UIcon :name="icons.clock" class="text-(--brand-ink)" />
                Office Hours
              </h2>
              <div class="bg-slate-50 rounded-2xl p-8">
                <ul class="space-y-4">
                  <li 
                    v-for="(times, day) in b?.open_hours" 
                    :key="day"
                    class="flex items-center justify-between py-2 border-b border-slate-200 last:border-0"
                    :class="{ 'text-(--brand-ink) font-bold': mounted && day === today }"
                  >
                    <span>{{ day }}</span>
                    <span class="text-slate-600" :class="{ 'text-(--brand-ink)': mounted && day === today }">
                      {{ Array.isArray(times) ? times[0] : 'Closed' }}
                    </span>
                  </li>
                </ul>
                <p class="mt-6 text-sm text-slate-500 italic">
                  * Note: Our office is located in {{ b?.timezone || 'Pakistan' }} time zone.
                </p>
              </div>
            </div>

            <!-- FAQ -->
            <div>
              <h2 class="text-2xl font-extrabold mb-8 flex items-center gap-3">
                <UIcon :name="icons.briefcase" class="text-(--brand-ink)" />
                Common Questions
              </h2>
              <div class="space-y-4">
                <details v-for="(faq, idx) in faqs" :key="idx" class="group bg-white border border-slate-200 rounded-xl overflow-hidden">
                  <summary class="flex items-center justify-between p-5 cursor-pointer font-bold list-none hover:bg-slate-50 transition-colors">
                    {{ faq.q }}
                    <UIcon :name="icons.chevron" class="size-5 transition-transform group-open:rotate-90" />
                  </summary>
                  <div class="p-5 pt-0 text-slate-600 border-t border-slate-100">
                    {{ faq.a }}
                  </div>
                </details>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map & Location -->
      <section v-if="hasLocation || b?.address" class="py-20 md:py-32 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-extrabold mb-4">Our Location</h2>
            <p class="text-lg text-slate-500 max-w-2xl mx-auto">
              {{ b?.address }}
            </p>
          </div>
          
          <div class="grid lg:grid-cols-12 gap-8 items-start">
            <div class="lg:col-span-8 h-96 lg:h-[500px] rounded-3xl overflow-hidden shadow-sm border border-slate-200 bg-slate-200">
              <iframe 
                v-if="googleMapsEmbedUrl"
                :src="googleMapsEmbedUrl" 
                class="w-full h-full border-0" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
            <div class="lg:col-span-4 bg-white p-8 rounded-3xl shadow-sm border border-slate-200">
              <h3 class="text-xl font-bold mb-6">Contact Details</h3>
              <div class="space-y-6">
                <div v-if="phone" class="flex gap-4">
                  <div class="size-10 bg-blue-50 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon :name="icons.phone" class="text-blue-600" />
                  </div>
                  <div>
                    <span class="block text-sm text-slate-500">Phone Number</span>
                    <a :href="formatTel(phone)" class="font-bold hover:text-blue-600">{{ phone }}</a>
                  </div>
                </div>
                <div v-if="b?.address" class="flex gap-4">
                  <div class="size-10 bg-blue-50 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon :name="icons.map" class="text-blue-600" />
                  </div>
                  <div>
                    <span class="block text-sm text-slate-500">Address</span>
                    <p class="font-bold">{{ b.address }}</p>
                  </div>
                </div>
              </div>
              <UButton :to="directionsUrl" target="_blank" block size="lg" class="mt-10 bg-slate-900 hover:bg-black text-white font-bold py-4 rounded-xl">
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-3xl md:text-5xl font-extrabold mb-8">Get in Touch</h2>
              <p class="text-xl text-slate-600 mb-12">
                Have a legal question? Please fill out the form or contact us directly. Our legal team will review your enquiry.
              </p>
              
              <div class="grid sm:grid-cols-2 gap-8">
                <div class="p-6 bg-slate-50 rounded-2xl">
                  <UIcon :name="icons.phone" class="size-8 text-(--brand-ink) mb-4" />
                  <h4 class="font-bold mb-1">Call Us</h4>
                  <a v-if="phone" :href="formatTel(phone)" class="text-slate-600 hover:text-(--brand-ink)">{{ phone }}</a>
                  <span v-else class="text-slate-400">Not available</span>
                </div>
                <div class="p-6 bg-slate-50 rounded-2xl">
                  <UIcon :name="icons.mail" class="size-8 text-(--brand-ink) mb-4" />
                  <h4 class="font-bold mb-1">Email Us</h4>
                  <a v-if="email" :href="'mailto:' + email" class="text-slate-600 hover:text-(--brand-ink) break-all">{{ email }}</a>
                  <span v-else class="text-slate-400">Direct enquiry via form</span>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-2xl border border-slate-100">
              <div v-if="submissionStatus === 'success'" class="text-center py-12" aria-live="polite">
                <UIcon :name="icons.check" class="size-16 text-green-500 mb-6" />
                <h3 class="text-2xl font-bold mb-4">Request Prepared</h3>
                <p class="text-slate-600 mb-8">
                  Your email application should have opened. If it did not, please contact us directly at {{ email || phone }}.
                </p>
                <UButton @click="submissionStatus = 'idle'" color="gray" variant="ghost">Send another message</UButton>
              </div>

              <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-bold mb-2">Full Name *</label>
                  <input 
                    id="name"
                    v-model="form.name" 
                    type="text" 
                    required 
                    maxlength="100"
                    placeholder="John Doe"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    :aria-invalid="!!formErrors.name"
                    aria-describedby="name-error"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-red-500 text-xs mt-1">{{ formErrors.name }}</p>
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div>
                    <label for="email" class="block text-sm font-bold mb-2">Email Address *</label>
                    <input 
                      id="email"
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      :aria-invalid="!!formErrors.email"
                      aria-describedby="email-error"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-red-500 text-xs mt-1">{{ formErrors.email }}</p>
                  </div>
                  <div>
                    <label for="tel" class="block text-sm font-bold mb-2">Phone (Optional)</label>
                    <input 
                      id="tel"
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="+92 000 0000000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold mb-2">Message *</label>
                  <textarea 
                    id="message"
                    v-model="form.message" 
                    required 
                    rows="5" 
                    maxlength="2000"
                    placeholder="How can we help you?"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    :aria-invalid="!!formErrors.message"
                    aria-describedby="message-error"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-red-500 text-xs mt-1">{{ formErrors.message }}</p>
                </div>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :loading="submissionStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg"
                  >
                    Open Email Application
                  </UButton>
                  <p class="text-xs text-slate-400 text-center mt-4">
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
    <footer class="bg-slate-950 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <h4 class="text-2xl font-bold mb-6 text-white">{{ businessName }}</h4>
            <p class="text-slate-400 leading-relaxed mb-6">
              Innovative legal advocacy in {{ city || 'Lahore' }}. Dedicated to strategic representation and professional excellence.
            </p>
          </div>
          <div>
            <h5 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Navigation</h5>
            <ul class="space-y-4 text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Legal Services</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Consultation</a></li>
              <li v-if="hasHours"><a href="#hours" class="hover:text-white transition-colors">Office Hours</a></li>
            </ul>
          </div>
          <div class="lg:col-span-2">
            <h5 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Contact Info</h5>
            <div class="grid sm:grid-cols-2 gap-8 text-slate-400">
              <div>
                <p class="font-bold text-white mb-2">Address</p>
                <p>{{ b?.address || 'Lahore, Pakistan' }}</p>
              </div>
              <div>
                <p class="font-bold text-white mb-2">Direct Contact</p>
                <p v-if="phone">T: {{ phone }}</p>
                <p v-if="email" class="break-all">E: {{ email }}</p>
              </div>
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-6 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span v-if="b?.plus_code">{{ b.plus_code }}</span>
            <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div v-if="phone || hasLocation" class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3 shadow-[0_-10px_30px_rgba(0,0,0,0.1)]">
      <UButton v-if="phone" :to="formatTel(phone)" block size="lg" class="flex-1 bg-(--brand) text-white font-bold h-12">
        <UIcon :name="icons.phone" class="mr-2" />
        Call
      </UButton>
      <UButton v-if="hasLocation" :to="directionsUrl" target="_blank" block size="lg" variant="outline" class="flex-1 border-(--brand) text-(--brand-ink) font-bold h-12">
        <UIcon :name="icons.map" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Layout Utilities */
.aspect-4\/3 {
  aspect-ratio: 4 / 3;
}
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Typography Enhancements */
.text-balance {
  text-wrap: balance;
}
.text-pretty {
  text-wrap: pretty;
}

/* Reduced Motion Support */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
