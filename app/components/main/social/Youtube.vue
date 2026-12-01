<template>
  <div v-if="youtube">
    <NuxtLink
      :to="youtube.link"
      target="_blank"
      aria-label="Hard Hit Magazine on YouTube (opens in new tab)"
      class="group block [overflow-anchor:none]"
    >
      <div class="mb-8 flex flex-row items-center justify-center">
        <UiIconYoutube
          class="mr-2 w-8 h-auto lg:mr-3 lg:w-12 transition-colors group-hover:text-brand-primary group-focus-visible:text-brand-primary hover-hop"
          aria-hidden="true"
        />
        <p class="font-bold lg:text-[2.5rem] lg:leading-tight">Youtube</p>
      </div>
      <div class="w-full p-5 bg-elevated dark:bg-[#141414]">
        <div class="mb-8 rounded-2xl overflow-hidden isolate">
          <NuxtImg
            :src="getMediaLink(youtube.banner)"
            class="block w-full aspect-6/1 object-cover object-left hover-zoom"
            format="webp"
            sizes="xs:100vw sm:100vw md:100vw lg:100vw xl:1180px"
            alt=""
          />
        </div>
        <div class="flex flex-row gap-6">
          <UAvatar
            class="h-20 w-20 sm:h-40 sm:w-40"
            :src="getMediaLink(youtube.logo)"
            sizes="160px"
            format="webp"
            alt=""
          />
          <div class="flex flex-col justify-between">
            <div class="text-2xl font-bold">Hard Hit Magazine</div>
            <div class="flex flex-row flex-wrap">
              <span class="mr-1 font-bold">@HardHitMag</span>
              <span class="mr-1"
                >•&nbsp;{{ formatCount(youtube.subscribersCount, 'subscriber') }}</span
              >
              <span>•&nbsp;{{ formatCount(youtube.videosCount, 'video') }}</span>
            </div>
            <div>{{ youtube.description }}</div>
            <div class="mb-2 text-blue-600 dark:text-blue-300">hardhit.de</div>
            <div
              class="h-10 w-30 flex items-center justify-center bg-white rounded-3xl text-black transition-colors group-hover:bg-brand-primary group-hover:text-white group-focus-visible:bg-brand-primary group-focus-visible:text-white hover-hop"
            >
              Subscribe
            </div>
          </div>
        </div>
      </div>
    </NuxtLink>
  </div>
</template>

<script setup lang="ts">
const { findOne } = useStrapi()

const youtube = await useStrapiData(
  'youtube',
  () =>
    findOne<Youtube>('youtube', '', {
      populate: { banner: { fields: ['url'] }, logo: { fields: ['url'] } },
    }),
  {
    optional: true,
  },
)
</script>
