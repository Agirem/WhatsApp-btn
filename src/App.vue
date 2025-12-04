<script setup>
import SocialFooter from './components/SocialFooter.vue'
import WhatsAppButton from './components/WhatsAppButton.vue'
</script>

<template>
  <div class="min-h-screen bg-gray-100 flex flex-col items-center p-4">
    <div class="flex-1 flex flex-col items-center justify-center gap-8">
      <WhatsAppButton 
        icon-color="#22C55E"
      />
      <WhatsAppButton 
        bg-color="#FFFFFF"
        hover-bg-color="#F3F4F6"
        text-color="#22C55E"
        icon-bg-color="#22C55E"
        icon-color="#FFFFFF"
        custom-class="border-2 border-[#22C55E]"
      />
    </div>
    <SocialFooter />
  </div>
</template>