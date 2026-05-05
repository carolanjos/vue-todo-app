<script setup lang="ts">
import type { Task } from '../types/task';

const props = defineProps<{
  tasks: Task[];
}>()
</script>

<template>
  <ul>
    <li v-for="task in tasks" :key="task.id">
      {{ task.title }} - {{ task.priority }} - {{ task.status }} - {{ task.createdAt }}
    </li>
  </ul>
</template>
