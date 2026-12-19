<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * TECHNICAL REQUIREMENTS & DATA FETCHING
 * --------------------------------------
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with defensive defaults
const b = computed(() => live.value || {
  title: "Meraz Roofing Inc",
  category: "Roofing contractor",
  phone: "(559) 275-0640",
  address: "2380 E Date Ave, Fresno, CA 93706",
  review_rating: 4.1,
  review_count: 17,
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  complete_address: {
    street: "2380 E Date Ave",
    city: "Fresno",
    state: "California",
    postal_code: "93706",
    country: "US"
  },
  latitude: 36.7038165,
  longitude: -119.785108,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8WjxRw72StR0zGlrAhaTXz_PQUPIQoTZjIMy2Y0ngANafmJY6LK-CBKTHMtkcO6A3V1vl-gvz0Smx4h4NXdZNnrzEhcDx5p7uyhMJb4IIS8JRpqFt63ugyOz1heCvp6pbyyAzQn1XUcJBd8=w408-h389-k-no",
  user_reviews: []
})

/**
 * BRANDING & DESIGN TOKENS
 * ------------------------
 */
// Primary: Deep Protection Blue, Secondary: Slate Grey
const brandStyles = {
  '--brand': '#1e40af',      // Blue 800
  '--brand-dark': '#1e3a8a', // Blue 900
  '--brand-soft': '#eff6ff', // Blue 50
  '--brand-ink': '#1e40af'   // Blue 800
}

/**
 * HELPERS
 * -------
 */
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

const businessName = computed(() => cleanString(b.value?.title) || 'Meraz Roofing Inc')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const fullAddress = computed(() => cleanString(b.value?.address))

/**
 * SEO & SCHEMA
 * ------------
 */
const seoTitle = `${businessName.value} | Expert Roofing Contractor in ${city.value}`
const seoDescription = `Meraz Roofing Inc provides 24/7 professional roofing services in ${city.value}, CA. Reliable workmanship, fair pricing, and expert roof repairs and installations.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Declarations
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    telephone: phoneNumber.value,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude ?? b.value?.longtitude
    },
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }
    ],
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

/**
 * NAVIGATION & STATE
 * ------------------
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const navLinks = [
  { label: 'Home', to: '#home' },
  { label: 'Services', to: '#services' },
  { label: 'About', to: '#about' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

/**
 * CONTACT FORM LOGIC
 * ------------------
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

async function handleContactSubmit() {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  try {
    const subject = encodeURIComponent(`Enquiry from ${form.value.name} - Meraz Roofing Website`)
    const bodyText = `
Name: ${form.value.name}
Email: ${form.value.email}
Phone: ${form.value.phone || 'Not provided'}

Message:
${form.value.message}
    `.trim()
    
    const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@merazroofing.com'}?subject=${subject}&body=${encodeURIComponent(bodyText)}`
    
    window.location.href = mailtoUrl
    
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened. Please send the prepared message.'
  } catch (err) {
    formStatus.value = 'error'
    formFeedback.value = 'Failed to open email application. Please contact us directly.'
  }
}

/**
 * DERIVED DATA & COMPUTEDS
 * ------------------------
 */
