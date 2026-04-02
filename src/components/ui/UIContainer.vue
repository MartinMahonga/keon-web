<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(
  defineProps<{
    /**
     * La balise HTML à utiliser (div, section, main, article...)
     */
    as?: string
    /**
     * Permet de surcharger les classes Tailwind par défaut
     */
    ui?: {
      base?: string
      padding?: string
      constrained?: string
    }
  }>(),
  {
    as: 'div',
    ui: () => ({}),
  },
)

const defaultUi = {
  base: 'mx-auto w-full',
  padding: 'px-4 sm:px-6 lg:px-8',
  constrained: 'max-w-7xl',
}

const classes = computed(() => {
  return [
    props.ui.base ?? defaultUi.base,
    props.ui.padding ?? defaultUi.padding,
    props.ui.constrained ?? defaultUi.constrained,
  ].join(' ')
})
</script>

<template>
  <component :is="as" :class="classes">
    <slot />
  </component>
</template>
