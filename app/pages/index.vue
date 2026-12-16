<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { definePageMeta, useFetch, useSeoMeta, useHead, useSchemaOrg, defineLocalBusiness, defineWebSite, defineWebPage } from '#imports'

/**
 * PAGE CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => liveData.value || {})

// Helper: Clean strings and handle nulls/whitespace
const clean = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

// Helper: Safe array handling
const safeArr = <T,>(arr: unknown): T[] => Array.isArray(arr) ? arr as T[] : []

// Helper: Safe number conversion
const safeNum = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

/**
 * BRAND & STYLING
 * Law firm archetype: Trust, Authority, Tradition.
 * Palette: Deep Navy, Metallic Gold, Crisp White.
 */
const brandStyles = {
  '--brand': '#1e293b', // Slate 800 (Navy)
  '--brand-dark': '#0f172a', // Slate 900
  '--brand-soft': '#f1f5f9', // Slate 50
  '--brand-ink': '#854d0e', // Yellow 800 (Gold accent)
}

/**
 * SEO & METADATA
 */
const businessName = computed(() => clean(b.value?.title) || 'Al-Mustafa Law Associates')
const category = computed(() => clean(b.value?.category) || 'Law Firm')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Lahore')

useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city.value}`,
  description: `Professional legal services at Al-Mustafa Law Associates in Lahore. Highly responsive, honest, and knowledgeable representation for family cases and legal matters.`,
  ogTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  ogDescription: `Dedicated legal advocacy at Fane Road, Lahore. 5.0 rated legal experts specializing in family cases and professional consultations.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Structured Data
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: clean(b.value?.complete_address?.city),
      postalCode: clean(b.value?.complete_address?.postal_code),
      addressCountry: clean(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      latitude: safeNum(b.value?.latitude),
      longitude: safeNum(b.value?.longitude || b.value?.longtitude)
    },
    telephone: clean(b.value?.phone),
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: safeArr<string>(times)[0]?.split('–')[0]?.trim(),
      closes: safeArr<string>(times)[0]?.split('–')[1]?.trim()
    })),
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 10
    }
  })
])

/**
 * MANDATORY OG IMAGES
 */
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

