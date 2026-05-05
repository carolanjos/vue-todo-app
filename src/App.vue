<script setup lang="ts">
import { ref, computed } from 'vue';
import type { Task } from './types/task';
import TaskList from './components/TaskList.vue';
import { title } from 'process';

const tasks = ref<Task[]>([
  {
    id: crypto.randomUUID(),
    title: 'Task 1',
    description: 'Description for Task 1',
    priority: 'high',
    status: 'todo',
    createdAt: new Date(),
  },
  {
    id: crypto.randomUUID(),
    title: 'Task 2',
    description: 'Description for Task 2',
    priority: 'medium',
    status: 'in-progress',
    createdAt: new Date(),
  },
])

const pendentes = computed(() => 
  tasks.value.filter(t => t.status !== 'done')
)
</script>

<template>
  <h1>Minhas tarefas ({{ pendentes.length }} pendentes)</h1>
  <TaskList :tasks="tasks" />
</template>
