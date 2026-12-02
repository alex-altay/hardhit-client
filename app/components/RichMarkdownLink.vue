<template>
  <video
    v-if="isVideo"
    :src="href"
    :aria-label="label || undefined"
    class="w-full h-auto rounded-md"
    autoplay
    loop
    muted
    playsinline
  />
  <ProseA v-else v-bind="$attrs" :href><slot /></ProseA>
</template>

<script setup lang="ts">
import type { VNode } from 'vue'

defineOptions({ inheritAttrs: false })
const { href = '' } = defineProps<{ href?: string }>()
const slots = useSlots()

const VIDEO_EXTENSION = /\.(mp4|webm)$/i

const isVideo = computed(() => {
  if (!href) {
    return false
  }
  try {
    return VIDEO_EXTENSION.test(new URL(href, 'http://localhost').pathname)
  } catch {
    return false
  }
})

const label = computed(() => getText(slots.default?.() ?? []).trim())

function getText(nodes: VNode[]): string {
  return nodes
    .map((node) => {
      if (typeof node.children === 'string') {
        return node.children
      }
      if (Array.isArray(node.children)) {
        return getText(node.children as VNode[])
      }
      return ''
    })
    .join('')
}
</script>
