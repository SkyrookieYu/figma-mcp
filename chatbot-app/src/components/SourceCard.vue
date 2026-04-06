<template>
  <div
    class="bg-white border border-deep rounded-[30px] shadow-[0px_4px_10px_0px_rgba(53,57,250,0.2)] overflow-hidden cursor-pointer transition-all duration-300"
    @click="expanded = !expanded"
  >
    <div class="flex items-center justify-center gap-2.5 px-6 py-3">
      <span class="text-deep text-base text-center leading-[26px]">查看來源</span>
      <svg
        class="w-4 h-3 transition-transform duration-300"
        :class="{ 'rotate-180': expanded }"
        viewBox="0 0 16 12"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <path d="M8 0L16 12H0L8 0Z" fill="#4765BF" />
      </svg>
    </div>
    <div
      class="grid transition-all duration-300"
      :class="expanded ? 'grid-rows-[1fr]' : 'grid-rows-[0fr]'"
    >
      <div class="overflow-hidden">
        <hr class="border-deep/30 mx-4" />
        <div class="px-5 py-3 flex flex-col gap-1.5">
          <div v-for="(link, index) in urls" :key="index" class="flex items-baseline gap-1.5">
            <span class="text-deep text-base font-medium shrink-0">{{ index + 1 }}.</span>
            <a
              :href="'https://' + link"
              target="_blank"
              class="text-text text-base underline break-all"
              @click.stop
            >
              {{ link }}
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  urls: {
    type: Array,
    default: () => ['www.test.com/product/return']
  }
})

const expanded = ref(false)
</script>
