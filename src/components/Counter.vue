<script setup lang="ts">
import { defineProps, defineEmits } from 'vue'

const props = defineProps<{
  count: number
  step?: number
}>()

const emit = defineEmits<{
  (e: 'update:count', value: number): void
}>()

const step = props.step ?? 1

function inc() {
  emit('update:count', props.count + step)
}
function dec() {
  emit('update:count', props.count - step)
}
</script>

<template>
  <div style="display:flex; align-items:center; gap:8px;">
    <button @click="dec">-{{ step }}</button>
    <span style="min-width: 40px; text-align: center;">{{ count }}</span>
    <button @click="inc">+{{ step }}</button>
  </div>
</template>
