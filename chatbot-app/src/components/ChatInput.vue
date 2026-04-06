<template>
  <div class="flex items-center gap-4 px-8 py-4">
    <div class="flex-1 relative">
      <input
        v-model="message"
        type="text"
        placeholder="請輸入問題"
        class="w-full h-[52px] bg-white rounded-[30px] px-6 text-base text-text placeholder:text-grey outline-none border border-transparent focus:border-red-500"
        @keyup.enter="send"
      />
    </div>
    <button
      class="w-[52px] h-[52px] shrink-0 rounded-full overflow-hidden"
      @click="send"
    >
      <img :src="sendImg" alt="Send" class="w-full h-full" />
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import sendImg from '@/assets/images/send-button.svg'

const emit = defineEmits(['send'])
const message = ref('')

function send() {
  if (!message.value.trim()) return
  emit('send', message.value.trim())
  message.value = ''
}
</script>
