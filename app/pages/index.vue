<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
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

const business = {
  title: 'ISHFAQ EVENTS PLANNER | Birthday Decorator & Wedding Planner in Rawalpindi',
  category: 'Event planner',
  categories: ['Event planner'],
  address: 'Hafeez Rd, Hakeemabad Marir, Rawalpindi, 46000, Pakistan',
  complete_address: {
    borough: 'Hakeemabad Marir',
    street: 'Hafeez Rd',
    city: 'Rawalpindi',
    postal_code: '46000',
    state: '',
    country: 'PK',
  },
  phone: '+92 335 5242036',
  review_count: 6,
  review_rating: 4.8,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 1,
    '5': 5,
  },
  latitude: 33.6053685,
  longitude: 73.07425,
  thumbnail:
    'https://lh3.googleusercontent.com/grass-cs/AABkmLe5Evk9FF7ioA6OcgeL9kPp-PijQuAaRkmtlxVykHa2qqEFbfhBBgDt_QLvQdCDT_GxyBu9GItv7mBCKPcdHrQ_FO_2ZEIkEMO2rkLRiSVGRupEgJGzkzBD1LD7ltRO8EGZ7LFT=w408-h725-k-no',
  timezone: 'Asia/Karachi',
  open_hours: {
    Monday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours'],
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible restroom', enabled: true },
        { name: 'Wheelchair accessible seating', enabled: true },
      ],
    },
  ],
  user_reviews: [
    {
      Name: 'Qaisar Munir',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjWq6bBWZBAWri5AzUom8szJqKHxlzuqIP-iSBf0TIDkVZeQG_w=s120-c-rp-mo-br100',
      Rating: 5,
      Description:
        'I experience with guys he is proffasional and team too much proffasional. Illike arrangements',
      published_at: '2024-12-11T06:15:20.182458Z',
    },
    {
      Name: 'Mirza Jhelami',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjU1pTIKfSJYG8l5oAWD8YUqwGIvVYsIXE1_lxJOxdQkEt-_-xSu=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Highly recommend for all type of functions',
      published_at: '2022-11-15T14:24:04.174935Z',
    },
    {
      Name: 'Sohail Sheikh',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a-/ALV-UjVQk2BbOF2h4YLadVTYxiQaOTUHhCV4_s_TjMZW5j-QQ8Aa-iRG=s120-c-rp-mo-ba12-br100',
      Rating: 4,
      Description: 'Very good events planner 👌',
      published_at: '2023-07-18T06:41:53.855293Z',
    },
    {
      Name: 'Rimsha zahra Rimsha zahra',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocLMstMjw32ttF_I1eWKRisx68tJCqQjZOt0lRUq_j7sAu1qXw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      published_at: '2022-08-20T13:20:47.025794Z',
    },
    {
      Name: 'Wajeeh Ul Waqar',
      ProfilePicture:
        'https://lh3.googleusercontent.com/a/ACg8ocJkixOpgEtdYIxXggUpclPHswfUCanh1E-5O90tL-XJ3hUvNUCq=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      published_at: '2021-04-12T02:16:10.846673Z',
    },
  ],
}

useSeoMeta({
  title: 'Ishfaq Events Planner | Birthday Decorator & Wedding Planner in Rawalpindi',
  description:
    'Professional event planning and birthday decoration services in Rawalpindi. Highly rated by clients for weddings, parties, and special functions.',
  ogTitle: 'Ishfaq Events Planner | Birthday Decorator & Wedding Planner in Rawalpindi',
  ogDescription:
    'Professional event planning and birthday decoration services in Rawalpindi. Highly rated by clients for weddings, parties, and special functions.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Ishfaq Events Planner | Birthday Decorator & Wedding Planner in Rawalpindi',
  twitterDescription:
    'Professional event planning and birthday decoration services in Rawalpindi. Highly rated by clients for weddings, parties, and special functions.',
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    },
  }),
])

