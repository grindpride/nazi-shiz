<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

defineProps<{
  first: string
  second: string
  caption?: string
}>()

const { clicks } = useNav()
const showSecond = computed(() => (clicks.value ?? 0) >= 1)
</script>

<template>
  <div class="photo-swap" :class="{ 'photo-swap--captioned': !!caption }">
    <span v-click class="photo-swap__click">.</span>

    <div class="photo-swap__frame">
      <img
        :src="first"
        class="photo-swap__img rounded"
        :class="{ 'photo-swap__img--hidden': showSecond }"
        alt=""
      >
      <img
        :src="second"
        class="photo-swap__img rounded"
        :class="{ 'photo-swap__img--hidden': !showSecond }"
        alt=""
      >
    </div>

    <div v-if="caption" class="photo-swap__caption text-xs opacity-60 text-center px-2" v-html="caption" />
  </div>
</template>

<style scoped>
.photo-swap {
  position: absolute;
  inset: 4% 8%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 0;
}

.photo-swap--captioned {
  inset: 4% 6% 2%;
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
}

.photo-swap__img {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  object-fit: contain;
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
</style>
