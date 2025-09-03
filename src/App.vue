<script setup lang="ts">
import { ref, computed } from 'vue'
import type { Todo } from './types'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'
import Counter from './components/Counter.vue'

const todos = ref<Todo[]>([])
let nextId = 1

function addTodo(text: string) {
  if (!text.trim()) return
  todos.value.push({ id: nextId++, text: text.trim(), done: false })
}

function toggleTodo(id: number) {
  const t = todos.value.find(t => t.id === id)
  if (t) t.done = !t.done
}

function removeTodo(id: number) {
  todos.value = todos.value.filter(t => t.id !== id)
}

const remaining = computed(() => todos.value.filter(t => !t.done).length)

// Counter v-model 예제
const count = ref<number>(0)
</script>

<template>
  <main style="max-width: 680px; margin: 40px auto; padding: 16px;">
    <h1>Vue 3 + TS 연습</h1>

    <!-- To-Do List -->
    <section style="margin-top: 24px;">
      <h2>To-Do List</h2>
      <!-- 커스텀 v-model (modelValue / update:modelValue) -->
      <TodoInput @add="addTodo" />
      <TodoList
        :todos="todos"
        @toggle="toggleTodo"
        @remove="removeTodo"
      />
      <p>남은 할 일: <strong>{{ remaining }}</strong></p>
    </section>

    <hr style="margin: 32px 0;" />

    <!-- Counter -->
    <section>
      <h2>Counter</h2>
      <!-- v-model:count 로 양방향 바인딩 + props 로 step 전달 -->
      <Counter v-model:count="count" :step="2" />
      <p>부모가 들고 있는 count: <strong>{{ count }}</strong></p>
    </section>
  </main>
</template>

<style scoped>
h1 { margin-bottom: 8px; }
</style>
