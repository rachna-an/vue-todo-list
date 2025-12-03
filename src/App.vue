<template>
  <div class="container my-4">
    <div class="text-center">
      <h1 class="title mb-3">To-do List</h1>
      <button class="btn btn-primary mb-3" @click="showModal = true">
        + Add Task
      </button>
    </div>

    <Modal title="Add Task" :show="showModal" @close="showModal = false">
      <template #body>
        <form @submit.prevent="addTask">
          <div class="mb-3">
            <label for="taskName" class="form-label">Title</label>
            <input
              type="text"
              class="form-control"
              placeholder="Task title"
              v-model="formData.title"
            />
          </div>

          <div class="mb-3">
            <label class="form-label">Due Date</label>
            <input
              type="date"
              class="form-control"
              v-model="formData.dueDate"
            />
          </div>

          <div class="mb-3">
            <label class="form-label">Priority</label>
            <select class="form-select" v-model="formData.priority">
              <option value="" disabled>Choose Priority</option>
              <option value="low">Low</option>
              <option value="medium">Medium</option>
              <option value="high">High</option>
            </select>
          </div>

          <button type="submit" class="btn btn-primary w-100">Add Task</button>
        </form>
      </template>
    </Modal>

    <TaskItem
      v-for="t in tasks"
      :key="t.id"
      :task="t"
      @delete="deleteTask(t.id)"
    />
  </div>
</template>

<script>
  import Modal from "./components/Modal.vue";
  import TaskItem from "./components/TaskItem.vue";
  export default {
    components: { Modal, TaskItem },
    data() {
      return {
        showModal: false,
        formData: {
          title: "",
          dueDate: "",
          priority: "",
        },
        tasks: [],
      };
    },

    methods: {
      addTask() {
        // Validation
        if (
          !this.formData.title ||
          !this.formData.dueDate ||
          !this.formData.priority
        ) {
          alert("Please fill in all fields.");
          return;
        }

        // Add new task to Tasks (array)
        this.tasks.push({
          id: Date.now(),
          title: this.formData.title,
          dueDate: this.formData.dueDate,
          priority: this.formData.priority,
        });

        // Clear form data
        this.formData.title = "";
        this.formData.dueDate = "";
        this.formData.priority = "";

        // Close modal
        this.showModal = false;
      },

      deleteTask(id){
        this.tasks = this.tasks.filter(t => t.id !== id);
      }
    },
  };
</script>