const brandVars = {
  '--brand': '#d97706',
  '--brand-dark': '#b45309',
  '--brand-soft': '#fef3c7',
  '--brand-ink': '#92400e',
}

const mobileMenuOpen = ref(false)
const todayWeekday = ref<string | null>(null)
const imageFailed = ref(false)

const cleanedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address
})

const telLink = computed(() => `tel:${business.phone.replace(/[^\d+]/g, '')}`)

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.address)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return `https://www.google.com/maps?q=${encodeURIComponent(business.address)}&output=embed`
})

const ratingPercentages = computed(() => {
  const counts = business.reviews_per_rating
  const total = business.review_count || 1
  return {
    5: Math.round(((counts['5'] || 0) / total) * 100),
    4: Math.round(((counts['4'] || 0) / total) * 100),
    3: Math.round(((counts['3'] || 0) / total) * 100),
    2: Math.round(((counts['2'] || 0) / total) * 100),
    1: Math.round(((counts['1'] || 0) / total) * 100),
  }
})

const filteredReviews = computed(() => {
  return business.user_reviews.filter((r) => r.Description && r.Description.trim().length > 0)
})

const accessibleAttributes = computed(() => {
  const accGroup = business.about.find((g) => g.id === 'accessibility')
  if (!accGroup) return []
  return accGroup.options.filter((o) => o.enabled)
})

onMounted(() => {
  try {
    if (business.timezone) {
      todayWeekday.value = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: business.timezone,
      }).format(new Date())
    }
  } catch {
    todayWeekday.value = null
  }
})

