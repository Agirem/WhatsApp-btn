<script setup>
import { ref, onMounted, nextTick } from 'vue'
import { gsap } from 'gsap'

const props = defineProps({
  customClass: {
    type: String,
    default: ''
  },
  bgColor: {
    type: String,
    default: '#22C55E'
  },
  hoverBgColor: {
    type: String,
    default: '#16A34A'
  },
  textColor: {
    type: String,
    default: 'white'
  },
  iconBgColor: {
    type: String,
    default: 'white'
  },
  iconColor: {
    type: String,
    default: 'black'
  }
})

const whatsappLink = 'https://wa.me/682426078?text=Bonjour'

const whatsappButton = ref(null)
const buttonIcon = ref(null)
const buttonText = ref(null)

onMounted(() => {
  nextTick(() => {
    if (whatsappButton.value && buttonIcon.value && buttonText.value) {
      const iconWidth = buttonIcon.value.offsetWidth
      const textWidth = buttonText.value.offsetWidth
      const gap = 8
      // Push icon further (117% of text width)
      const finalX = textWidth * 1.17 + gap
      const textShiftX = -(iconWidth + gap)
      
      gsap.set(buttonIcon.value, {
        x: 0,
        zIndex: 10
      })
      
      gsap.set(buttonText.value, {
        x: 0,
        zIndex: 1
      })
      
      whatsappButton.value.addEventListener('mouseenter', () => {
        gsap.to(buttonIcon.value, {
          x: finalX,
          duration: 0.4,
          ease: 'power2.out'
        })
        
        gsap.to(buttonText.value, {
          x: textShiftX,
          duration: 0.4,
          ease: 'power2.out'
        })
      })
      
      whatsappButton.value.addEventListener('mouseleave', () => {
        gsap.to(buttonIcon.value, {
          x: 0,
          duration: 0.3,
          ease: 'power2.in'
        })
        
        gsap.to(buttonText.value, {
          x: 0,
          duration: 0.3,
          ease: 'power2.in'
        })
      })
    }
  })
})
</script>

<template>
  <a 
    ref="whatsappButton"
    :href="whatsappLink" 
    target="_blank" 
    :class="['px-4 sm:px-6 py-3 sm:py-3.5 rounded-full inline-flex items-center justify-center sm:justify-start gap-2 transition-all duration-300 relative overflow-hidden', props.customClass]"
    :style="{
      backgroundColor: props.bgColor,
      color: props.textColor
    }"
    @mouseenter="props.hoverBgColor && ($event.target.style.backgroundColor = props.hoverBgColor)"
    @mouseleave="props.hoverBgColor && ($event.target.style.backgroundColor = props.bgColor)"
  >
    <div ref="buttonIcon" :style="{ backgroundColor: props.iconBgColor }" class="w-6 h-6 sm:w-7 sm:h-7 rounded-full flex items-center justify-center flex-shrink-0 relative">
      <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path :stroke="props.iconColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" d="M3.33334 8H12.6667"/>
        <path :stroke="props.iconColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" d="M8 3.33331L12.6667 8L8 12.6666"/>
      </svg>
    </div>
    <span ref="buttonText" class="text-sm sm:text-base font-medium whitespace-nowrap">Démarrer sur WhatsApp</span>
  </a>
</template>

