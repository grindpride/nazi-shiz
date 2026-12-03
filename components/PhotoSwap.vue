<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const props = defineProps<{
  first: string
  second: string
  third?: string
  caption?: string
  /** After revealing `second`, next click crop-zooms into bottom-left (2×). */
  shrink?: boolean
}>()

const { clicks } = useNav()
const step = computed(() => clicks.value ?? 0)

function asset(src?: string) {
  if (!src)
    return ''
  const base = import.meta.env.BASE_URL || '/'
  if (base === '/' || !src.startsWith('/') || src.startsWith(base))
    return src
  return `${base.replace(/\/$/, '')}${src}`
}

const showFirst = computed(() => step.value < 1)
const showSecond = computed(() => {
  if (step.value < 1)
    return false
  if (props.shrink)
    return true
  if (props.third)
    return step.value < 2
  return true
})
const showThird = computed(() => !!props.third && !props.shrink && step.value >= 2)
const showCaption = computed(() => !!props.caption && showSecond.value && !showThird.value && !(props.shrink && step.value >= 2))
const isZoomed = computed(() => !!props.shrink && step.value >= 2)
</script>

<template>
  <div
    class="photo-swap"
    :class="{ 'photo-swap--captioned': showCaption }"
  >
    <span v-click class="photo-swap__click">.</span>
    <span v-if="third || shrink" v-click class="photo-swap__click">.</span>

    <div
      class="photo-swap__frame"
      :class="{ 'photo-swap__frame--zoomed': isZoomed }"
    >
      <img
        :src="asset(first)"
        class="photo-swap__img rounded"
        :class="{ 'photo-swap__img--hidden': !showFirst }"
        alt=""
      >
      <img
        :src="asset(second)"
        class="photo-swap__img rounded"
        :class="{
          'photo-swap__img--hidden': !showSecond,
          'photo-swap__img--crop-zoom': isZoomed,
        }"
        alt=""
      >
      <img
        v-if="third"
        :src="asset(third)"
        class="photo-swap__img rounded"
        :class="{ 'photo-swap__img--hidden': !showThird }"
        alt=""
      >
    </div>

    <div
      v-if="caption"
      class="photo-swap__caption text-xs opacity-60 text-center px-2"
      :class="{ 'photo-swap__caption--hidden': !showCaption }"
      v-html="caption"
    />
  </div>
</template>

<style scoped>
.photo-swap {
  position: absolute;
  /* Was 4% 8% — pull in ~20% more of the available box */
  inset: 1% 2%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 0;
}

.photo-swap--captioned {
  inset: 1% 2% 0.5%;
}

.photo-swap__click {
  position: absolute;
  width: 1px;
  height: 1px;
  opacity: 0;
  pointer-events: none;
}

.photo-swap__frame {
  position: relative;
  flex: 1 1 auto;
  min-height: 0;
  width: 100%;
  overflow: visible;
}

.photo-swap__frame--zoomed {
  overflow: hidden;
  border-radius: 0.5rem;
}

.photo-swap__img {
  position: absolute;
  top: 50%;
  left: 50%;
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  object-fit: contain;
  transform: translate(-50%, -50%) scale(1);
  transform-origin: left bottom;
  transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
}

/* Same place and box — only scale content toward bottom-left */
.photo-swap__img--crop-zoom {
  transform: translate(-50%, 10%) scale(2.5);
  transform-origin: left bottom;
}

.photo-swap__img--hidden {
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
}

.photo-swap__caption {
  flex: 0 0 auto;
  margin-top: 0.6rem;
  line-height: 1.35;
}

.photo-swap__caption--hidden {
  opacity: 0;
  visibility: hidden;
}
</style>
