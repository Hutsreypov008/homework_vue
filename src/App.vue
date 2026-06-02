<template>
  <div class="container">
    <h1>📝 Task Manager</h1>

    <div class="form">
      <input
        type="text"
        v-model="taskText"
        placeholder="Enter task..."
        @keyup.enter="addTask"
      />

      <select v-model="priority">
        <option value="Low">Low</option>
        <option value="Medium">Medium</option>
        <option value="High">High</option>
      </select>

      <button @click="addTask">Add Task</button>
    </div>

    <p class="summary">
      ✅ {{ doneCount }} of {{ tasks.length }} done
    </p>

    <ul>
      <li v-for="(task, index) in tasks" :key="index">
        <div class="task-left">
          <input type="checkbox" v-model="task.done" />

          <span
            :class="{ completed: task.done }"
          >
            {{ task.text }}
          </span>
        </div>

        <span
          class="badge"
          :class="{
            low: task.priority === 'Low',
            medium: task.priority === 'Medium',
            high: task.priority === 'High'
          }"
        >
          {{ task.priority }}
        </span>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const taskText = ref('')
const priority = ref('Low')
const tasks = ref([])

const doneCount = computed(() => {
  return tasks.value.filter(task => task.done).length
})

function addTask() {
  if (!taskText.value.trim()) return

  tasks.value.push({
    text: taskText.value,
    priority: priority.value,
    done: false
  })

  taskText.value = ''
  priority.value = 'Low'
}
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: 40px auto;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 0 15px rgba(0, 0, 0, 0.08);
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}

.form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input[type="text"] {
  flex: 1;
  padding: 10px;
}

select,
button {
  padding: 10px;
}

button {
  cursor: pointer;
}

.summary {
  font-weight: bold;
  margin-bottom: 15px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;

  padding: 12px;
  margin-bottom: 10px;

  border: 1px solid #ddd;
  border-radius: 8px;
}

.task-left {
  display: flex;
  align-items: center;
  gap: 10px;
}

.completed {
  text-decoration: line-through;
  color: gray;
}

.badge {
  padding: 5px 10px;
  border-radius: 999px;
  color: white;
  font-size: 12px;
  font-weight: bold;
}

.low {
  background: green;
}

.medium {
  background: orange;
}

.high {
  background: red;
}
</style>