const reviews = computed(() => {
  const all = safeArray<any>(b.value?.user_reviews)
  return all.filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

const services = [
  { title: 'Full Roof Installation', desc: 'Expert installation of asphalt shingle, tile, and flat roofs for residential and commercial properties.' },
  { title: 'Emergency Roof Repair', desc: '24/7 availability for urgent leaks, storm damage, and structural roof issues in the Fresno area.' },
  { title: 'Routine Maintenance', desc: 'Prolong the life of your roof with professional cleaning, debris removal, and minor preventative repairs.' },
  { title: 'Professional Inspections', desc: 'Detailed assessments for real estate transactions, insurance claims, or general roof health checks.' }
]

const faqs = computed(() => [
  { q: "Do you offer 24/7 emergency services?", a: "Yes, Meraz Roofing Inc is open 24 hours a day, 7 days a week to handle any roofing emergencies." },
  { q: "Where are you located?", a: `We are located at ${fullAddress.value} in the Edison neighborhood of Fresno, California.` },
  { q: "What types of roofs do you work on?", a: "As a full-service roofing contractor, we work on asphalt shingles, tile roofs, and commercial flat roof systems." },
  { q: "Are you accessible for visitors?", a: "Yes, our location features a wheelchair accessible parking lot." }
])

function handleImageError(e: Event) {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-slate-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-100 focus:p-4 focus:bg-white focus:text-(--brand) focus:ring-2 focus:ring-(--brand)">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 md:h-20 flex items-center justify-between">
        <a href="#home" class="flex items-center gap-2 group">
          <span class="text-xl md:text-2xl font-black tracking-tighter text-slate-900 group-hover:text-(--brand) transition-colors">
            MERAZ ROOFING<span class="text-(--brand)">.</span>
          </span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="inline-flex items-center gap-2 bg-(--brand) text-white px-5 py-2.5 rounded-full text-sm font-bold shadow-sm hover:bg-(--brand-dark) transition-all active:scale-95">
            <UIcon name="i-lucide-phone" class="size-4" />
            Call (559) 275-0640
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 hover:text-slate-900 outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          @click="isMenuOpen = !isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="isMenuOpen = false" class="text-lg font-medium p-2 hover:text-(--brand)">
            {{ link.label }}
          </a>
          <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="w-full text-center bg-(--brand) text-white p-4 rounded-xl font-bold">
            Call Now
          </a>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- HERO -->
      <section id="home" class="relative py-16 lg:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold text-xs uppercase tracking-widest">
              <span class="relative flex size-2">
                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-(--brand) opacity-75"></span>
                <span class="relative inline-flex rounded-full size-2 bg-(--brand)"></span>
              </span>
              Open 24/7 in Fresno
            </div>
            
            <h1 class="text-5xl md:text-7xl font-black text-slate-900 tracking-tight text-balance leading-[0.95]">
              Superior Roofing Protection for Your Home.
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 max-w-xl text-pretty">
              Trust Fresno's reliable roofing contractor for high-quality workmanship, 24-hour emergency response, and fair pricing on every project.
            </p>

            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <a href="#contact" class="inline-flex items-center justify-center h-14 px-8 bg-(--brand) text-white font-bold rounded-2xl shadow-xl shadow-blue-500/20 hover:bg-(--brand-dark) transition-all hover:-translate-y-1">
                Get a Free Quote
              </a>
              <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="inline-flex items-center justify-center h-14 px-8 bg-white border-2 border-slate-100 text-slate-900 font-bold rounded-2xl hover:bg-slate-50 transition-all">
                Emergency Service
              </a>
            </div>

            <div class="flex items-center gap-6 pt-8 border-t border-slate-100">
              <div class="flex items-center gap-2">
                <div class="flex text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="font-black text-slate-900">{{ b.review_rating }} / 5</span>
              </div>
              <div class="text-slate-400 font-medium">Trusted by {{ b.review_count }}+ Fresno Residents</div>
            </div>
          </div>

          <div class="relative">
            <div class="absolute inset-0 bg-linear-to-tr from-(--brand) to-blue-400 rounded-3xl rotate-2 opacity-10"></div>
            <img 
              v-if="b.thumbnail"
              :src="b.thumbnail" 
              alt="Professional roofing work by Meraz Roofing Inc" 
              class="relative rounded-3xl w-full aspect-4/3 object-cover shadow-2xl"
              fetchpriority="high"
              loading="eager"
              @error="handleImageError"
            />
            <div v-else class="relative rounded-3xl w-full aspect-4/3 bg-slate-100 flex items-center justify-center">
              <UIcon name="i-lucide-house" class="size-24 text-slate-200" />
            </div>
          </div>
        </div>
      </section>

      <!-- QUICK HIGHLIGHTS -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div v-for="item in [
            { icon: 'i-lucide-shield-check', label: '24/7 Availability', val: 'Emergency Ready' },
            { icon: 'i-lucide-award', label: 'Local Expertise', val: 'Fresno, CA' },
            { icon: 'i-lucide-check-circle', label: 'Fast Response', val: 'Reliable Work' },
            { icon: 'i-lucide-users', label: 'Customer Rated', val: `${b.review_rating} Stars` }
          ]" :key="item.label" class="text-center space-y-1">
            <UIcon :name="item.icon" class="size-8 text-(--brand) mx-auto mb-2" />
            <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">{{ item.label }}</p>
            <p class="text-lg font-black text-slate-900">{{ item.val }}</p>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-2xl mb-16">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-6">Built to Last. Professional Services for Every Roof.</h2>
            <p class="text-slate-600">From small residential repairs to large-scale commercial installations, we provide comprehensive roofing solutions tailored to your needs.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="p-8 rounded-3xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hammer" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-slate-500 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT -->
      <section id="about" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div class="space-y-6">
            <h2 class="text-4xl font-black">Integrity & Quality in Every Shingle.</h2>
            <div class="space-y-4 text-slate-400 text-lg leading-relaxed">
              <p>Located in the heart of Fresno, Meraz Roofing Inc has built a reputation for being fast, reliable, and professional. We understand that your roof is the first line of defense for your property, and we treat every job with the urgency and care it deserves.</p>
              <p>Whether you are a homeowner needing a minor repair or an investor looking for efficient turnover on roofing projects, our team is equipped to deliver exceptional results within your timeline and budget.</p>
            </div>
            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
              <li v-for="attr in safeArray(b.about?.[0]?.options).filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-3">
                <UIcon name="i-lucide-check" class="size-5 text-blue-400" />
                <span class="text-slate-200 font-medium">{{ attr.name }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-check" class="size-5 text-blue-400" />
                <span class="text-slate-200 font-medium">Licensed & Professional</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-check" class="size-5 text-blue-400" />
                <span class="text-slate-200 font-medium">Fair & Transparent Pricing</span>
              </li>
            </ul>
          </div>
          <div class="relative rounded-3xl overflow-hidden aspect-square lg:aspect-video shadow-2xl">
            <!-- Illustrative Stock: Roofing Work -->
            <img 
              src="https://images.unsplash.com/photo-1632759162353-194941ee2471?auto=format&fit=crop&q=80&w=1000" 
              alt="Roofing construction overview" 
              class="w-full h-full object-cover grayscale opacity-40 hover:grayscale-0 transition-all duration-700"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-transparent"></div>
            <div class="absolute bottom-8 left-8">
              <p class="text-2xl font-black">24/7</p>
              <p class="text-sm text-slate-400 font-bold uppercase tracking-tighter">Emergency Response</p>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS -->
      <section id="reviews" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-4">What Our Clients Say.</h2>
              <p class="text-slate-600">Real feedback from homeowners and investors in the Fresno area.</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-6 rounded-3xl border border-slate-100">
              <div class="text-4xl font-black text-(--brand)">{{ b.review_rating }}</div>
              <div>
                <div class="flex text-yellow-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs font-bold text-slate-400 uppercase">{{ b.review_count }} Google Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="p-8 rounded-3xl bg-slate-50 flex flex-col justify-between">
              <div>
                <div class="flex text-yellow-400 mb-4">
                  <UIcon v-for="i in Math.floor(review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <blockquote class="text-slate-700 leading-relaxed mb-6 italic">
                  "{{ review.Description || review.text_original }}"
                </blockquote>
              </div>
              <div class="flex items-center gap-4 pt-6 border-t border-slate-200">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="bg-slate-200" />
                <div>
                  <div class="font-bold text-slate-900 text-sm">{{ review.Name || 'Verified Client' }}</div>
                  <div class="text-slate-400 text-xs">{{ review.When || 'Recent Review' }}</div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand) hover:underline">
              Read all Google reviews
            </a>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA -->
      <section class="py-16">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-(--brand) rounded-[2.5rem] p-12 lg:p-24 text-white text-center space-y-8 shadow-2xl shadow-blue-900/20">
            <h2 class="text-4xl md:text-6xl font-black tracking-tight">Need Urgent Roof Repair?</h2>
            <p class="text-xl text-blue-100 max-w-2xl mx-auto">We are open 24 hours to ensure your property remains safe from leaks and structural damage.</p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center pt-4">
              <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="bg-white text-(--brand) px-12 py-5 rounded-2xl font-black text-xl hover:bg-blue-50 transition-all">
                Call (559) 275-0640
              </a>
              <a href="#contact" class="bg-slate-900 text-white px-12 py-5 rounded-2xl font-black text-xl hover:bg-black transition-all">
                Contact Us
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- HOURS & LOCATION -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div>
            <h2 class="text-3xl font-black text-slate-900 mb-8 flex items-center gap-4">
              <UIcon name="i-lucide-clock" class="size-8 text-(--brand)" />
              Always Open.
            </h2>
            <div class="bg-white rounded-3xl border border-slate-100 overflow-hidden">
              <div 
                v-for="(ranges, day) in b.open_hours" 
                :key="day" 
                class="flex items-center justify-between p-5 border-b border-slate-50 last:border-0"
                :class="{ 'bg-(--brand-soft) text-(--brand-ink)': todayDay === day }"
              >
                <span class="font-bold">{{ day }}</span>
                <span class="text-sm font-medium">{{ Array.isArray(ranges) ? ranges[0] : 'Closed' }}</span>
              </div>
            </div>
          </div>

          <!-- Map & Contact Info -->
          <div class="space-y-8">
            <h2 class="text-3xl font-black text-slate-900 mb-8">Visit Our Office.</h2>
            <div v-if="fullAddress" class="space-y-4">
              <p class="text-lg text-slate-600 flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0" />
                {{ fullAddress }}
              </p>
              <div class="aspect-video rounded-3xl overflow-hidden border border-slate-200 bg-slate-100">
                <iframe
                  v-if="b.latitude && (b.longitude || b.longtitude)"
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(fullAddress)}&center=${b.latitude},${b.longitude || b.longtitude}&zoom=15`"
                ></iframe>
                <div v-else class="flex flex-col items-center justify-center h-full gap-4 text-slate-400">
                   <UIcon name="i-lucide-map" class="size-12" />
                   <a :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress)}`" target="_blank" class="text-sm font-bold text-(--brand)">View on Google Maps</a>
                </div>
              </div>
              <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" target="_blank" class="inline-flex items-center gap-2 text-(--brand) font-bold hover:underline">
                <UIcon name="i-lucide-navigation" class="size-4" />
                Get Directions to Fresno Office
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section v-if="faqs.length >= 4" class="py-24 bg-white border-y border-slate-100">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl md:text-4xl font-black text-slate-900 mb-12 text-center">Frequently Asked Questions.</h2>
          <div class="space-y-4">
            <details v-for="faq in faqs" :key="faq.q" class="group bg-slate-50 rounded-2xl border border-slate-100 open:bg-white open:ring-2 open:ring-(--brand-soft)">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none">
                {{ faq.q }}
                <UIcon name="i-lucide-plus" class="size-5 transition-transform group-open:rotate-45" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div class="space-y-12">
              <div>
                <h2 class="text-4xl font-black text-slate-900 mb-6">Contact Us Today.</h2>
                <p class="text-lg text-slate-600 leading-relaxed">Whether it is an emergency repair or a long-term project, we are ready to assist you. Our office in Fresno is open 24/7.</p>
              </div>

              <div class="grid gap-8">
                <div v-if="phoneNumber" class="flex gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone Number</h3>
                    <a :href="`tel:${phoneNumber}`" class="text-xl font-bold text-(--brand) hover:underline">{{ phoneNumber }}</a>
                    <p class="text-sm text-slate-400 mt-1">Available 24 hours for emergencies</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 rounded-2xl bg-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-slate-600" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Email Address</h3>
                    <p class="text-xl text-slate-600">info@merazroofing.com</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 rounded-2xl bg-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-slate-600" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Office Location</h3>
                    <p class="text-xl text-slate-600">{{ fullAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-[2.5rem] p-8 md:p-12 border-2 border-slate-50 shadow-2xl shadow-slate-200/50">
              <h3 class="text-2xl font-black text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-400 text-sm mb-8">Fill out the form below and it will open your email app ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required placeholder="John Doe" class="w-full h-14 px-4 bg-slate-50 border-2 border-transparent rounded-2xl focus:border-(--brand) outline-hidden transition-all" maxlength="100" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required placeholder="john@example.com" class="w-full h-14 px-4 bg-slate-50 border-2 border-transparent rounded-2xl focus:border-(--brand) outline-hidden transition-all" maxlength="254" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" placeholder="(555) 000-0000" class="w-full h-14 px-4 bg-slate-50 border-2 border-transparent rounded-2xl focus:border-(--brand) outline-hidden transition-all" maxlength="30" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea id="message" v-model="form.message" rows="4" required placeholder="Tell us about your roofing needs..." class="w-full p-4 bg-slate-50 border-2 border-transparent rounded-2xl focus:border-(--brand) outline-hidden transition-all resize-none" maxlength="2000"></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full h-16 bg-(--brand) text-white font-black text-lg rounded-2xl shadow-lg hover:bg-(--brand-dark) transition-all active:scale-95 disabled:opacity-50"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email...' : 'Send Message' }}
                  </button>
                </div>

                <div v-if="formStatus === 'success' || formStatus === 'error'" :class="formStatus === 'success' ? 'text-green-600' : 'text-red-600'" class="text-sm font-bold text-center mt-4" aria-live="polite">
                  {{ formFeedback }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="space-y-6">
            <span class="text-2xl font-black tracking-tighter">MERAZ ROOFING<span class="text-blue-500">.</span></span>
            <p class="text-slate-400 leading-relaxed">Providing high-quality roofing contractor services in Fresno, CA. Expert installations, maintenance, and 24/7 repairs.</p>
          </div>
          
          <div>
            <h4 class="font-black mb-6 uppercase tracking-widest text-xs text-slate-500">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-slate-300 hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-black mb-6 uppercase tracking-widest text-xs text-slate-500">Contact Details</h4>
            <ul class="space-y-4 text-slate-300">
              <li v-if="phoneNumber" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 text-blue-500" />
                <a :href="`tel:${phoneNumber}`">{{ phoneNumber }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-blue-500 mt-1" />
                {{ fullAddress }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-4 text-blue-500" />
                Open 24 Hours / 7 Days
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-black mb-6 uppercase tracking-widest text-xs text-slate-500">Service Area</h4>
            <p class="text-slate-300 mb-4">Serving Fresno and surrounding Central Valley communities.</p>
            <div class="flex items-center gap-2 text-yellow-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              <span class="text-white font-bold ml-1">{{ b.review_rating }} Rating</span>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row items-center justify-between gap-4 text-sm text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} Meraz Roofing Inc. All rights reserved.</p>
          <div class="flex gap-6">
             <a :href="b.link" target="_blank" class="hover:text-white">View on Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40">
      <div class="bg-slate-900/90 backdrop-blur-md rounded-2xl p-2 shadow-2xl flex items-center gap-2 border border-slate-700">
        <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="flex-1 inline-flex items-center justify-center gap-2 bg-(--brand) text-white h-12 rounded-xl font-bold">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </a>
        <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" target="_blank" class="flex-1 inline-flex items-center justify-center gap-2 bg-white text-slate-900 h-12 rounded-xl font-bold">
          <UIcon name="i-lucide-navigation" class="size-5" />
          Directions
        </a>
      </div>
      <div class="h-[env(safe-area-inset-bottom)]"></div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Custom Scrollbar for modern look */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f1f1f1;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 5px;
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
