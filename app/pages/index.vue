<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "Dr salman dental clinic and implant centre (jauher branch)",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Shop no 8, Dr salman dental clinic and implant centre (jauher branch), Shaes Apartments, Main University Rd, Block 4 Gulistan-e-Johar, Karachi, Pakistan",
  complete_address: {
    borough: "Block 4 Gulistan-e-Johar",
    street: "Shop no 8, Shaes Apartments, Main University Rd",
    city: "Karachi",
    state: "",
    postal_code: "",
    country: "PK"
  },
  phone: "+92 341 1254651",
  web_site: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcFr0i84BAUGaLn9fMui1cvTWCKqwLIywiDbBxUDR2GMXV55XAc8KKbb3zxZ0-Adr8LHgGsth-b2VM-SOiDDvrJoPpOgAFigLQwJc_Dy0QFxzkIEX_yJtyTgwpGkhTli3P3-IB0LrRvjxWj=w408-h725-k-no",
  review_count: 50,
  review_rating: 4.7,
  latitude: 24.934676399999997,
  longitude: 67.13489299999999,
  timezone: "Asia/Karachi",
  open_hours: {
    Monday: ["11 AM–9 PM"],
    Tuesday: ["11 AM–9 PM"],
    Wednesday: ["11 AM–9 PM"],
    Thursday: ["11 AM–9 PM"],
    Friday: ["11 AM–9 PM"],
    Saturday: ["11 AM–9 PM"],
    Sunday: ["11 AM–9 PM"]
  },
  user_reviews: [
    {
      Name: "Tuba Sultan",
      Rating: 5,
      Description: "I had a great experience with Dr. Salman. He previously treated the gap between my front teeth, and I currently got my scaling done by him. He is professional, skilled, gentle, and makes the entire dental procedure comfortable.",
      When: "a month ago",
      published_at: "2026-11-03T04:49:58.691827Z"
    },
    {
      Name: "usama salahuddin",
      Rating: 4,
      Description: "The treatment was handled professionally and the best part was the dentist's personal care and attention even after the procedure. Highly recommended!",
      When: "a month ago",
      published_at: "2026-11-02T15:05:16.991974Z"
    },
    {
      Name: "Ani Marghoob",
      Rating: 5,
      Description: "Dr. Salman is amazing nd highly skilled. I had a root canal nd a crown done by him, nd the treatment was absolutely perfect.",
      When: "2 months ago",
      published_at: "2026-09-09T21:35:05.306955Z"
    }
  ]
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: `Professional dental care, implants, root canals, and scaling at ${b.value?.title || 'our clinic'} in Gulistan-e-Johar, Karachi. Rated 4.7/5 by patients.`,
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  ogDescription: `Professional dental care, implants, root canals, and scaling at ${b.value?.title || 'our clinic'} in Gulistan-e-Johar, Karachi.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  twitterDescription: `Professional dental care, implants, root canals, and scaling at ${b.value?.title || 'our clinic'} in Gulistan-e-Johar, Karachi.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
const currentDay = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const d = new Date()
    currentDay.value = days[d.getDay()]
  } catch {
    currentDay.value = ''
  }
})

const phoneClean = computed(() => {
  const p = b.value?.phone
  if (typeof p !== 'string') return ''
  return p.trim()
})

const emailClean = computed(() => {
  const emails = b.value?.emails
  if (Array.isArray(emails) && typeof emails[0] === 'string' && emails[0].trim()) {
    return emails[0].trim()
  }
  return ''
})

// Contact form state
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

