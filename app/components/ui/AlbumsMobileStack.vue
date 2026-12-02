<template>
  <div v-if="frontAlbum && backAlbum">
    <button
      type="button"
      class="relative block aspect-square w-full cursor-pointer perspective-[1600px] focus-visible:outline-offset-4"
      :aria-label="
        isFlipped
          ? `${backAlbum.band} — ${backAlbum.album}: next album`
          : `${frontAlbum.band} — ${frontAlbum.album}: flip to info`
      "
      @click="onAlbumClick"
    >
      <span
        class="relative block size-full transform-3d shadow-lifted transition-transform duration-600 ease-in-out motion-reduce:transition-none"
        :style="{ transform: `rotateY(${-halfTurnsCounter * 180}deg)` }"
      >
        <NuxtImg
          :src="getMediaLink(frontAlbum.cover)"
          :alt="`${frontAlbum.band} — ${frontAlbum.album}`"
          class="absolute inset-0 size-full object-cover backface-hidden"
          sizes="xs:100vw sm:640px"
          format="webp"
          loading="lazy"
        />
        <UiAlbumBackSide :album="backAlbum" class="absolute inset-0 backface-hidden rotate-y-180" />
      </span>
      <NuxtImg
        v-if="nextAlbum"
        :src="getMediaLink(nextAlbum.cover)"
        alt=""
        class="pointer-events-none absolute size-px opacity-0"
        sizes="xs:100vw sm:640px"
        format="webp"
        loading="lazy"
        aria-hidden="true"
      />
    </button>
    <div class="mt-4 flex flex-row justify-between">
      <button
        type="button"
        class="flex flex-row items-center cursor-pointer text-muted transition-colors duration-300 hover:text-brand-primary focus-visible:text-brand-primary motion-reduce:transition-none"
        @click="onPreviousClick"
      >
        <UiIconBack class="inline mr-1.5 w-3.5 h-3.5" aria-hidden="true" />
        <span class="font-bold">Previous<span class="sr-only"> album</span></span>
      </button>
      <button
        type="button"
        class="flex flex-row items-center cursor-pointer text-muted transition-colors duration-300 hover:text-brand-primary focus-visible:text-brand-primary motion-reduce:transition-none"
        @click="onAlbumClick"
      >
        <span class="font-bold">Next<span class="sr-only"> album</span></span>
        <UiIconBack class="inline ml-1.5 w-3.5 h-3.5 rotate-180" aria-hidden="true" />
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{ albums: TopAlbum[] }>()

const frontIndex = ref(0)
const backIndex = ref(0)
const halfTurnsCounter = ref(0)

const isFlipped = computed(() => Math.abs(halfTurnsCounter.value % 2) === 1)
const frontAlbum = computed(() => props.albums[frontIndex.value])
const backAlbum = computed(() => props.albums[backIndex.value])
const nextAlbum = computed(() => props.albums[(frontIndex.value + 1) % props.albums.length])

function onAlbumClick() {
  if (isFlipped.value) {
    frontIndex.value = (backIndex.value + 1) % props.albums.length
  } else {
    backIndex.value = frontIndex.value
  }
  halfTurnsCounter.value++
}

function onPreviousClick() {
  if (isFlipped.value) {
    frontIndex.value = backIndex.value
  } else {
    backIndex.value = (frontIndex.value - 1 + props.albums.length) % props.albums.length
  }
  halfTurnsCounter.value--
}
</script>
