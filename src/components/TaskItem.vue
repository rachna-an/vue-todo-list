<template>
  <div class="task-card">
    <div class="d-grid">
      <h5>{{ task.title }}</h5>
      <span class="text-muted mb-2">Due Date: {{ task.dueDate }}</span>
      <span
        class="badge"
        :class="{
          'bg-secondary': task.priority === 'low',
          'bg-warning': task.priority === 'medium',
          'bg-danger': task.priority === 'high',
        }"
        >{{ task.priority }}</span
      >
    </div>

    <button @click="$emit('delete')" class="btn bg-transparent">
      <svg
        width="20px"
        height="20px"
        viewBox="0 0 24 24"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <g id="SVGRepo_bgCarrier" stroke-width="0"></g>
        <g
          id="SVGRepo_tracerCarrier"
          stroke-linecap="round"
          stroke-linejoin="round"
        ></g>
        <g id="SVGRepo_iconCarrier">
          <path
            d="M10 12V17"
            stroke="#d03e3e"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          ></path>
          <path
            d="M14 12V17"
            stroke="#d03e3e"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          ></path>
          <path
            d="M4 7H20"
            stroke="#d03e3e"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          ></path>
          <path
            d="M6 10V18C6 19.6569 7.34315 21 9 21H15C16.6569 21 18 19.6569 18 18V10"
            stroke="#d03e3e"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          ></path>
          <path
            d="M9 5C9 3.89543 9.89543 3 11 3H13C14.1046 3 15 3.89543 15 5V7H9V5Z"
            stroke="#d03e3e"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          ></path>
        </g>
      </svg>
    </button>
  </div>
</template>

<script>
  export default {
    props: ["task"],
  };
</script>

<style scoped>
  .badge {
    text-transform: capitalize;
    width: fit-content;
    padding: 0.5em 0.75em;
  }
</style>