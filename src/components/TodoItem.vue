<script setup lang="ts">
import { defineProps, defineEmits } from 'vue'
import type { Todo } from '../types'

const props = defineProps<{
  todo: Todo
}>()

const emit = defineEmits<{
  (e: 'toggle', id: number): void
  (e: 'remove', id: number): void
}>()

function onToggle() {
  emit('toggle', props.todo.id)
}
function onRemove() {
  emit('remove', props.todo.id)
}
</script>

<template>
  <li
    :style="{
      display: 'flex',
      alignItems: 'center',
      gap: '8px',
      padding: '6px 0'
    }"
  >
    <input type="checkbox" :checked="todo.done" @change="onToggle" />
    <span :style="{ textDecoration: todo.done ? 'line-through' : 'none', flex: 1 }">
      {{ todo.text }}
    </span>
    <button @click="onRemove">삭제</button>
  </li>
</template>
