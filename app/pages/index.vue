<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useSeoMeta, 
  useHead, 
  useFetch, 
  useSchemaOrg, 
  defineLocalBusiness,
  defineWebPage,
  defineWebSite
} from '#imports'

/**
 * BRAND STYLING
 * Industry: Roofing & Construction
 * Direction: Professional, Durable, Trustworthy
 */
const brandStyles = {
  '--brand': '#0f172a', // Slate 900
  '--brand-dark': '#020617', // Slate 950
  '--brand-soft': '#f1f5f9', // Slate 100
  '--brand-ink': '#1e293b', // Slate 800
  '--brand-accent': '#e11d48' // Rose 600 (for high-contrast CTA)
}

definePageMeta({
  colorMode: 'light'
})

// --- DATA FETCHING & NORMALIZATION ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback for SSR or missing API
const staticData = {
  "longitude": -119.785108,
  "latitude": 36.7038165,
  "title": "Meraz Roofing Inc",
  "category": "Roofing contractor",
  "address": "2380 E Date Ave, Fresno, CA 93706",
  "phone": "(559) 275-0640",
  "review_count": 17,
  "review_rating": 4.1,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AL4_8WjxRw72StR0zGlrAhaTXz_PQUPIQoTZjIMy2Y0ngANafmJY6LK-CBKTHMtkcO6A3V1vl-gvz0Smx4h4NXdZNnrzEhcDx5p7uyhMJb4IIS8JRpqFt63ugyOz1heCvp6pbyyAzQn1XUcJBd8=w408-h389-k-no",
  "timezone": "America/Los_Angeles",
  "complete_address": {
    "street": "2380 E Date Ave",
    "city": "Fresno",
    "postal_code": "93706",
    "state": "California",
    "country": "US"
  },
  "open_hours": {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  }
}

const b = computed(() => live.value || staticData)

// Helpers
const clean = (v: any) => (typeof v === 'string' ? v.trim() : '')
const safeArr = (v: any) => (Array.isArray(v) ? v : [])
const formatPhone = (p: string) => clean(p).replace(/[^\d+]/g, '')

// --- SEO & METADATA ---

const businessTitle = computed(() => b.value?.title || 'Meraz Roofing Inc')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const category = computed(() => b.value?.category || 'Roofing Contractor')

