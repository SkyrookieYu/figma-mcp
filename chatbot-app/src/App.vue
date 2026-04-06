<template>
  <div class="min-h-screen bg-gradient-to-b from-bg-start to-bg-end flex justify-center">
    <div class="w-[375px] min-h-screen flex flex-col relative">
      <!-- Title -->
      <div class="flex items-center justify-center gap-4 pt-16 pb-4 px-8">
        <img :src="logoImg" alt="Logo" class="w-[60px] h-[48px] object-cover" />
        <h1 class="text-deep text-[22px] font-normal m-0">全年無休的小編</h1>
      </div>

      <!-- Chat Messages -->
      <div class="flex-1 overflow-y-auto px-8 pb-4 flex flex-col gap-5" ref="chatContainer">
        <AiChatBubble>您好！我是全年無休的小編<br />有什麼可以幫你的？</AiChatBubble>

        <template v-for="(msg, i) in messages" :key="i">
          <UserChatBubble v-if="msg.type === 'user'">{{ msg.text }}</UserChatBubble>
          <AiChatBubble v-else-if="msg.type === 'ai'">{{ msg.text }}</AiChatBubble>
          <div v-else-if="msg.type === 'source'" class="ml-[60px]">
            <SourceCard :urls="msg.urls" />
          </div>
        </template>
      </div>

      <!-- Input -->
      <ChatInput @send="handleSend" />
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue'
import logoImg from '@/assets/images/book-logo.png'
import AiChatBubble from '@/components/AiChatBubble.vue'
import UserChatBubble from '@/components/UserChatBubble.vue'
import SourceCard from '@/components/SourceCard.vue'
import ChatInput from '@/components/ChatInput.vue'

const chatContainer = ref(null)

const messages = ref([
  { type: 'user', text: '請問你們的退貨政策？' },
  { type: 'ai', text: '根據我們的規定，購買7天內可以退貨' },
  { type: 'source', urls: ['www.test.com/product/return', 'www.test.com/faq/refund', 'www.test.com/policy/warranty'] },
])

async function handleSend(text) {
  messages.value.push({ type: 'user', text })
  await nextTick()
  scrollToBottom()

  setTimeout(async () => {
    messages.value.push({ type: 'ai', text: '感謝您的提問，讓我為您查詢...' })
    await nextTick()
    scrollToBottom()
  }, 800)
}

function scrollToBottom() {
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight
  }
}
</script>
