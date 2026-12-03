<template>
  <footer class="slide-number">
    {{ $nav.currentPage }} / {{ $nav.total }}
  </footer>
</template>

<style scoped>
.slide-number {
  position: absolute;
  right: 1.1rem;
  bottom: 0.75rem;
  z-index: 10;
  font-size: 0.75rem;
  line-height: 1;
  opacity: 0.45;
  pointer-events: none;
  font-variant-numeric: tabular-nums;
}
</style>
