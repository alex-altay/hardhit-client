<template>
  <div class="relative max-w-screen h-full max-lg:overflow-hidden lg:flex lg:items-center lg:gap-4">
    <button
      type="button"
      :class="{ invisible: !canScrollLeft }"
      class="left-0 absolute top-[calc(50%-0.25rem)] z-10 max-lg:focus-visible:-outline-offset-2 max-lg:focus-visible:outline-white lg:static lg:shrink-0 lg:mt-4 size-8 cursor-pointer rounded-full"
      aria-label="Previous issue"
      @click.stop="selectPrevious"
    >
      <UiIconBack class="size-full" aria-hidden="true" />
    </button>
    <div
      ref="strip"
      class="relative flex min-w-full lg:min-w-0 lg:flex-1 gap-5 pt-4 overflow-x-auto scrollbar-none [&::-webkit-scrollbar]:hidden"
    >
      <MainIssueCard
        v-for="(issue, index) in issues"
        :key="index"
        :issue
        :is-open="isOpen && activeIndex === index"
        @toggle="select(index)"
      />
    </div>
    <button
      type="button"
      :class="{ invisible: !canScrollRight }"
      class="right-0 absolute top-[calc(50%-0.25rem)] z-10 max-lg:focus-visible:-outline-offset-2 max-lg:focus-visible:outline-white lg:static lg:shrink-0 lg:mt-4 size-8 rotate-180 cursor-pointer rounded-full"
      aria-label="Next issue"
      @click.stop="selectNext"
    >
      <UiIconBack class="size-full" aria-hidden="true" />
    </button>
  </div>
</template>

<script setup lang="ts">
const { issues } = defineProps<{ issues: Issue[] }>()

const strip = useTemplateRef('strip')
const { canScrollLeft, canScrollRight, revealItem } = useStripScroll(strip, {
  duration: PANEL_TRANSITION_MS,
})

const activeIndex = ref(0)
const isOpen = ref(false)

function toIssue(index: number) {
  activeIndex.value = index
  nextTick(() => revealItem(index))
}

function select(index: number) {
  isOpen.value = activeIndex.value === index ? !isOpen.value : true
  toIssue(index)
}

function selectNext() {
  if (!issues.length) {
    return
  }
  toIssue(Math.min(activeIndex.value + 1, issues.length - 1))
}

function selectPrevious() {
  toIssue(Math.max(activeIndex.value - 1, 0))
}
</script>
