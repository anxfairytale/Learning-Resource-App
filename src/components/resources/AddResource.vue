<template>
  <base-dialog v-if="inputIsInvalid" title="Invalid Input" @close="confirmError"> 
    <template #default>
        <p>Unfortunately at least 1 input is invalid</p>
        <p> Please check all inputs</p>
    </template>
    <template #actions>
        <base-button @click="confirmError">Okay</base-button>
    </template>
</base-dialog>
  <base-card>
    <form @submit.prevent="submitData">
      <div class="form-controls">
        <label for="title">Title</label>
        <input id="title" type="text" name="title" v-model="title" />
      </div>
      <div class="form-controls">
        <label for="description">Description</label>
        <textarea
          id="description"
          name="description"
          rows="3"
          v-model="description"
        ></textarea>
      </div>
      <div class="form-controls">
        <label for="link">Link</label>
        <input id="link" type="url" name="link" v-model="link" />
      </div>
      <div>
        <base-button type="submit">Add Resource</base-button>
      </div>
    </form>
  </base-card>
</template>
<script>
export default {
  inject: ['addResource'],
  data() {
    return {
      title: '',
      description: '',
      link: '',
      inputIsInvalid: false,
    };
  },
  methods: {
    submitData() {
      if (
        this.title.trim() === '' ||
        this.description.trim() === '' ||
        this.link.trim() === ''
      ) {
        this.inputIsInvalid = true;
        return;
      }
      this.addResource(this.title, this.description, this.link);
    },
    confirmError(){
        this.inputIsInvalid=false;
    }
  },
};
</script>
<style scoped>
label {
  font-weight: bold;
  display: block;
  margin-bottom: 0.5rem;
}
input,
textarea {
  display: block;
  width: 100%;
  font: inherit;
  padding: 0.15rem;
  border: 1px solid #ccc;
}
input:focus,
textarea:focus {
  outline: none;
  border-color: #3a0061;
  background-color: #f7ebff;
}
.form-control {
  margin: 1rem 0;
}
</style>