<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dentist in Karachi`,
  description: 'Professional dental services in Saddar Town, Karachi. Compassionate care for your oral health.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dentist in Karachi`,
  ogDescription: 'Professional dental services in Saddar Town, Karachi. Compassionate care for your oral health.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'}`,
  twitterDescription: 'Professional dental services in Karachi.'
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

const navOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim() : ''
}

function submitForm() {
  if (contactForm.value.website) return // Honeypot
  
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    formStatus.value = 'error'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@muskandental.pk'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 p-4 bg-white border border-(--brand) rounded-md text-(--brand-ink)">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-(--brand-ink)">{{ b?.title || 'Dental Clinic' }}</a>
        
        <div class="hidden md:flex gap-6 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>

        <button @click="navOpen = !navOpen" class="md:hidden p-2" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="py-20 md:py-32 px-4 bg-(--brand-soft)">
        <div class="max-w-3xl mx-auto text-center">
          <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 mb-6 text-balance">
            {{ b?.title || 'Professional Dental Care' }}
          </h1>
          <p class="text-lg md:text-xl text-gray-600 mb-10 text-pretty">
            Providing expert dental services in the heart of Karachi. Your oral health and smile are our priority.
          </p>
          <div class="flex gap-4 justify-center">
            <UButton size="xl" href="tel:+92559217233" color="primary" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
            <UButton size="xl" href="#contact" variant="outline" class="border-(--brand) text-(--brand-ink)">Send Enquiry</UButton>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 px-4 max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">About Us</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <p class="text-gray-600 text-lg leading-relaxed">
            Muskan Dental Clinic & Lab is dedicated to offering comprehensive dental solutions in Saddar Town, Karachi. 
            Whether you need a routine checkup or specialized dental care, our clinic provides a professional and friendly environment for all patients.
          </p>
          <div class="bg-gray-50 p-8 rounded-2xl border border-gray-100">
            <h3 class="font-bold text-lg mb-4">Clinic Information</h3>
            <ul class="space-y-3 text-gray-600">
              <li class="flex items-center gap-2"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.complete_address?.street || 'Karachi, Pakistan' }}</li>
              <li class="flex items-center gap-2"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone || 'Not available' }}</li>
            </ul>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 bg-gray-50">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="text-gray-600 mb-8">Have questions? Get in touch and we'll be happy to assist you.</p>
            <div class="space-y-4">
              <div v-if="b?.phone" class="flex gap-3"><UIcon name="i-lucide-phone" class="size-6 text-(--brand)" /> {{ b.phone }}</div>
            </div>
          </div>

          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
            <div class="space-y-4">
              <div>
                <label for="name" class="block text-sm font-medium mb-1">Name</label>
                <input id="name" v-model="contactForm.name" required class="w-full p-2 border border-gray-200 rounded-md" />
              </div>
              <div>
                <label for="email" class="block text-sm font-medium mb-1">Email</label>
                <input id="email" type="email" v-model="contactForm.email" required class="w-full p-2 border border-gray-200 rounded-md" />
              </div>
              <div>
                <label for="message" class="block text-sm font-medium mb-1">Message</label>
                <textarea id="message" v-model="contactForm.message" required class="w-full p-2 border border-gray-200 rounded-md h-32" />
              </div>
              <input type="text" v-model="contactForm.website" class="hidden" tabindex="-1" aria-hidden="true" />
              <button type="submit" class="w-full py-3 bg-(--brand) text-white font-bold rounded-md hover:bg-(--brand-dark)">Submit Enquiry</button>
              <p class="text-xs text-gray-500 mt-4">This form opens your email app with your message ready to send.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t border-gray-100 text-center text-gray-500 text-sm">
      <p>&copy; {{ currentYear }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style scoped>
html { scroll-behavior: smooth; }
</style>