useSeoMeta({
  title: `${businessTitle.value} | Professional ${category.value} in ${city.value}, CA`,
  description: `Reliable 24/7 roofing services in ${city.value}. Specialized in quality workmanship, fair pricing, and professional installations for homes and businesses.`,
  ogTitle: `${businessTitle.value} | Expert ${category.value} in ${city.value}`,
  ogDescription: `Need a roof? Meraz Roofing Inc provides fast, professional roofing solutions in ${city.value}. Available 24/7. Call (559) 275-0640 today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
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

useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: businessTitle.value }),
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    openingHoursSpecification: [
      { dayOfWeek: 'Monday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Tuesday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Wednesday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Thursday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Friday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Saturday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Sunday', opens: '00:00', closes: '23:59' }
    ],
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// --- UI STATE ---

const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  })
})

const toggleMenu = () => { isMobileMenuOpen.value = !isMobileMenuOpen.value }
const closeMenu = () => { isMobileMenuOpen.value = false }

// Reviews logic
const displayReviews = computed(() => {
  const all = [...safeArr(live.value?.user_reviews || []), ...safeArr(live.value?.user_reviews_extended || [])]
  const unique = Array.from(new Map(all.map(r => [r.review_id, r])).values())
  return unique.filter(r => r.Rating >= 4).slice(0, 6)
})

// Navigation
const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

// FAQ Data
const faqs = [
  { 
    q: 'What are your operating hours?', 
    a: 'Meraz Roofing Inc is open 24 hours a day, 7 days a week, ensuring we are always available for your roofing emergencies and project needs.' 
  },
  { 
    q: 'Where is Meraz Roofing located?', 
    a: `We are located at ${b.value?.address || '2380 E Date Ave, Fresno, CA'}. We proudly serve Fresno and the surrounding communities.` 
  },
  { 
    q: 'Do you offer emergency roofing repairs?', 
    a: 'Yes, our 24/7 availability means we can respond quickly to storm damage, leaks, or any other urgent roofing issues.' 
  },
  { 
    q: 'What type of roofing projects do you handle?', 
    a: 'We specialize as a professional roofing contractor for both residential and commercial projects, focusing on quality workmanship and fair pricing.' 
  }
]
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh font-sans text-gray-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-gray-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ businessTitle }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton 
            :to="`tel:${formatPhone(b?.phone || '')}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2 rounded-lg transition-all"
            icon="i-lucide-phone"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMenu" 
          class="md:hidden p-2 text-gray-600 hover:text-(--brand-ink)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-18 left-0 right-0 bg-white border-b border-gray-100 shadow-lg px-4 py-6 space-y-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="closeMenu" class="block text-lg font-medium text-gray-900 border-b border-gray-50 pb-2">
            {{ link.label }}
          </a>
          <UButton 
            block 
            :to="`tel:${formatPhone(b?.phone || '')}`" 
            class="bg-(--brand) text-white py-4 rounded-xl text-lg font-semibold"
          >
            Call (559) 275-0640
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden pt-16 pb-24 md:pt-32 md:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center gap-12 lg:gap-20">
          <div class="flex-1 text-center md:text-left space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-xs font-bold uppercase tracking-wider">
              <span class="flex size-2 rounded-full bg-(--brand-accent) animate-pulse"></span>
              Open 24/7 in {{ city }}
            </div>
            <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-gray-900 text-balance leading-[1.1]">
              Reliable Roofing Solutions Built to Last
            </h1>
            <p class="text-lg md:text-xl text-gray-600 text-pretty max-w-2xl mx-auto md:mx-0 leading-relaxed">
              Expert installations, rapid repairs, and professional maintenance. Meraz Roofing Inc brings quality workmanship and fair pricing to every Fresno home and business.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center md:justify-start gap-4 pt-4">
              <UButton 
                :to="`tel:${formatPhone(b?.phone || '')}`" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl font-bold shadow-lg shadow-blue-900/10 transition-transform active:scale-95 w-full sm:w-auto"
                icon="i-lucide-phone"
              >
                Request Free Quote
              </UButton>
              <UButton 
                variant="ghost" 
                to="#services" 
                size="xl" 
                class="text-gray-900 hover:bg-gray-50 px-8 py-4 rounded-xl font-semibold w-full sm:w-auto"
              >
                Our Services
              </UButton>
            </div>
            <div class="flex items-center justify-center md:justify-start gap-6 pt-8 border-t border-gray-100">
              <div class="text-center md:text-left">
                <div class="text-2xl font-bold text-gray-900">{{ b?.review_rating }}/5</div>
                <div class="text-sm text-gray-500">Google Rating</div>
              </div>
              <div class="text-center md:text-left">
                <div class="text-2xl font-bold text-gray-900">{{ b?.review_count }}+</div>
                <div class="text-sm text-gray-500">Happy Clients</div>
              </div>
            </div>
          </div>
          
          <div class="flex-1 w-full relative">
            <div class="aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl bg-gray-100 group">
              <img 
                v-if="b?.thumbnail" 
                :src="b.thumbnail" 
                :alt="`Roofing work by ${businessTitle}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              >
              <!-- Stock fallback if needed -->
              <img 
                v-else 
                src="https://images.unsplash.com/photo-1635424710928-0544e8512efe?auto=format&fit=crop&q=80&w=1200" 
                alt="Professional roofing installation"
                class="w-full h-full object-cover"
                loading="eager"
              >
              <div class="absolute inset-0 bg-linear-to-t from-black/40 to-transparent"></div>
              <div class="absolute bottom-6 left-6 right-6">
                <div class="bg-white/90 backdrop-blur-sm p-4 rounded-xl flex items-center gap-4 border border-white/20">
                  <UIcon name="i-lucide-award" class="size-8 text-(--brand-accent) shrink-0" />
                  <p class="text-sm font-semibold text-gray-900">
                    "Jorge takes good care of me, my family and friends. Honesty is first."
                    <span class="block text-xs font-normal text-gray-500 mt-1">— George Fitzhenry</span>
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK INFO -->
      <section id="about" class="py-12 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="bg-white p-6 rounded-2xl border border-gray-100 flex items-center gap-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
              </div>
              <div>
                <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Availability</p>
                <p class="text-sm font-bold text-gray-900">Always Open 24/7</p>
              </div>
            </div>
            <div class="bg-white p-6 rounded-2xl border border-gray-100 flex items-center gap-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
              </div>
              <div>
                <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Service Area</p>
                <p class="text-sm font-bold text-gray-900">{{ city }}, CA & Surrounding</p>
              </div>
            </div>
            <div class="bg-white p-6 rounded-2xl border border-gray-100 flex items-center gap-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand-ink)" />
              </div>
              <div>
                <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Quality</p>
                <p class="text-sm font-bold text-gray-900">Professional Workmanship</p>
              </div>
            </div>
            <div class="bg-white p-6 rounded-2xl border border-gray-100 flex items-center gap-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-accessibility" class="size-6 text-(--brand-ink)" />
              </div>
              <div>
                <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Access</p>
                <p class="text-sm font-bold text-gray-900">Accessible Parking Available</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl md:text-5xl font-extrabold tracking-tight text-gray-900">Comprehensive Roofing Services</h2>
            <p class="text-lg text-gray-600">From small leaks to complete roof replacements, our team delivers efficient and effective results.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-white border border-gray-100 shadow-xs hover:shadow-md transition-shadow space-y-6">
              <div class="size-14 rounded-2xl bg-blue-50 flex items-center justify-center">
                <UIcon name="i-lucide-home" class="size-8 text-blue-600" />
              </div>
              <h3 class="text-2xl font-bold text-gray-900">Residential Roofing</h3>
              <p class="text-gray-600 leading-relaxed">Dedicated roof installations and repairs for homeowners. We handle shingles, tiles, and flat roofs with attention to detail and long-term durability.</p>
              <ul class="space-y-3 text-sm text-gray-600">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-accent)" /> Shingle Replacement</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-accent)" /> Leak Investigations</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-accent)" /> Storm Damage Repair</li>
              </ul>
            </div>

            <div class="p-8 rounded-3xl bg-(--brand) text-white shadow-xl space-y-6 relative overflow-hidden">
              <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center">
                <UIcon name="i-lucide-building-2" class="size-8 text-white" />
              </div>
              <h3 class="text-2xl font-bold">Commercial Projects</h3>
              <p class="text-blue-100 leading-relaxed">Efficient roofing solutions for business owners and real estate investors. We understand that time is money, providing rapid turnaround without sacrificing quality.</p>
              <ul class="space-y-3 text-sm text-blue-100/80">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Commercial Roof Coatings</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Investor-Focus Efficiency</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4" /> Large-Scale Replacements</li>
              </ul>
              <div class="absolute -right-12 -bottom-12 size-48 bg-white/5 rounded-full blur-3xl"></div>
            </div>

            <div class="p-8 rounded-3xl bg-white border border-gray-100 shadow-xs hover:shadow-md transition-shadow space-y-6">
              <div class="size-14 rounded-2xl bg-amber-50 flex items-center justify-center">
                <UIcon name="i-lucide-zap" class="size-8 text-amber-600" />
              </div>
              <h3 class="text-2xl font-bold text-gray-900">24/7 Emergency Help</h3>
              <p class="text-gray-600 leading-relaxed">Roofing disasters don't wait for business hours. Our emergency response team is available around the clock to secure your property from the elements.</p>
              <ul class="space-y-3 text-sm text-gray-600">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-accent)" /> Tarping & Securing</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-accent)" /> Urgent Leak Control</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-accent)" /> Post-Storm Evaluations</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col lg:flex-row gap-16 items-center">
          <div class="flex-1 space-y-8">
            <h2 class="text-3xl md:text-5xl font-extrabold tracking-tight text-gray-900">The Fresno Roofing Difference</h2>
            <div class="space-y-6">
              <div class="flex gap-4">
                <div class="size-8 rounded-full bg-(--brand) text-white flex items-center justify-center shrink-0 font-bold">1</div>
                <div>
                  <h4 class="text-lg font-bold text-gray-900">Fast & Reliable Response</h4>
                  <p class="text-gray-600">Customers frequently mention our speed and reliability in getting the job done when it matters most.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="size-8 rounded-full bg-(--brand) text-white flex items-center justify-center shrink-0 font-bold">2</div>
                <div>
                  <h4 class="text-lg font-bold text-gray-900">Reasonable & Fair Pricing</h4>
                  <p class="text-gray-600">Reviewers highlight that our pricing is highly competitive and reasonable for the quality of work provided.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="size-8 rounded-full bg-(--brand) text-white flex items-center justify-center shrink-0 font-bold">3</div>
                <div>
                  <h4 class="text-lg font-bold text-gray-900">Investor-Approved Efficiency</h4>
                  <p class="text-gray-600">Trusted by real estate investors for effective project management and quick completion times.</p>
                </div>
              </div>
            </div>
          </div>
          <div class="flex-1 grid grid-cols-2 gap-4">
            <img src="https://images.unsplash.com/photo-1628412427852-0693b0fdfe9e?auto=format&fit=crop&q=80&w=400&h=500" alt="Roofing work" class="rounded-2xl shadow-md mt-8" loading="lazy">
            <img src="https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=400&h=500" alt="New roof" class="rounded-2xl shadow-md" loading="lazy">
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl md:text-5xl font-extrabold tracking-tight text-gray-900">Trusted by the Community</h2>
              <p class="text-lg text-gray-600">What our customers say about our work and reliability.</p>
            </div>
            <div class="bg-white p-4 rounded-2xl border border-gray-100 flex items-center gap-6 shadow-xs">
              <div class="text-center">
                <div class="text-3xl font-bold text-gray-900">{{ b?.review_rating }}</div>
                <div class="flex text-amber-400 text-sm">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.round(b?.review_rating || 0) ? 'fill-amber-400' : 'text-gray-200'" />
                </div>
              </div>
              <div class="h-10 w-px bg-gray-100"></div>
              <div class="text-sm font-medium text-gray-500">Based on {{ b?.review_count }} Google Reviews</div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in displayReviews" 
              :key="review.review_id"
              class="p-8 rounded-3xl bg-white border border-gray-100 shadow-xs flex flex-col gap-6"
            >
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <h4 class="font-bold text-gray-900">{{ review.Name }}</h4>
                  <div class="flex text-amber-400 text-xs">
                    <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= review.Rating ? 'fill-amber-400' : 'text-gray-200'" />
                  </div>
                </div>
              </div>
              <blockquote class="text-gray-600 text-pretty italic grow">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <time class="text-xs font-bold text-gray-400 uppercase tracking-widest">{{ review.When }}</time>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS -->
      <section class="py-24 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl md:text-4xl font-extrabold tracking-tight text-gray-900 mb-12">24/7 Availability</h2>
          <div class="bg-white rounded-3xl shadow-xl overflow-hidden border border-gray-100">
            <div class="grid grid-cols-1 divide-y divide-gray-50">
              <div 
                v-for="(hours, day) in b?.open_hours" 
                :key="day"
                class="flex items-center justify-between p-6 px-8 transition-colors"
                :class="today === day ? 'bg-blue-50/50' : ''"
              >
                <span class="font-bold" :class="today === day ? 'text-(--brand-ink)' : 'text-gray-600'">
                  {{ day }}
                  <UBadge v-if="today === day" size="xs" class="ml-2 bg-(--brand) text-white border-0">Today</UBadge>
                </span>
                <span class="font-medium text-gray-900">
                  {{ Array.isArray(hours) ? hours[0] : 'Closed' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & CONTACT -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16">
            <div class="flex-1 space-y-10">
              <div class="space-y-4">
                <h2 class="text-3xl md:text-5xl font-extrabold tracking-tight text-gray-900">Visit Our Office</h2>
                <p class="text-lg text-gray-600">Based in Fresno, we are your local experts for all things roofing.</p>
              </div>

              <div class="space-y-6">
                <div class="flex gap-6">
                  <div class="size-14 rounded-2xl bg-gray-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-7 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-gray-900">Address</h4>
                    <p class="text-gray-600 text-lg leading-relaxed">{{ b?.address }}</p>
                    <a 
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" 
                      target="_blank" 
                      class="text-(--brand-ink) font-bold inline-flex items-center gap-1 hover:underline mt-2"
                    >
                      Get Directions <UIcon name="i-lucide-external-link" class="size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-14 rounded-2xl bg-gray-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-7 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="text-xl font-bold text-gray-900">Phone</h4>
                    <p class="text-gray-600 text-lg leading-relaxed">{{ b?.phone }}</p>
                    <p class="text-sm text-gray-400 mt-1">Available 24 hours for emergencies</p>
                  </div>
                </div>
              </div>

              <div class="p-8 rounded-3xl bg-gray-50 border border-gray-100">
                <h4 class="font-bold text-gray-900 mb-2">Service Hours</h4>
                <p class="text-gray-600">Monday – Sunday: Open 24 Hours</p>
                <div class="mt-6">
                  <UButton 
                    :to="`tel:${formatPhone(b?.phone || '')}`" 
                    class="bg-(--brand) text-white font-bold px-8 py-3 rounded-xl w-full sm:w-auto"
                  >
                    Call Now
                  </UButton>
                </div>
              </div>
            </div>

            <div class="flex-1 min-h-[450px] rounded-3xl overflow-hidden shadow-xl border border-gray-100 bg-gray-100 relative">
              <iframe
                v-if="b?.address"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${encodeURIComponent(b?.address)}`"
              ></iframe>
              <!-- Static map fallback link overlay for when API key is missing -->
              <a 
                :href="`https://www.google.com/maps/place/${encodeURIComponent(b?.address || '')}`" 
                target="_blank"
                class="absolute inset-0 flex flex-col items-center justify-center bg-gray-100/80 backdrop-blur-xs p-8 text-center"
              >
                <div class="size-16 rounded-full bg-white shadow-md flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map" class="size-8 text-(--brand-ink)" />
                </div>
                <p class="text-lg font-bold text-gray-900">View Map on Google</p>
                <p class="text-sm text-gray-500 mt-1">{{ b?.address }}</p>
                <UButton class="mt-4 bg-(--brand) text-white rounded-lg">Open Google Maps</UButton>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section class="py-24 bg-gray-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl md:text-4xl font-extrabold tracking-tight text-gray-900 text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details 
              v-for="(faq, i) in faqs" 
              :key="i"
              class="group bg-white rounded-2xl border border-gray-100 overflow-hidden [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between p-6 cursor-pointer select-none">
                <span class="text-lg font-bold text-gray-900">{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-gray-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- FINAL CTA -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-[3rem] p-8 md:p-16 text-center space-y-8 relative overflow-hidden shadow-2xl">
            <div class="relative z-10 space-y-4">
              <h2 class="text-4xl md:text-6xl font-extrabold tracking-tight text-white">Ready to Secure Your Roof?</h2>
              <p class="text-xl text-blue-100 max-w-2xl mx-auto">Call Fresno's reliable 24/7 roofing experts today for a fair quote and professional service.</p>
              <div class="pt-8">
                <UButton 
                  :to="`tel:${formatPhone(b?.phone || '')}`" 
                  size="xl" 
                  class="bg-white text-(--brand-ink) hover:bg-blue-50 px-12 py-5 rounded-2xl font-black text-xl transition-transform active:scale-95 shadow-xl"
                  icon="i-lucide-phone-call"
                >
                  Call (559) 275-0640
                </UButton>
              </div>
            </div>
            <div class="absolute -left-20 -top-20 size-80 bg-white/5 rounded-full blur-3xl"></div>
            <div class="absolute -right-20 -bottom-20 size-80 bg-white/5 rounded-full blur-3xl"></div>
          </div>
        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-gray-900 text-gray-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 border-b border-gray-800 pb-16">
          <div class="col-span-1 md:col-span-2 space-y-6">
            <div class="text-2xl font-bold text-white">{{ businessTitle }}</div>
            <p class="text-pretty max-w-sm">Fresno's premier 24/7 roofing contractor. Delivering professional workmanship, fair pricing, and reliable service since day one.</p>
            <div class="flex items-center gap-4">
              <a :href="b?.link" target="_blank" class="size-10 rounded-full bg-gray-800 flex items-center justify-center text-white hover:bg-blue-600 transition-colors" aria-label="Google Maps Profile">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Contact Info</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-500 shrink-0" />
                <span>{{ b?.phone }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-500 shrink-0" />
                <span>{{ b?.address }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-blue-500 shrink-0" />
                <span>Open 24/7 Everyday</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span class="inline-flex items-center gap-1"><UIcon name="i-lucide-shield" class="size-4" /> Professional Service</span>
            <span class="inline-flex items-center gap-1"><UIcon name="i-lucide-check-circle" class="size-4" /> Locally Owned</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-gray-100 shadow-[0_-8px_30px_rgb(0,0,0,0.08)] pb-[env(safe-area-inset-bottom)]">
      <div class="flex items-center p-3 gap-3">
        <UButton 
          :to="`tel:${formatPhone(b?.phone || '')}`" 
          class="flex-1 bg-(--brand) text-white py-4 rounded-xl font-bold flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </UButton>
        <UButton 
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" 
          target="_blank"
          variant="outline"
          class="flex-1 border-gray-200 text-gray-900 py-4 rounded-xl font-bold flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-navigation" class="size-5" />
          Directions
        </UButton>
      </div>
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

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 5px;
  border: 2px solid #f8fafc;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>

</template>
