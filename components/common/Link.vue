<script setup lang="ts">
import type { NuxtLinkProps } from '#app';
// NuxtLink handles inherited attributes on the root component.
interface LinkProps extends /* @vue-ignore */ NuxtLinkProps {
  containerClass?: string;
  prefetch?: boolean;
  noPrefetch?: boolean;
}

const props = withDefaults(defineProps<LinkProps>(), {
  prefetch: undefined,
});
</script>

<template>
  <NuxtLink
    v-bind="
      props.noPrefetch ? { noPrefetch: true } : { prefetch: props.prefetch }
    "
    class="inline"
    :class="{ 'cursor-text text-gray-300! hover:text-gray-300!': !$attrs.to }"
  >
    <span class="inline-block min-w-0" :class="props.containerClass">
      <slot />
      <Icon
        v-if="$attrs.to && $attrs.target === '_blank'"
        name="ic:round-arrow-outward"
        size="0.75rem"
        class="ml-0.5 inline align-super"
      />
    </span>
  </NuxtLink>
</template>
