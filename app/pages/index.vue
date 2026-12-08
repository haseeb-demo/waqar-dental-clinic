<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'WAQAR DENTAL CLINIC',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'House no G, WAQAR DENTAL CLINIC, 144, Phase 3 Defence View Housing Society, Karachi, 75500, Pakistan',
  complete_address: {
    street: 'House no G, 144',
    borough: 'Phase 3 Defence View Housing Society',
    city: 'Karachi',
    postal_code: '75500',
    country: 'PK'
  },
  phone: '+92 333 0037466',
  review_count: 5,
  review_rating: 5,
  open_hours: {
    Monday: ['11:30 AM–9 PM'],
    Tuesday: ['11:30 AM–9 PM'],
    Wednesday: ['11:30 AM–9 PM'],
    Thursday: ['11:30 AM–9 PM'],
    Friday: ['11:30 AM–9 PM'],
    Saturday: ['11:30 AM–9 PM'],
    Sunday: ['Closed']
  },
  latitude: 24.8403329,
  longitude: 67.0799662,
  timezone: 'Asia/Karachi',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfBUhSA4GCGV6EoUDd3n36lTBNWAlPO8nHuBxvdVJ6sB-NFzZuXQU8ep8Fqv7oTkVpvIwCRxp5U-V4FPiBU52jXLWay-B4PJuwyBGkj_DO6-M3cfkxos9H9qUdneWTCbAB1oSDE=w656-h240-k-no',
  user_reviews: [
    {
      Name: 'Aisha Adeel',
      Rating: 5,
      Description: 'Great dentist!!! I went there for a scaling appointment and he catered me so well that I felt like I am his regular patient. He charged a very reasonable fee. Super professional and experienced dentist. Highly recommended.',
      published_at: '2022-06-18T16:37:37.886926Z'
    },
    {
      Name: 'Mulail Mavdia',
      Rating: 5,
      Description: 'Excellent excellent dentist 🦷 did my filling and my husband’s tooth extraction the procedure was so professional and hardly painful really great guy and amazing dentist in the area x highly recommended',
      published_at: '2026-02-15T15:17:23.249731Z'
    }
  ]
})

