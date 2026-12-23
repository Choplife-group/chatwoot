<script setup>
import { computed } from 'vue';
import { useStore } from 'vuex';

defineProps({
  title: { type: String, required: true },
  subtitle: { type: String, default: '' },
  hasErrored: { type: Boolean, default: false },
});

const LOCKUP_LOGO = '/brand-assets/chopwin_lockup.svg';

const store = useStore();
const globalConfig = computed(() => store.getters['globalConfig/get']);
</script>

<template>
  <main
    class="flex flex-col items-center justify-center w-full min-h-screen px-4 py-12 bg-n-background"
  >
    <section
      class="grid w-full max-w-md overflow-hidden bg-white md:max-w-4xl md:grid-cols-2 dark:bg-n-solid-2 rounded-3xl sm:shadow-lg"
      :class="{ 'animate-wiggle': hasErrored }"
    >
      <div class="flex items-center justify-center p-8 md:p-12 bg-n-brand">
        <img
          :src="LOCKUP_LOGO"
          :alt="globalConfig.installationName"
          class="w-auto h-40 md:h-72"
        />
      </div>
      <div class="flex flex-col justify-center gap-8 p-6 sm:p-10">
        <div>
          <h2 class="text-3xl font-bold uppercase font-heading text-n-slate-12">
            {{ title }}
          </h2>
          <p v-if="subtitle" class="mt-1 text-sm text-n-slate-11">
            {{ subtitle }}
          </p>
          <slot name="belowSubtitle" />
        </div>
        <slot />
      </div>
    </section>
  </main>
</template>
