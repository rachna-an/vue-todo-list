<template>
  <Teleport to="body">
    <div v-if="show" class="modal show d-block custom-backdrop">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title">{{ title }}</h5>
            <button
              type="button"
              class="btn-close"
              data-bs-dismiss="modal"
              aria-label="Close"
              @click="$emit('close')"
            ></button>
          </div>

          <div class="modal-body">
            <slot name="body"></slot>
          </div>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script>
  export default {
    props: ["title", "show"],
    emits: ["close"],
  };
</script>