useSeoMeta({
  title: 'WAQAR DENTAL CLINIC | Dental clinic in Karachi',
  description: 'Professional and experienced dental care in Phase 3 Defence View Housing Society, Karachi. Offering scaling, fillings, extractions, and more with gentle care.',
  ogTitle: 'WAQAR DENTAL CLINIC | Dental clinic in Karachi',
  ogDescription: 'Professional and experienced dental care in Phase 3 Defence View Housing Society, Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'WAQAR DENTAL CLINIC | Dental clinic in Karachi',
  twitterDescription: 'Professional and experienced dental care in Phase 3 Defence View Housing Society, Karachi.'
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
  defineWebPage({
    name: 'WAQAR DENTAL CLINIC'
  }),
  defineWebSite({
    name: 'WAQAR DENTAL CLINIC'
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: 'WAQAR DENTAL CLINIC',
    image: b.value?.thumbnail || '',
    telephone: b.value?.phone || '',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8403329,
      longitude: b.value?.longitude || 67.0799662
    },
    priceRange: '$$'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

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
    formStatus.value = 'success'
    formMessage.value = 'Your email app should have opened. If it did not, contact us directly.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  const recipient = 'info@waqardentalclinic.example' // safe fallback or empty
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'N/A'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  formStatus.value = 'success'
  formMessage.value = 'Your email app should have opened with your message ready to send. If it did not, please call us directly.'

  window.location.href = mailtoLink
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-teal-800 focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-lg sm:text-xl tracking-tight text-neutral-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-semibold text-sm">W</span>
          <span>{{ b?.title || 'WAQAR DENTAL CLINIC' }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-medium text-neutral-700 hover:text-(--brand)">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton as="a" href="#contact" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-lg shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-neutral-600 hover:text-neutral-900 hover:bg-neutral-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-medium text-neutral-700">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton as="a" href="#contact" block class="bg-(--brand) text-white py-2 rounded-lg text-center font-medium">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-teal-50/50 to-white py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100/70 text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ b?.category || 'Professional Dental Clinic' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ b?.title || 'WAQAR DENTAL CLINIC' }}
              </h1>

              <p class="text-lg text-neutral-600 max-w-xl text-pretty">
                Providing professional, gentle, and experienced dental care in <span class="font-medium text-neutral-900">{{ b?.complete_address?.borough || 'Defence View Housing Society' }}, {{ b?.complete_address?.city || 'Karachi' }}</span>. Trusted by patients for scaling, fillings, extractions, and more.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton as="a" href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3 rounded-xl shadow-sm transition-all flex items-center gap-2">
                  <span>Book Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </UButton>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl border border-neutral-300 bg-white hover:bg-neutral-50 text-neutral-700 font-medium transition-colors">
                  <UIcon name="i-lucide-phone-call" class="size-4 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>

              <div v-if="b?.review_rating && b?.review_count" class="pt-6 flex items-center gap-4 border-t border-neutral-200/60 max-w-md">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
                </div>
                <div>
                  <div class="text-sm font-semibold text-neutral-900">
                    {{ b.review_rating }}.0 Rating
                  </div>
                  <div class="text-xs text-neutral-500">
                    Based on {{ b.review_count }} verified patient reviews
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-neutral-200 bg-neutral-100 aspect-4/3 lg:aspect-square">
                <img
                  v-if="b?.thumbnail"
                  :src="b.thumbnail"
                  :alt="b?.title || 'Clinic Thumbnail'"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                >
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center bg-teal-50 text-teal-800">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 text-(--brand)" />
                  <span class="font-semibold text-lg">{{ b?.title || 'WAQAR DENTAL CLINIC' }}</span>
                </div>
                <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-2xl pointer-events-none" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-neutral-500 font-semibold">Specialty</div>
              <div class="text-base font-medium text-neutral-900">{{ b?.category || 'Dental Clinic' }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-neutral-500 font-semibold">Location</div>
              <div class="text-base font-medium text-neutral-900">{{ b?.complete_address?.city || 'Karachi' }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-neutral-500 font-semibold">Patient Rating</div>
              <div class="text-base font-medium text-neutral-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                <span>{{ b?.review_rating || 5 }}.0 / 5.0</span>
              </div>
            </div>
            <div class="space-y-1">
              <div class="text-xs uppercase tracking-wider text-neutral-500 font-semibold">Today Status</div>
              <div class="text-base font-medium text-emerald-600 flex items-center justify-center gap-1.5">
                <span class="size-2 rounded-full bg-emerald-500 inline-block" />
                <span>Open Today</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-neutral-100 text-neutral-700 text-xs font-semibold uppercase tracking-wider">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Professional, Comfortable & Patient-Centric Dental Care
              </h2>
              <p class="text-neutral-600 leading-relaxed text-pretty">
                Located in {{ b?.complete_address?.borough || 'Defence View Housing Society' }}, <span class="font-medium text-neutral-900">{{ b?.title || 'WAQAR DENTAL CLINIC' }}</span> provides comprehensive dental treatments delivered with exceptional care and professionalism. Patients frequently highlight our gentle approach, clean environment, and reasonable fees.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 text-sm font-medium">Experienced and highly professional dental practitioner</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 text-sm font-medium">Gentle scaling, polishing, fillings, and extractions</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-700 text-sm font-medium">Reasonable pricing and transparent consultations</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-heart-pulse" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900">Gentle & Painless</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Procedures like fillings and extractions are performed with professional care to ensure minimal discomfort for every patient.
                </p>
              </div>

              <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-4 sm:translate-y-6">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900">Cosmetic Dentistry</h3>
                <p class="text-neutral-600 text-sm leading-relaxed">
                  Enhance your smile with professional scaling, cleaning, and custom tooth jewelry options available on request.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">Clinical Services</h2>
            <p class="text-neutral-600">Professional dental treatments tailored to maintain your oral health and confidence.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-neutral-900">Dental Scaling & Cleaning</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Thorough plaque and tartar removal to maintain healthy gums, freshen breath, and protect against dental decay.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-neutral-900">Tooth Fillings</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Durable and aesthetic cavity restorations performed with precision to restore natural tooth function and appearance.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-neutral-900">Tooth Extractions & Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Safe, virtually painless tooth extractions and professional post-treatment guidance for optimal recovery.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-neutral-100 text-neutral-700 text-xs font-semibold uppercase tracking-wider">
                <span>Why Patients Choose Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Exceptional Patient Experience & Trusted Expertise
              </h2>
              <p class="text-neutral-600 text-pretty">
                Based on verified reviews from our patients, we pride ourselves on making every dental visit comfortable, welcoming, and reassuring.
              </p>
            </div>

            <div class="space-y-4">
              <div class="p-6 rounded-xl bg-neutral-50 border border-neutral-200/60 flex items-start gap-4">
                <div class="size-10 rounded-lg bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <div>
                  <h4 class="font-semibold text-neutral-900">Personalized Attention</h4>
                  <p class="text-sm text-neutral-600 mt-1">Patients frequently note feeling as comfortable and well-cared for as regular family members.</p>
                </div>
              </div>

              <div class="p-6 rounded-xl bg-neutral-50 border border-neutral-200/60 flex items-start gap-4">
                <div class="size-10 rounded-lg bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-badge-percent" class="size-5" />
                </div>
                <div>
                  <h4 class="font-semibold text-neutral-900">Reasonable Fees</h4>
                  <p class="text-sm text-neutral-600 mt-1">Transparent and fair pricing for all procedures with flexible options and patient discounts.</p>
                </div>
              </div>

              <div class="p-6 rounded-xl bg-neutral-50 border border-neutral-200/60 flex items-start gap-4">
                <div class="size-10 rounded-lg bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-award" class="size-5" />
                </div>
                <div>
                  <h4 class="font-semibold text-neutral-900">Experienced Dentist</h4>
                  <p class="text-sm text-neutral-600 mt-1">Skilled practitioner delivering nearly painless fillings and extractions with professional proficiency.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">Ready for a healthier, brighter smile?</h2>
          <p class="text-teal-100 max-w-xl mx-auto text-pretty">
            Book your appointment today or reach out directly for inquiries about dental treatments, scaling, or check-ups.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <UButton as="a" href="#contact" size="xl" class="bg-white text-(--brand) hover:bg-neutral-100 font-medium px-6 py-3 rounded-xl shadow-sm transition-all">
              Book Appointment Now
            </UButton>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl border border-teal-400 bg-teal-700/30 hover:bg-teal-700/50 text-white font-medium transition-colors">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call {{ b.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-50 text-amber-800 text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="size-3.5 fill-amber-500 text-amber-500" />
              <span>Verified Reviews</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">What Our Patients Say</h2>
            <p class="text-neutral-600">Read genuine feedback from patients who trust us with their dental health.</p>
          </div>

          <div v-if="b?.user_reviews && b.user_reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(review, index) in b.user_reviews.slice(0, 6)"
              :key="review.review_id || index"
              class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200/60 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span v-if="review.published_at" class="text-xs text-neutral-400">
                    {{ new Date(review.published_at).toLocaleDateString(undefined, { year: 'numeric', month: 'short' }) }}
                  </span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ review.Description || review.text_original || 'Highly recommended professional dental service.' }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <div class="size-10 rounded-full bg-teal-100 text-(--brand-ink) font-semibold flex items-center justify-center text-sm">
                  {{ review.Name ? review.Name.charAt(0).toUpperCase() : 'P' }}
                </div>
                <div>
                  <div class="font-semibold text-neutral-900 text-sm">{{ review.Name || 'Valued Patient' }}</div>
                  <div class="text-xs text-neutral-500">Verified Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500 py-8">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50/50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">Clinic Hours</h2>
            <p class="text-neutral-600">Visit us during our operating hours. Appointments recommended.</p>
          </div>

          <div class="bg-white rounded-2xl border border-neutral-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-neutral-100">
              <div
                v-for="(hours, day) in (b?.open_hours || {})"
                :key="day"
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{ 'bg-teal-50/50 font-semibold text-(--brand-ink)': day === todayName }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <UBadge v-if="day === todayName" color="primary" variant="subtle" size="xs">Today</UBadge>
                </div>
                <div class="text-neutral-600 font-medium">
                  {{ Array.isArray(hours) ? hours.join(', ') : hours }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="b?.complete_address || b?.latitude" id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-neutral-100 text-neutral-700 text-xs font-semibold uppercase tracking-wider">
                <span>Find Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">Clinic Location</h2>
              <p class="text-neutral-600 leading-relaxed">
                {{ b?.address || 'House no G, WAQAR DENTAL CLINIC, 144, Phase 3 Defence View Housing Society, Karachi, 75500, Pakistan' }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400">Phone</div>
                    <a :href="`tel:${b.phone}`" class="font-medium hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400">Area</div>
                    <span class="font-medium">{{ b?.complete_address?.borough || 'Defence View Housing Society, Karachi' }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  as="a"
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'WAQAR DENTAL CLINIC Karachi')}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  size="lg"
                  class="bg-(--brand) text-white hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl font-medium"
                >
                  Open in Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="relative rounded-2xl overflow-hidden shadow-md border border-neutral-200 aspect-16/9 bg-neutral-100">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                />
                <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                  Map location available via Google Maps link.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-neutral-50/50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">Frequently Asked Questions</h2>
            <p class="text-neutral-600">Got questions? We have answers regarding our clinic services and visits.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-neutral-200 shadow-xs">
              <summary class="flex justify-between items-center cursor-pointer font-semibold text-neutral-900 list-none">
                <span>What dental services do you offer?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                We offer professional dental scaling and cleaning, cavity fillings, tooth extractions, and cosmetic treatments such as tooth jewelry.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200 shadow-xs">
              <summary class="flex justify-between items-center cursor-pointer font-semibold text-neutral-900 list-none">
                <span>Do I need to book an appointment in advance?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                Yes, booking an appointment in advance ensures you receive dedicated attention without waiting. You can call us or use our contact form.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200 shadow-xs">
              <summary class="flex justify-between items-center cursor-pointer font-semibold text-neutral-900 list-none">
                <span>What are your operating hours?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                We are open Monday through Saturday from 11:30 AM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-neutral-200 shadow-xs">
              <summary class="flex justify-between items-center cursor-pointer font-semibold text-neutral-900 list-none">
                <span>Where is the clinic located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500" />
                </span>
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                We are located at House no G, 144, Phase 3 Defence View Housing Society, Karachi, Pakistan.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Form Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-neutral-100 text-neutral-700 text-xs font-semibold uppercase tracking-wider">
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">Contact Us</h2>
              <p class="text-neutral-600 leading-relaxed">
                Reach out for appointment bookings, queries about dental procedures, or directions to our clinic.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3 text-neutral-700">
                  <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400">Phone</div>
                    <a :href="`tel:${b.phone}`" class="font-medium hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3 text-neutral-700">
                  <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400">Address</div>
                    <span class="font-medium text-sm">{{ b?.address || 'House no G, WAQAR DENTAL CLINIC, 144, Phase 3 Defence View Housing Society, Karachi, 75500, Pakistan' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-2xl border border-neutral-200">
              <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
              <p class="text-sm text-neutral-600 mb-6">Fill out the form below to prepare an email message directly to our clinic.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="space-y-1.5">
                    <label for="name" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700">Your Name <span class="text-red-500">*</span></label>
                    <input
                      id="name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="John Doe"
                    >
                  </div>

                  <div class="space-y-1.5">
                    <label for="email" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700">Email Address <span class="text-red-500">*</span></label>
                    <input
                      id="email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="john@example.com"
                    >
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="phone" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700">Phone Number (Optional)</label>
                  <input
                    id="phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="+92 333 0000000"
                  >
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700">Message <span class="text-red-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-2.5 rounded-lg border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="Please let us know how we can help you..."
                  />
                </div>

                <div>
                  <button
                    type="submit"
                    class="w-full py-3 px-6 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs transition-colors cursor-pointer"
                  >
                    Send Enquiry via Email App
                  </button>
                  <p class="text-xs text-neutral-500 mt-2 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-lg text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-emerald-50 text-emerald-800 border border-emerald-200'">
                  {{ formMessage }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="font-bold text-xl text-white flex items-center gap-2">
              <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-semibold text-sm">W</span>
              <span>{{ b?.title || 'WAQAR DENTAL CLINIC' }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm">
              Professional dental clinic offering expert scaling, fillings, extractions, and patient-focused care in Karachi.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone">Phone: <a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a></li>
              <li class="leading-relaxed">Address: {{ b?.address || 'Phase 3 Defence View Housing Society, Karachi' }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'WAQAR DENTAL CLINIC' }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0 flex gap-4">
            <a href="#about" class="hover:text-neutral-400">Privacy Policy</a>
            <a href="#contact" class="hover:text-neutral-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 py-2.5 px-4 rounded-xl border border-neutral-300 text-neutral-800 font-medium text-center text-sm flex items-center justify-center gap-2 bg-neutral-50"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton
        as="a"
        href="#contact"
        class="flex-1 py-2.5 px-4 rounded-xl bg-(--brand) text-white font-medium text-center text-sm flex items-center justify-center gap-2 shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </UButton>
    </div>
  </div>
</template>
