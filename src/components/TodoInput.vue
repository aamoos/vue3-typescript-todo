<script setup lang="ts">
import { defineEmits, ref } from 'vue'

const text = ref<string>('')

// 자식에서 부모로 'add' 이벤트 보냄 (타입 지정)
const emit = defineEmits<{
  (e: 'add', value: string): void
}>()

function submit() {
  emit('add', text.value)
  text.value = ''
}
</script>

<template>
  <div style="display: flex; gap: 8px; margin: 12px 0;">
    <input
      v-model="text"
      type="text"
      placeholder="할 일을 입력하고 Enter"
      @keyup.enter="submit"
      style="flex:1; padding: 8px;"
    />
    <button @click="submit" style="padding: 8px 12px;">추가</button>
  </div>
</template>
