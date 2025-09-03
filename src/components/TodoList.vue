<script setup lang="ts">
import { defineProps, defineEmits } from 'vue'
import type { Todo } from '../types'
import TodoItem from './TodoItem.vue'

const props = defineProps<{
  todos: Todo[]
}>()

const emit = defineEmits<{
  (e: 'toggle', id: number): void
  (e: 'remove', id: number): void
}>()
</script>

<template>
  <ul style="list-style: none; padding: 0; margin: 0;">
    <TodoItem
      v-for="t in todos"
      :key="t.id"
      :todo="t"
      @toggle="emit('toggle', $event)"
      @remove="emit('remove', $event)"
    />
  </ul>
</template>
