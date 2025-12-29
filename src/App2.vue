<script>
  export default{
    data(){
      return{
        fname : 'John Doe',
        stat : 'pending',
        tasks : ['Task one', 'Task two', 'Task three'],
        links : "https://google.com"
      };
    },
    methods: {
      toggleStatus(){
        if(this.stat === 'active'){
          this.stat = 'inactive';
        }else if(this.status === 'pending'){
          this.stat = 'inactive'
        }else {
          this.stat = 'active'
        }
      }
    }
  };
</script>

<template>
  <h1>{{ fname }}</h1>
  <p v-if="stat==='active'">user is active</p>
  <p v-else-if="stat ==='pending'">user is pending</p>
  <p v-else>user is inactive</p>
  <h3>Task:</h3>
  <ul>
    <li v-for="task in tasks" :key="task">{{ task }}</li>
  </ul>
  <!-- <a v-bind:href="links">click for google</a> -->
   <a :href="links">Click for Google</a>
   <br>
   <!-- <button v-on:click="toggleStatus">Change Status</button> --> 
    <button @click="toggleStatus">Change Status</button>
</template>