const handleContactSubmit = () => {
  formErrorMsg.value = ''
  if (contactForm.value.website.trim() !== '') {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }
  const name = typeof contactForm.value.name === 'string' ? contactForm.value.name.trim() : ''
  const email = typeof contactForm.value.email === 'string' ? contactForm.value.email.trim() : ''
  const message = typeof contactForm.value.message === 'string' ? contactForm.value.message.trim() : ''
  const phoneVal = typeof contactForm.value.phone === 'string' ? contactForm.value.phone.trim() : ''

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid name (up to 100 characters).'
    return
  }
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }
  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'
  const recipient = emailClean.value || 'info@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`
  )

  try {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open your email application. Please contact us directly by phone or email.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 antialiased selection:bg-teal-500 selection:text-white [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:bg-white focus:p-4 focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) shrink-0 group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <div class="flex flex-col">
            <span class="font-semibold text-zinc-900 tracking-tight text-sm sm:text-base line-clamp-1 max-w-[240px] sm:max-w-xs">
              {{ b?.title || 'Dental Clinic' }}
            </span>
            <span class="text-xs text-zinc-500">
              {{ b?.complete_address?.city || 'Karachi' }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a 
            v-if="phoneClean"
            :href="`tel:${phoneClean}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold bg-(--brand-soft) text-(--brand-ink) hover:bg-teal-100 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ phoneClean }}</span>
          </a>
          <a 
            href="#contact"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all"
          >
            <span>Book Appointment</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-zinc-100 bg-white px-6 py-6 space-y-4 shadow-xl"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-zinc-800">
          <a 
            href="#about" 
            class="py-2 hover:text-(--brand) transition-colors border-b border-zinc-50"
            @click="mobileMenuOpen = false"
          >
            About
          </a>
          <a 
            href="#services" 
            class="py-2 hover:text-(--brand) transition-colors border-b border-zinc-50"
            @click="mobileMenuOpen = false"
          >
            Services
          </a>
          <a 
            href="#reviews" 
            class="py-2 hover:text-(--brand) transition-colors border-b border-zinc-50"
            @click="mobileMenuOpen = false"
          >
            Reviews
          </a>
          <a 
            href="#hours" 
            class="py-2 hover:text-(--brand) transition-colors border-b border-zinc-50"
            @click="mobileMenuOpen = false"
          >
            Hours
          </a>
          <a 
            href="#location" 
            class="py-2 hover:text-(--brand) transition-colors border-b border-zinc-50"
            @click="mobileMenuOpen = false"
          >
            Location
          </a>
          <a 
            href="#faq" 
            class="py-2 hover:text-(--brand) transition-colors border-b border-zinc-50"
            @click="mobileMenuOpen = false"
          >
            FAQ
          </a>
          <a 
            href="#contact" 
            class="py-2 hover:text-(--brand) transition-colors"
            @click="mobileMenuOpen = false"
          >
            Contact
          </a>
        </nav>
        <div class="pt-4 flex flex-col gap-3">
          <a 
            v-if="phoneClean"
            :href="`tel:${phoneClean}`"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl text-sm font-semibold bg-(--brand-soft) text-(--brand-ink)"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ phoneClean }}</span>
          </a>
          <a 
            href="#contact"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark)"
            @click="mobileMenuOpen = false"
          >
            <span>Book Appointment</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-teal-50/50 via-white to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start text-left space-y-6">
              
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-award" class="size-4 text-(--brand)" />
                <span>{{ b?.category || 'Dental Clinic' }} in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance leading-tight">
                {{ b?.title || 'Professional Dental Care & Implants' }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl leading-relaxed">
                Dedicated dental care focusing on patient comfort, precision treatments, scaling, root canals, and advanced implants. Experience gentle, professional attention tailored to your smile.
              </p>

              <!-- Rating badge if available -->
              <div v-if="b?.review_rating" class="flex items-center gap-3 pt-2">
                <div class="flex items-center text-amber-400">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </template>
                </div>
                <div class="text-sm font-medium text-zinc-700">
                  <span class="font-bold text-zinc-900">{{ b.review_rating }}</span> out of 5 
                  <span v-if="b?.review_count" class="text-zinc-500">({{ b.review_count }} verified patient reviews)</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4 w-full sm:w-auto">
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-all"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Request Appointment</span>
                </a>
                <a
                  v-if="phoneClean"
                  :href="`tel:${phoneClean}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-zinc-800 bg-zinc-100 hover:bg-zinc-200 transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call {{ phoneClean }}</span>
                </a>
              </div>

              <!-- Quick address snippet -->
              <div v-if="b?.address" class="flex items-start gap-2.5 pt-4 text-sm text-zinc-500">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                <span class="line-clamp-2">{{ b.address }}</span>
              </div>

            </div>

            <!-- Hero Image / Thumbnail -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-teal-500/20 to-cyan-500/0 rounded-3xl blur-2xl -z-10"></div>
                <div class="relative aspect-4/5 rounded-3xl overflow-hidden bg-zinc-100 shadow-xl border border-zinc-200/50">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="b?.title || 'Clinic interior'"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-zinc-400 bg-zinc-50">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-3" />
                    <span class="font-semibold text-zinc-700">Advanced Dental Care</span>
                    <span class="text-xs text-zinc-500 mt-1">Professional patient-first environment</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-zinc-100 bg-zinc-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="flex flex-col items-center p-4">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-zinc-900">{{ b?.review_rating || '4.7' }} / 5.0</span>
              <span class="text-xs text-zinc-500 mt-1">Patient Satisfaction</span>
            </div>

            <div class="flex flex-col items-center p-4">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-zinc-900">{{ b?.review_count || '50' }}+</span>
              <span class="text-xs text-zinc-500 mt-1">Verified Reviews</span>
            </div>

            <div class="flex flex-col items-center p-4">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-zinc-900">Open Daily</span>
              <span class="text-xs text-zinc-500 mt-1">11:00 AM – 9:00 PM</span>
            </div>

            <div class="flex flex-col items-center p-4">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-zinc-900">Gulistan-e-Johar</span>
              <span class="text-xs text-zinc-500 mt-1">Convenient Location</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to Gentle, Professional Dental Excellence
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                At {{ b?.title || 'our clinic' }}, we prioritize patient comfort and long-term oral health. Whether you are visiting for routine scaling, complex root canal therapy, crowns, or dental implants, our practice ensures a professional, clean, and reassuring environment.
              </p>
              <p class="text-base text-zinc-600 leading-relaxed">
                Patients consistently highlight our careful attention to detail, thorough explanations of every procedure, and attentive follow-up care. We believe visiting the dentist should be comfortable, transparent, and stress-free.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Thorough treatment explanations</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Gentle and comfortable procedures</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Attentive post-procedure follow-up</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Clean and well-maintained clinic</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-4/3 rounded-2xl bg-zinc-100 overflow-hidden shadow-md">
                    <img 
                      v-if="b?.thumbnail"
                      :src="b.thumbnail"
                      alt="Clinic view"
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </div>
                  <div class="p-6 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex flex-col justify-between">
                    <UIcon name="i-lucide-shield-check" class="size-8 mb-4 text-(--brand)" />
                    <span class="text-xl font-bold">Patient-First Care</span>
                    <span class="text-xs mt-1 opacity-80">Every treatment is customized for your peace of mind.</span>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="p-6 rounded-2xl bg-zinc-900 text-white flex flex-col justify-between">
                    <UIcon name="i-lucide-heart-handshake" class="size-8 mb-4 text-teal-400" />
                    <span class="text-xl font-bold">Personal Attention</span>
                    <span class="text-xs mt-1 text-zinc-400">Continuous support before and after your visit.</span>
                  </div>
                  <div class="aspect-4/3 rounded-2xl bg-zinc-100 overflow-hidden shadow-md">
                    <div class="w-full h-full flex items-center justify-center bg-teal-50 text-teal-700 p-6 text-center">
                      <span class="font-semibold text-sm">Professional Dental Clinic & Implant Centre</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Our Professional Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Comprehensive Dental Treatments
            </h2>
            <p class="text-zinc-600 text-base">
              Expert dental care tailored to maintain, restore, and enhance your smile with advanced clinical techniques.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Dental Scaling & Cleaning</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Professional plaque removal, polishing, and oral hygiene care to keep your gums healthy and your smile bright.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-zinc-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-zinc-500 uppercase tracking-wider">Gentle care</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Root Canal & Capping</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Painless root canal therapy combined with precise teeth capping and crowns to restore damaged teeth completely.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-zinc-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-zinc-500 uppercase tracking-wider">Precision work</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Implants & Restorations</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Advanced dental implants and gap treatments to restore missing teeth and bring back natural confidence to your smile.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-zinc-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-zinc-500 uppercase tracking-wider">Expert implantology</span>
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Why Patients Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Trusted Care Backed by Real Patient Experiences
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Our patients consistently appreciate the meticulous attention, careful explanations, and reassuring personal follow-ups provided during every visit.
              </p>
              <div class="pt-2">
                <a
                  href="#contact"
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-all"
                >
                  <span>Book Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  01
                </div>
                <h3 class="text-lg font-bold text-zinc-900">Skilled & Gentle Approach</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Reviewers frequently mention how gentle and comfortable dental procedures are, putting even nervous patients at ease.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  02
                </div>
                <h3 class="text-lg font-bold text-zinc-900">Thorough Explanations</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Every step of the treatment is clearly explained in advance, ensuring complete transparency and confidence.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  03
                </div>
                <h3 class="text-lg font-bold text-zinc-900">Personal Post-Care Attention</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Patients note personal check-ins after procedures to ensure there is no discomfort and that recovery is smooth.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  04
                </div>
                <h3 class="text-lg font-bold text-zinc-900">Clean & Well-Maintained</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Maintained to high standards of hygiene with a courteous staff dedicated to your professional care.
                </p>
              </div>

            </div>

          </div>

        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Patient Testimonials
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </h2>
            <p class="text-zinc-600 text-base">
              Read genuine feedback from patients who have experienced our dental care in Karachi.
            </p>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-400">
                <template v-for="i in 5" :key="i">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                </template>
              </div>
              <span class="font-bold text-zinc-900 text-lg">{{ b?.review_rating || '4.7' }}</span>
              <span class="text-zinc-500 text-sm">({{ b?.review_count || '50' }} total reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <template v-if="Array.isArray(b?.user_reviews) && b.user_reviews.length > 0">
              <div
                v-for="(rev, idx) in b.user_reviews.slice(0, 6)"
                :key="rev.review_id || idx"
                class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs flex flex-col justify-between space-y-6"
              >
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex text-amber-400">
                      <template v-for="s in (rev.Rating || 5)" :key="s">
                        <UIcon name="i-lucide-star" class="size-4 fill-current" />
                      </template>
                    </div>
                    <span class="text-xs text-zinc-400">{{ rev.When || 'Recent' }}</span>
                  </div>
                  <p class="text-zinc-700 text-sm leading-relaxed italic">
                    "{{ rev.Description || rev.text_original || '' }}"
                  </p>
                </div>

                <div class="flex items-center gap-3 pt-4 border-t border-zinc-100">
                  <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm shrink-0">
                    {{ (rev.Name || 'Patient').charAt(0) }}
                  </div>
                  <div class="flex flex-col">
                    <span class="font-semibold text-zinc-900 text-sm">{{ rev.Name || 'Verified Patient' }}</span>
                    <span class="text-xs text-zinc-500">Google Reviewer</span>
                  </div>
                </div>
              </div>
            </template>
            <div v-else class="col-span-3 text-center py-12 text-zinc-500">
              No reviews available at the moment.
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Clinic Timing
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening Hours
            </h2>
            <p class="text-zinc-600 text-base">
              We are open daily to accommodate your dental needs.
            </p>
          </div>

          <div class="bg-zinc-50 rounded-3xl border border-zinc-200/80 p-8 shadow-xs">
            <div v-if="b?.open_hours" class="divide-y divide-zinc-200/60">
              <div
                v-for="(times, day) in b.open_hours"
                :key="day"
                class="py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'font-bold text-(--brand-ink) bg-teal-50/50 px-4 -mx-4 rounded-xl': currentDay === day }"
              >
                <div class="flex items-center gap-2">
                  <span class="font-medium text-zinc-900">{{ day }}</span>
                  <span v-if="currentDay === day" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
                </div>
                <div class="text-zinc-600 font-medium">
                  <template v-if="Array.isArray(times) && times.length > 0">
                    {{ times.join(', ') }}
                  </template>
                  <template v-else>
                    Closed
                  </template>
                </div>
              </div>
            </div>
            <div v-else class="text-center py-8 text-zinc-500">
              Hours not currently listed. Please call to confirm availability.
            </div>
          </div>

        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Visit Our Clinic in Karachi
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                {{ b?.address || 'Shop no 8, Shaes Apartments, Main University Rd, Block 4 Gulistan-e-Johar, Karachi, Pakistan' }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="phoneClean" class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-zinc-400">Phone</span>
                    <a :href="`tel:${phoneClean}`" class="font-semibold text-zinc-900 hover:text-(--brand)">{{ phoneClean }}</a>
                  </div>
                </div>

                <div v-if="b?.link" class="pt-4">
                  <a
                    :href="b.link"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-all"
                  >
                    <UIcon name="i-lucide-map" class="size-5" />
                    <span>Open in Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-zinc-200/80 bg-zinc-100">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-zinc-400">
                  Map coordinates unavailable
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600 text-base">
              Find quick answers about our dental clinic, timings, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base sm:text-lg list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm sm:text-base leading-relaxed">
                We are open every day of the week from 11:00 AM to 9:00 PM, including weekends.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base sm:text-lg list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm sm:text-base leading-relaxed">
                Our clinic is conveniently located at Shop no 8, Shaes Apartments, Main University Rd, Block 4 Gulistan-e-Johar, Karachi.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base sm:text-lg list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm sm:text-base leading-relaxed">
                You can easily book an appointment by calling us directly at {{ phoneClean || 'our phone number' }} or by filling out the contact form below on this page.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base sm:text-lg list-none">
                <span>What dental treatments do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm sm:text-base leading-relaxed">
                We offer professional scaling and cleaning, root canal therapy, teeth capping and crowns, dental implants, and gap treatments.
              </p>
            </details>

          </div>

        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Book Your Appointment or Send an Enquiry
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Reach out to us directly by phone or use our contact form to prepare your message instantly in your email application.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="phoneClean" class="flex items-center gap-3 text-zinc-700">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs text-zinc-400">Call Us Anytime</span>
                    <a :href="`tel:${phoneClean}`" class="text-base font-bold text-zinc-900 hover:text-(--brand)">{{ phoneClean }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs text-zinc-400">Location</span>
                    <span class="text-sm font-semibold text-zinc-900 line-clamp-2">{{ b?.address || 'Gulistan-e-Johar, Karachi' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-sm">
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                
                <div v-if="formStatus === 'success'" class="p-4 rounded-2xl bg-teal-50 text-teal-800 text-sm" aria-live="polite">
                  Your email app should have opened with your message. If it did not, please contact us directly at <a v-if="phoneClean" :href="`tel:${phoneClean}`" class="font-bold underline">{{ phoneClean }}</a>.
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-2xl bg-red-50 text-red-800 text-sm" aria-live="polite">
                  {{ formErrorMsg || 'Please correct the fields below and try again.' }}
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-800">
                      Your Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      type="text"
                      v-model="contactForm.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Sarah Khan"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-zinc-900 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-zinc-800">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      type="email"
                      v-model="contactForm.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. sarah@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-zinc-900 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-zinc-800">
                    Phone Number <span class="text-zinc-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="contact-phone"
                    type="tel"
                    v-model="contactForm.phone"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="e.g. +92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-zinc-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-zinc-800">
                    Message / Preferred Appointment Time <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us about your dental needs or when you would like to visit..."
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-zinc-900 text-sm resize-none"
                  ></textarea>
                </div>

                <div class="space-y-3">
                  <button
                    type="submit"
                    class="w-full py-4 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-all flex items-center justify-center gap-2 cursor-pointer"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-5" />
                  </button>
                  <p class="text-xs text-zinc-500 text-center">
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
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-zinc-800">
          
          <div class="space-y-4">
            <span class="font-bold text-white text-lg block">{{ b?.title || 'Dental Clinic' }}</span>
            <p class="text-sm text-zinc-400 leading-relaxed">
              Professional dental clinic and implant centre committed to gentle care, scaling, root canals, and beautiful smiles.
            </p>
          </div>

          <div class="space-y-4">
            <span class="font-bold text-white text-sm tracking-wider uppercase">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="font-bold text-white text-sm tracking-wider uppercase">Contact Information</span>
            <div class="space-y-3 text-sm">
              <p v-if="phoneClean">
                <span class="block text-xs text-zinc-500">Phone</span>
                <a :href="`tel:${phoneClean}`" class="text-white hover:underline">{{ phoneClean }}</a>
              </p>
              <p v-if="b?.address">
                <span class="block text-xs text-zinc-500">Address</span>
                <span>{{ b.address }}</span>
              </p>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
          <p>Gulistan-e-Johar, Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a
        v-if="phoneClean"
        :href="`tel:${phoneClean}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl text-sm font-semibold text-(--brand-ink) bg-(--brand-soft)"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand)"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