/**
 * COMPONENT LOGIC
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  // Keyboard accessibility for mobile menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const closeMenu = () => { isMenuOpen.value = false }

// Reviews logic
const reviews = computed(() => {
  const all = [...safeArr(b.value?.user_reviews), ...safeArr(b.value?.user_reviews_extended)]
  const unique = Array.from(new Map(all.filter(r => r.review_id).map(r => [r.review_id, r])).values())
  return unique.filter(r => clean(r.text_original || r.Description)).slice(0, 6)
})

// Image assets
const heroImage = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=2000" // Professional Gavel/Law books
const officeImage = "https://images.unsplash.com/photo-1505664063603-23e48b074a30?auto=format&fit=crop&q=80&w=1200" // Traditional library/Office
const architectureImage = "https://images.unsplash.com/photo-1526948128573-703ee1aeb6fa?auto=format&fit=crop&q=80&w=1200" // Corporate professionalism

/**
 * CONTACT FORM STATE
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const emailRecipient = computed(() => safeArr(b.value?.emails)[0] || '')

const handleContact = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Enquiry: ${form.value.name}`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${emailRecipient.value || 'almustafalawassociates@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-amber-100 selection:text-amber-900" :style="brandStyles">
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg border border-slate-200">Skip to content</a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) flex items-center justify-center rounded-lg shadow-md">
            <UIcon name="i-lucide-scale" class="text-white size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-800">{{ businessName }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            color="white" 
            variant="solid" 
            class="bg-(--brand) text-white hover:bg-(--brand-dark) px-6 rounded-full"
          >
            Consult Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600" 
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl md:hidden">
          <div class="flex flex-col p-6 gap-4">
            <a href="#about" @click="closeMenu" class="text-lg font-medium py-2">About Us</a>
            <a href="#services" @click="closeMenu" class="text-lg font-medium py-2">Our Services</a>
            <a href="#reviews" @click="closeMenu" class="text-lg font-medium py-2">Client Reviews</a>
            <a href="#contact" @click="closeMenu" class="text-lg font-medium py-2">Contact</a>
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" class="bg-(--brand) text-white py-4 justify-center">Call: {{ b.phone }}</UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Law firm representation" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-slate-900/70 backdrop-blur-[2px]"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 relative z-10 w-full py-20">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 bg-white/10 backdrop-blur-md px-4 py-1.5 rounded-full border border-white/20 mb-6">
              <UIcon name="i-lucide-shield-check" class="text-amber-400 size-5" />
              <span class="text-white text-sm font-medium tracking-wide">Top-Rated Law Firm in Lahore</span>
            </div>
            
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold text-white mb-6 leading-[1.1] text-pretty">
              Committed to Justice & Legal Excellence
            </h1>
            
            <p class="text-lg md:text-xl text-slate-200 mb-10 leading-relaxed max-w-2xl text-pretty">
              Al-Mustafa Law Associates provides strategic legal representation for family matters, civil litigation, and criminal defense. Located at Fane Road, we are the dedicated advocates for clients across Pakistan.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                to="#contact" 
                size="xl" 
                class="bg-amber-600 hover:bg-amber-700 text-white px-10 py-4 rounded-lg font-bold shadow-lg"
              >
                Schedule Consultation
              </UButton>
              <UButton 
                v-if="b.phone" 
                :to="`tel:${b.phone}`" 
                size="xl" 
                variant="outline" 
                class="border-white text-white hover:bg-white hover:text-slate-900 px-10 py-4 rounded-lg font-bold"
              >
                {{ b.phone }}
              </UButton>
            </div>

            <div class="mt-12 flex items-center gap-6">
              <div class="flex flex-col">
                <span class="text-white text-2xl font-bold">5.0</span>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-slate-400 text-xs mt-1 uppercase tracking-widest">Google Rating</span>
              </div>
              <div class="h-10 w-px bg-white/20"></div>
              <div class="text-white">
                <span class="block text-2xl font-bold">100%</span>
                <span class="text-slate-400 text-xs uppercase tracking-widest">Client Satisfaction</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-200 py-10">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) mb-2 mx-auto" />
              <span class="block font-bold text-slate-800">Fane Road</span>
              <span class="text-xs text-slate-500 uppercase tracking-tighter">Legal Hub, Lahore</span>
            </div>
            <div class="text-center">
              <UIcon name="i-lucide-message-square" class="size-6 text-(--brand-ink) mb-2 mx-auto" />
              <span class="block font-bold text-slate-800">Responsive</span>
              <span class="text-xs text-slate-500 uppercase tracking-tighter">Fast Consultation</span>
            </div>
            <div class="text-center">
              <UIcon name="i-lucide-award" class="size-6 text-(--brand-ink) mb-2 mx-auto" />
              <span class="block font-bold text-slate-800">Sir Amir Waqas</span>
              <span class="text-xs text-slate-500 uppercase tracking-tighter">Lead Counsel</span>
            </div>
            <div class="text-center">
              <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink) mb-2 mx-auto" />
              <span class="block font-bold text-slate-800" v-if="mounted && todayDay && b.open_hours?.[todayDay]">
                {{ b.open_hours[todayDay][0] }}
              </span>
              <span class="block font-bold text-slate-800" v-else>Open Mon-Sat</span>
              <span class="text-xs text-slate-500 uppercase tracking-tighter">Today's Hours</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <img 
                :src="officeImage" 
                alt="Law firm interior" 
                class="rounded-2xl shadow-2xl w-full h-[500px] object-cover"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute -bottom-8 -right-8 bg-(--brand) p-8 rounded-2xl shadow-xl hidden md:block">
                <UIcon name="i-lucide-quote" class="size-10 text-amber-400 mb-4" />
                <p class="text-white italic text-lg leading-relaxed max-w-[300px]">
                  "Honest, knowledgeable and responsive legal care."
                </p>
              </div>
            </div>
            <div>
              <span class="text-(--brand-ink) font-bold tracking-widest uppercase text-sm mb-4 block">Our Identity</span>
              <h2 class="text-4xl md:text-5xl font-bold text-slate-900 mb-8 leading-tight">Integrity in Every Case. Advocacy in Every Action.</h2>
              <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
                <p>
                  Al-Mustafa Law Associates stands as a pillar of legal integrity in Lahore. We understand that legal battles are often stressful and complex. That is why our team, led by seasoned professionals like Sir Amir Waqas, focuses on providing clear, timely, and honest advice to every client.
                </p>
                <p>
                  Specializing in family law and civil litigation, we have built our reputation on achieving favorable outcomes through meticulous preparation and a deep understanding of Pakistan's legal framework. Whether you are navigating a difficult family case or seeking business legal advice, we stand by you with confidence.
                </p>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-emerald-600 size-6 shrink-0" />
                    <span class="font-medium text-slate-800">Expert Family Law</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-emerald-600 size-6 shrink-0" />
                    <span class="font-medium text-slate-800">Honest Representation</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-emerald-600 size-6 shrink-0" />
                    <span class="font-medium text-slate-800">Civil & Criminal Defense</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="text-emerald-600 size-6 shrink-0" />
                    <span class="font-medium text-slate-800">Transparent Fees</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-20">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-6">Our Areas of Practice</h2>
            <p class="text-slate-400 text-lg max-w-2xl mx-auto">Providing specialized legal services to protect your rights, your family, and your future.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Family Law -->
            <div class="bg-white/5 border border-white/10 p-10 rounded-2xl hover:bg-white/10 transition-colors group">
              <div class="size-16 bg-amber-500/20 rounded-xl flex items-center justify-center mb-8 group-hover:bg-amber-500 transition-colors">
                <UIcon name="i-lucide-users" class="size-8 text-amber-500 group-hover:text-white" />
              </div>
              <h3 class="text-2xl font-bold text-white mb-4">Family Law</h3>
              <p class="text-slate-400 leading-relaxed mb-6">Expert handling of family cases with caution and sensitivity. We specialize in matrimonial disputes, custody, and inheritance matters.</p>
              <div class="flex flex-wrap gap-2">
                <UBadge color="white" variant="soft" size="xs">Matrimonial</UBadge>
                <UBadge color="white" variant="soft" size="xs">Custody</UBadge>
              </div>
            </div>

            <!-- Civil Litigation -->
            <div class="bg-white/5 border border-white/10 p-10 rounded-2xl hover:bg-white/10 transition-colors group">
              <div class="size-16 bg-blue-500/20 rounded-xl flex items-center justify-center mb-8 group-hover:bg-blue-500 transition-colors">
                <UIcon name="i-lucide-file-text" class="size-8 text-blue-500 group-hover:text-white" />
              </div>
              <h3 class="text-2xl font-bold text-white mb-4">Civil Litigation</h3>
              <p class="text-slate-400 leading-relaxed mb-6">Strategic advocacy for property disputes, contract breaches, and civil claims. We focus on protecting your assets and legal interests.</p>
              <div class="flex flex-wrap gap-2">
                <UBadge color="white" variant="soft" size="xs">Property</UBadge>
                <UBadge color="white" variant="soft" size="xs">Contracts</UBadge>
              </div>
            </div>

            <!-- Legal Consultations -->
            <div class="bg-white/5 border border-white/10 p-10 rounded-2xl hover:bg-white/10 transition-colors group">
              <div class="size-16 bg-emerald-500/20 rounded-xl flex items-center justify-center mb-8 group-hover:bg-emerald-500 transition-colors">
                <UIcon name="i-lucide-gavel" class="size-8 text-emerald-500 group-hover:text-white" />
              </div>
              <h3 class="text-2xl font-bold text-white mb-4">Strategic Consultation</h3>
              <p class="text-slate-400 leading-relaxed mb-6">Professional advice on compliance, document verification, and proactive legal risk management for individuals and small businesses.</p>
              <div class="flex flex-wrap gap-2">
                <UBadge color="white" variant="soft" size="xs">Compliance</UBadge>
                <UBadge color="white" variant="soft" size="xs">Risk Mgmt</UBadge>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials Section -->
      <section id="reviews" class="py-24 scroll-mt-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-8">
            <div class="max-w-2xl">
              <span class="text-(--brand-ink) font-bold tracking-widest uppercase text-sm mb-4 block">Client Testimonials</span>
              <h2 class="text-4xl font-bold text-slate-900 mb-4">Trusted by the People of Lahore</h2>
              <p class="text-slate-600 text-lg">Our clients consistently praise our responsiveness and integrity during difficult legal proceedings.</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 px-6 py-4 rounded-2xl border border-slate-100">
              <div class="text-center border-r border-slate-200 pr-4">
                <span class="block text-3xl font-bold text-slate-900">5.0</span>
                <span class="text-xs text-slate-400 font-bold uppercase tracking-widest">Average</span>
              </div>
              <div class="pl-2">
                <div class="flex text-amber-500 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm text-slate-500 font-medium">{{ b.review_count || 10 }} Verified Reviews</span>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-slate-50 p-8 rounded-2xl border border-slate-100 hover:shadow-xl transition-all flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-white shadow-md" />
                <div>
                  <span class="block font-bold text-slate-800">{{ review.Name || 'Client' }}</span>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 leading-relaxed italic line-clamp-6 mb-6 grow text-sm">
                "{{ review.text_original || review.Description }}"
              </p>
              <div class="pt-6 border-t border-slate-200 text-xs text-slate-400 flex justify-between items-center">
                <span>Google Verified Review</span>
                <span>{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : 'Recent' }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us CTA -->
      <section class="py-20 bg-(--brand) relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <img :src="architectureImage" alt="Abstract justice" class="w-full h-full object-cover" loading="lazy" />
        </div>
        <div class="max-w-7xl mx-auto px-4 relative z-10 text-center">
          <h2 class="text-4xl md:text-5xl font-bold text-white mb-8">Need Reliable Legal Support?</h2>
          <p class="text-xl text-slate-300 mb-12 max-w-2xl mx-auto">Contact Sir Amir Waqas today for a comprehensive legal consultation. We are here to simplify your legal journey.</p>
          <div class="flex flex-col sm:flex-row gap-6 justify-center">
            <UButton size="xl" to="#contact" class="bg-amber-600 hover:bg-amber-700 text-white font-bold px-12 py-5 rounded-full">Book Your Consultation</UButton>
            <UButton v-if="b.phone" size="xl" :to="`tel:${b.phone}`" variant="ghost" class="text-white hover:bg-white/10 font-bold px-12 py-5 rounded-full">Call Now: {{ b.phone }}</UButton>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Details -->
            <div>
              <h2 class="text-4xl font-bold text-slate-900 mb-10">Visit Our Office</h2>
              <div class="space-y-8 mb-12">
                <div class="flex gap-6 items-start">
                  <div class="size-12 bg-white rounded-xl shadow-md flex items-center justify-center shrink-0 border border-slate-100">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand-ink) size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-lg mb-1">Our Address</h3>
                    <p class="text-slate-600 leading-relaxed">{{ b.address || '13 Fane Rd, Mozang Chungi, Lahore, Pakistan' }}</p>
                    <a 
                      v-if="b.link" 
                      :href="b.link" 
                      target="_blank" 
                      rel="noopener noreferrer" 
                      class="text-(--brand-ink) font-bold text-sm mt-2 inline-flex items-center gap-1 hover:underline"
                    >
                      Open in Google Maps <UIcon name="i-lucide-external-link" class="size-4" />
                    </a>
                  </div>
                </div>
                <div class="flex gap-6 items-start">
                  <div class="size-12 bg-white rounded-xl shadow-md flex items-center justify-center shrink-0 border border-slate-100">
                    <UIcon name="i-lucide-phone" class="text-(--brand-ink) size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-lg mb-1">Call Us</h3>
                    <p class="text-slate-600 text-lg font-medium">{{ b.phone || '+92 318 0149781' }}</p>
                    <p class="text-xs text-slate-400 mt-1 uppercase">Available during working hours</p>
                  </div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
                <h3 class="font-bold text-slate-900 text-xl mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5" /> 
                  Consultation Hours
                </h3>
                <div class="space-y-3">
                  <div 
                    v-for="(times, day) in b.open_hours" 
                    :key="day" 
                    class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                    :class="{ 'bg-amber-50 rounded px-2 -mx-2 font-bold': todayDay === day }"
                  >
                    <span class="text-slate-600">{{ day }}</span>
                    <span class="text-slate-800">{{ safeArr(times)[0] || 'Closed' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map View -->
            <div class="rounded-2xl overflow-hidden shadow-2xl h-[400px] lg:h-auto border-8 border-white bg-slate-200 relative">
              <iframe
                v-if="safeNum(b.latitude) && safeNum(b.longitude || b.longtitude)"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACED_WITH_STATIC_EMBED&q=${b.latitude},${b.longitude || b.longtitude}`"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="absolute inset-0"
              ></iframe>
              <div v-else class="flex flex-col items-center justify-center h-full p-12 text-center bg-slate-100">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                <p class="text-slate-500 font-medium">Map view currently unavailable.</p>
                <a 
                  v-if="b.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="mt-4 px-6 py-2 bg-slate-800 text-white rounded-lg text-sm"
                >
                  View on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4">
          <div class="bg-white rounded-3xl shadow-2xl overflow-hidden border border-slate-100">
            <div class="bg-(--brand) py-10 px-8 text-center text-white">
              <h2 class="text-3xl font-bold mb-2">Request an Appointment</h2>
              <p class="text-slate-300">Briefly explain your legal situation and we will get back to you shortly.</p>
            </div>
            <div class="p-8 lg:p-12">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <input type="text" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off" />
                
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700 uppercase tracking-wide">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                      placeholder="Enter your name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700 uppercase tracking-wide">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                      placeholder="your@email.com"
                    />
                  </div>
                </div>
                
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700 uppercase tracking-wide">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                    placeholder="+92 000 0000000"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700 uppercase tracking-wide">How can we help? *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="5" 
                    maxlength="2000"
                    class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                    placeholder="Brief description of legal issue..."
                  ></textarea>
                </div>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    class="bg-(--brand) text-white font-bold py-5 rounded-xl hover:bg-(--brand-dark) shadow-lg"
                    :loading="formStatus === 'sending'"
                  >
                    Send Request via Email
                  </UButton>
                  <p class="text-xs text-center text-slate-400 mt-4">This form opens your email app with your message ready to send.</p>
                </div>
              </form>

              <!-- Success Feedback -->
              <div v-else class="text-center py-12 animate-in fade-in zoom-in duration-500">
                <div class="size-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-12" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900 mb-4">Email Application Ready</h3>
                <p class="text-slate-600 max-w-sm mx-auto mb-8">Your local email app should have opened. Please send the prepared email to proceed.</p>
                <UButton variant="outline" class="text-(--brand) border-(--brand)" @click="formStatus = 'idle'">Send Another Message</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-3xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-600">Common questions about our legal consultations and procedures.</p>
          </div>
          
          <div class="space-y-4">
            <UAccordion
              :items="[
                { label: 'How can I schedule a consultation?', content: 'You can schedule a consultation by calling us directly at +92 318 0149781 or by visiting our office at Fane Road, Lahore during working hours.' },
                { label: 'What legal areas do you specialize in?', content: 'We specialize in family law, civil litigation, and criminal defense matters. We are particularly known for our expertise in handling complex family disputes.' },
                { label: 'Are you available for urgent legal assistance?', content: 'Yes, we are known for our responsiveness. Our office is open from 8 AM to 9:30/10 PM, Monday through Saturday, to assist with timely legal matters.' },
                { label: 'Do you handle property and contract disputes?', content: 'Yes, our team handles civil litigation including property inheritance disputes, contract breaches, and document verification services.' }
              ]"
              class="bg-white border border-slate-200 rounded-xl"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-scale" class="text-amber-400 size-6" />
              <span class="font-bold text-xl">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 leading-relaxed text-sm mb-6">
              Expert legal advocates on Fane Road, Lahore. Dedicated to protecting your rights with integrity and honesty.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-amber-500">Navigation</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Legal Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-amber-500">Contact Details</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-slate-500" />
                <span>13 Fane Rd, Lahore, 54000, Pakistan</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-slate-500" />
                <span>+92 318 0149781</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-globe" class="size-4 shrink-0 text-slate-500" />
                <span>Law Firm in Lahore</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-amber-500">Working Days</h4>
            <ul class="space-y-2 text-slate-400 text-xs uppercase font-medium">
              <li class="flex justify-between border-b border-white/5 pb-2"><span>Mon - Sat</span> <span>8:00 AM - 9:30 PM</span></li>
              <li class="flex justify-between text-slate-600"><span>Sunday</span> <span>Closed</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-xs">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-6">
             <a v-if="b.link" :href="b.link" target="_blank" class="text-slate-500 hover:text-white text-xs">View Business Profile</a>
             <a href="#" class="text-slate-500 hover:text-white text-xs">Privacy Statement</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-200 z-50 px-4 py-3 flex gap-3 shadow-[0_-8px_30px_rgba(0,0,0,0.08)] pb-[env(safe-area-inset-bottom,12px)]">
      <UButton 
        v-if="b.phone" 
        :to="`tel:${b.phone}`" 
        class="grow bg-(--brand) text-white font-bold h-12 flex justify-center items-center rounded-xl"
      >
        <UIcon name="i-lucide-phone" class="mr-2 size-5" /> Call Now
      </UButton>
      <UButton 
        v-if="b.link" 
        :to="b.link" 
        variant="outline" 
        class="grow border-slate-200 text-slate-800 font-bold h-12 flex justify-center items-center rounded-xl shadow-xs"
      >
        <UIcon name="i-lucide-map-pin" class="mr-2 size-5" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: v-bind('brandStyles["--brand"]');
  --brand-dark: v-bind('brandStyles["--brand-dark"]');
  --brand-soft: v-bind('brandStyles["--brand-soft"]');
  --brand-ink: v-bind('brandStyles["--brand-ink"]');
}

.text-pretty {
  text-wrap: pretty;
}

.text-balance {
  text-wrap: balance;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
</template>
