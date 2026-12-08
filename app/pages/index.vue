<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const cleanString = (val: unknown): string => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? val as T[] : [])

const businessName = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const address = computed(() => cleanString(b.value?.address))
const phone = computed(() => cleanString(b.value?.phone))

// SEO
useSeoMeta({
  title: `${businessName.value} | ${category.value} in Karachi`,
  description: `Professional dental care services in Karachi. Visit ${businessName.value} for quality dental treatments.`,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: `Professional dental care services in Karachi. Visit ${businessName.value} for quality dental treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// UI State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'success'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return // Honeypot
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@sadaqatdental.com'}?subject=${encodeURIComponent(`Enquiry from ${contactForm.value.name}`)}&body=${encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)}`
  window.location.href = mailto
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #e0f2fe; --brand-ink: #075985;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-bold text-xl text-(--brand-ink)">{{ businessName }}</span>
        <div class="hidden md:flex items-center gap-6">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${phone}`" label="Call Now" color="primary" />
        </div>
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="skip">
      <section class="py-20 px-4 text-center bg-(--brand-soft)">
        <h1 class="text-4xl md:text-6xl font-extrabold mb-6">{{ businessName }}</h1>
        <p class="text-lg md:text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Providing professional and compassionate dental care in Karachi.</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <UButton to="#contact" label="Book Appointment" size="lg" />
          <UButton to="#location" label="Get Directions" color="gray" variant="outline" size="lg" />
        </div>
      </section>

      <section id="about" class="py-20 px-4 max-w-3xl mx-auto">
        <h2 class="text-3xl font-bold mb-6">About Us</h2>
        <p class="text-gray-700 leading-relaxed">
          {{ businessName }} is dedicated to providing high-quality dental services. We prioritize patient comfort and professional care to ensure your smile stays healthy. Visit us in Mithadar Kharadar, Karachi.
        </p>
      </section>

      <section id="reviews" class="py-20 px-4 bg-gray-50" v-if="b?.user_reviews?.length">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-10 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-6">
            <div v-for="review in b.user_reviews" :key="review.review_id" class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-2 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold">{{ review.Name }}</div>
                  <div class="flex text-(--brand)">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4" />
                  </div>
                </div>
              </div>
              <p class="text-gray-600 italic">"{{ review.text_original || review.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 max-w-5xl mx-auto">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8">This form opens your email app with your message ready to send.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ phone }}</div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ address }}</div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm" v-if="formStatus === 'idle'">
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="contactForm.name" required class="w-full p-2 border border-gray-300 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="contactForm.email" type="email" required class="w-full p-2 border border-gray-300 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="contactForm.message" required class="w-full p-2 border border-gray-300 rounded-md h-32"></textarea>
              </div>
              <input v-model="contactForm.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
              <UButton type="submit" label="Send via Email" class="w-full justify-center" />
            </div>
          </form>
          <div v-else class="p-8 bg-green-50 text-green-800 rounded-2xl">
            Success! Your email app should have opened. If not, contact us directly at our office.
          </div>
        </div>
      </section>
    </main>

    <footer class="py-10 text-center text-sm text-gray-500 border-t border-gray-100">
      &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
    </footer>

    <div v-if="mobileMenuOpen" class="fixed inset-0 bg-white z-50 p-4 md:hidden">
      <button @click="mobileMenuOpen = false" class="absolute top-4 right-4"><UIcon name="i-lucide-x" class="size-6" /></button>
      <div class="flex flex-col gap-6 mt-16 text-center">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
