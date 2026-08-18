<script setup>
    import { onMounted, ref } from 'vue';
    const Fname = ref('John Doe');
    const stat = ref('active');
    const tasks = ref(['Task one', 'Task two', 'Task three']);
    const newTask = ref('');
    const toggleStatus = () => {
        if(stat.value === 'active'){
            stat.value = 'pending';
        } else if (stat.value === 'pending'){
            stat.value = 'inactive';
        } else {
            stat.value = 'active';
        }
    };
    const addTask = () => {
        if(newTask.value.trim()!==''){
            tasks.value.push(newTask.value);
            newTask.value='';
        }
    }
    const deleteTask = (index) => {
        tasks.value.splice(index,1);
    }
    onMounted( async () => {
        try {
            const response = await fetch('https://jsonplaceholder.typicode.com/todos');
            const data = await response.json();
            tasks.value = data.map((task)=> task.title);
        } catch (error) {
            console.log('error fetching tasks');
        }
    });
</script>

<template>
  <h1>{{ Fname }}</h1>
  <p v-if="stat==='active'">user is active</p>
  <p v-else-if="stat ==='pending'">user is pending</p>
  <p v-else>user is inactive</p>

  <form @submit.prevent="addTask">
    <label for="newTask">AddTask</label>
    <input type="text"id="newTask"name="newTask" v-model="newTask">
    <button type="submit">Submit</button>
  </form>

  <h3>Task:</h3>
  <ul>
    <li v-for="(task,index) in tasks" :key="task">
        <span>
            {{ task }}
        </span>
        <button @click="deleteTask(index)">x</button>
    </li>
  </ul>
  <br>
   <!-- <button v-on:click="toggleStatus">Change Status</button> --> 
    <button @click="toggleStatus">Change Status</button>
</template>