<template>
  <div class="flex items-start gap-2">
    <img
      :src="robotImg"
      alt="AI"
      class="w-[52px] h-[52px] shrink-0"
    />
    <div class="bg-white rounded-bl-[30px] rounded-br-[30px] rounded-tl-[30px] px-6 py-3 max-w-[210px]">
      <p class="text-text text-base leading-[26px]">
        <slot />
      </p>
    </div>
  </div>
</template>

<script setup>
import robotImg from '@/assets/images/robot.png'
</script>
