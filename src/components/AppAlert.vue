<script setup lang="ts">
import { computed, ref } from 'vue'
import IconError from '@/icons/IconError.vue'
import IconInfo from '@/icons/IconInfo.vue'
import IconSuccess from '@/icons/IconSuccess.vue'
import IconWarning from '@/icons/IconWarning.vue'

const props = defineProps({
  type: { type: String, default: 'info' },
})

const emit = defineEmits(['schließen'])

const alertType = computed(() => {
  return {
    info: 'alert-info',
    success: 'alert-success',
    warning: 'alert-warning',
    error: 'alert-error',
  }[props.type]
})

const icon = computed(()=>{
  return {
    info: IconInfo,
    success: IconSuccess,
    warning: IconWarning,
    error: IconError,
  }[props.type]
})
const closed = ref(false)
function close(){
  closed.value = true;
  emit('schließen')
}

</script>
<template>
  <div v-if="!closed" role="alert" :class="`alert ${alertType}`">
    <component :is="icon"></component>
    <span><slot></slot></span>
    <button @click="close" class="close-btn" aria-label="Close">&times;</button>
  </div>
</template>