function formatDate(iso: string) {
  try {
    const d = new Date(iso)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}
</script>

<template>
  <div :style="brandVars" class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900 focus:shadow-md"
    >
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#" class="font-serif font-bold text-lg text-zinc-900 hover:text-(--brand) transition-colors truncate max-w-xs sm:max-w-md">
          Ishfaq Events Planner
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="telLink"
            class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-md shadow-xs transition-colors motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 text-zinc-600 hover:text-zinc-900"
          :aria-expanded="mobileMenuOpen"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-md shadow-xs transition-colors"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative py-20 lg:py-28 bg-zinc-50 border-b border-zinc-200 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                <span>{{ business.review_rating }} out of 5 · {{ business.review_count }} Google Reviews</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                Professional Event Planning & Decor in Rawalpindi
              </h1>

              <p class="text-lg text-zinc-600 text-pretty max-w-2xl">
                Highly recommended local event planning team delivering memorable weddings, birthday decorations, and corporate celebrations in Hakeemabad Marir, Rawalpindi.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-md shadow-sm transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-zinc-700 bg-white hover:bg-zinc-100 border border-zinc-300 rounded-md shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200 flex items-center gap-6 text-sm text-zinc-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-zinc-400 shrink-0" />
                  <span>{{ cleanedAddress }}</span>
                </div>
                <div v-if="todayWeekday" class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-zinc-400 shrink-0" />
                  <span>Open today (24 hours)</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md bg-white p-3 rounded-2xl shadow-md border border-zinc-200">
                <img
                  v-if="!imageFailed"
                  :src="business.thumbnail"
                  alt="Ishfaq Events Planner – Event planner"
                  width="408"
                  height="725"
                  class="w-full h-auto aspect-[4/5] object-cover rounded-xl"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  @error="imageFailed = true"
                />
                <div v-else class="w-full aspect-[4/5] bg-zinc-100 rounded-xl flex flex-col items-center justify-center text-zinc-400 p-6 text-center">
                  <UIcon name="i-lucide-party-popper" class="w-12 h-12 mb-2 text-zinc-300" />
                  <span class="text-sm font-medium text-zinc-600">Ishfaq Events Planner</span>
                  <span class="text-xs text-zinc-400 mt-1">Rawalpindi, Pakistan</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-white border-b border-zinc-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="space-y-1">
              <p class="text-xs font-medium uppercase tracking-wider text-zinc-400">Rating</p>
              <p class="text-xl font-bold text-zinc-900 flex items-center justify-center md:justify-start gap-1">
                <span>{{ business.review_rating }}</span>
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                <span class="text-xs font-normal text-zinc-500">({{ business.review_count }} reviews)</span>
              </p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-medium uppercase tracking-wider text-zinc-400">Category</p>
              <p class="text-xl font-bold text-zinc-900">Event Planner</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-medium uppercase tracking-wider text-zinc-400">Location</p>
              <p class="text-xl font-bold text-zinc-900">Rawalpindi</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-medium uppercase tracking-wider text-zinc-400">Availability</p>
              <p class="text-xl font-bold text-zinc-900">Open 24 Hours</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">About Our Services</h2>
            <p class="text-lg text-zinc-600">
              Ishfaq Events Planner operates in Rawalpindi, specializing in professional birthday decoration, wedding planning, and comprehensive event management for all types of functions.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 space-y-3">
              <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
              </div>
              <h3 class="font-bold text-lg text-zinc-900">Professional Team</h3>
              <p class="text-sm text-zinc-600">
                Clients frequently highlight our professional approach and meticulous arrangement planning for special events and celebrations.
              </p>
            </div>

            <div class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 space-y-3">
              <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-calendar" class="w-5 h-5" />
              </div>
              <h3 class="font-bold text-lg text-zinc-900">All Function Types</h3>
              <p class="text-sm text-zinc-600">
                Highly recommended for birthdays, weddings, family gatherings, and all types of public or private functions in the Rawalpindi area.
              </p>
            </div>

            <div class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 space-y-3">
              <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-accessibility" class="w-5 h-5" />
              </div>
              <h3 class="font-bold text-lg text-zinc-900">Accessible Venue</h3>
              <p class="text-sm text-zinc-600">
                Our location is equipped with wheelchair accessible seating and restrooms to ensure comfort for all attendees.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Event Planning Specialties</h2>
            <p class="text-lg text-zinc-600">
              Tailored event management services based in Hakeemabad Marir, Rawalpindi.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div class="bg-white p-6 rounded-xl border border-zinc-200 shadow-xs space-y-2">
              <h3 class="font-bold text-lg text-zinc-900">Wedding Planning</h3>
              <p class="text-sm text-zinc-600">Complete coordination and arrangement for weddings and engagement functions.</p>
            </div>
            <div class="bg-white p-6 rounded-xl border border-zinc-200 shadow-xs space-y-2">
              <h3 class="font-bold text-lg text-zinc-900">Birthday Decorators</h3>
              <p class="text-sm text-zinc-600">Creative birthday decoration setups tailored for all age groups.</p>
            </div>
            <div class="bg-white p-6 rounded-xl border border-zinc-200 shadow-xs space-y-2">
              <h3 class="font-bold text-lg text-zinc-900">All Functions</h3>
              <p class="text-sm text-zinc-600">Professional management and planning for all types of private and social functions.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Client Reviews</h2>
              <p class="text-zinc-600">
                See what our clients say about our professional arrangements and event planning services on Google.
              </p>

              <div class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 space-y-4">
                <div class="flex items-center gap-4">
                  <div class="text-4xl font-bold text-zinc-900">{{ business.review_rating }}</div>
                  <div class="space-y-1">
                    <div class="flex items-center gap-1 text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                    </div>
                    <p class="text-xs text-zinc-500">Based on {{ business.review_count }} Google reviews</p>
                  </div>
                </div>

                <div class="space-y-2 pt-2 border-t border-zinc-200">
                  <div class="flex items-center gap-3 text-xs text-zinc-600">
                    <span class="w-3">5</span>
                    <UIcon name="i-lucide-star" class="w-3 h-3 text-amber-500 fill-amber-500" />
                    <div class="flex-1 h-2 bg-zinc-200 rounded-full overflow-hidden">
                      <div class="bg-amber-500 h-full" :style="{ width: `${ratingPercentages[5]}%` }"></div>
                    </div>
                    <span class="w-8 text-right">{{ ratingPercentages[5] }}%</span>
                  </div>
                  <div class="flex items-center gap-3 text-xs text-zinc-600">
                    <span class="w-3">4</span>
                    <UIcon name="i-lucide-star" class="w-3 h-3 text-amber-500 fill-amber-500" />
                    <div class="flex-1 h-2 bg-zinc-200 rounded-full overflow-hidden">
                      <div class="bg-amber-500 h-full" :style="{ width: `${ratingPercentages[4]}%` }"></div>
                    </div>
                    <span class="w-8 text-right">{{ ratingPercentages[4] }}%</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div
                v-for="(review, index) in filteredReviews"
                :key="index"
                class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 space-y-4"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      width="40"
                      height="40"
                      class="w-10 h-10 rounded-full object-cover bg-zinc-200"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div>
                      <p class="font-bold text-sm text-zinc-900">{{ review.Name }}</p>
                      <p class="text-xs text-zinc-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-500" />
                  </div>
                </div>

                <p class="text-sm text-zinc-700 whitespace-pre-line">{{ review.Description }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Opening Hours</h2>
            <p class="text-zinc-600">We are available around the clock to support your event planning needs.</p>
          </div>

          <div class="bg-white rounded-xl border border-zinc-200 overflow-hidden shadow-xs">
            <div
              v-for="(hoursList, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-zinc-100 last:border-b-0"
              :class="{ 'bg-(--brand-soft)/50 font-semibold': todayWeekday === day }"
            >
              <span class="text-sm text-zinc-900 flex items-center gap-2">
                {{ day }}
                <span v-if="todayWeekday === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </span>
              <span class="text-sm text-zinc-600">
                {{ hoursList.join(', ') }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location -->
      <section id="contact" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Visit & Contact</h2>
            <p class="text-lg text-zinc-600">Reach out directly or visit our office in Rawalpindi.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600 mt-1">{{ cleanedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">Phone</h3>
                    <p class="text-sm text-zinc-600 mt-1">
                      <a :href="telLink" class="text-(--brand) hover:underline font-medium">{{ business.phone }}</a>
                    </p>
                  </div>
                </div>

                <div class="pt-4 border-t border-zinc-200 flex flex-col gap-3">
                  <a
                    :href="telLink"
                    class="w-full inline-flex items-center justify-center px-4 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-md shadow-xs transition-colors"
                  >
                    <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                    Call {{ business.phone }}
                  </a>
                  <a
                    :href="directionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center px-4 py-3 text-sm font-medium text-zinc-700 bg-white hover:bg-zinc-50 border border-zinc-300 rounded-md shadow-xs transition-colors"
                  >
                    <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2 text-zinc-500" />
                    Get Directions on Google Maps
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-96 rounded-xl overflow-hidden border border-zinc-200 shadow-xs">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Map showing Ishfaq Events Planner"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-12 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          <div class="md:col-span-2 space-y-4">
            <span class="font-serif text-lg font-bold text-white">Ishfaq Events Planner</span>
            <p class="text-sm text-zinc-400 max-w-sm">
              Professional event planning, wedding coordination, and birthday decoration services in Rawalpindi, Pakistan.
            </p>
          </div>

          <div class="space-y-3">
            <p class="text-xs font-semibold uppercase tracking-wider text-zinc-200">Quick Links</p>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <p class="text-xs font-semibold uppercase tracking-wider text-zinc-200">Contact</p>
            <p class="text-sm">{{ cleanedAddress }}</p>
            <p class="text-sm">
              <a :href="telLink" class="text-zinc-200 hover:text-white transition-colors">{{ business.phone }}</a>
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-zinc-500">
          <p>© {{ new Date().getFullYear() }} Ishfaq Events Planner. All rights reserved.</p>
          <a
            href="https://www.google.com/maps/place/?q=place_id:ChIJkQoAN6WU3zgRbjwrGtXmYeQ"
            target="_blank"
            rel="noopener noreferrer"
            class="hover:text-zinc-400 transition-colors"
          >
            View on Google Maps
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>
