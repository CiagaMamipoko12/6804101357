<template>
  <q-page class="q-pa-md">
    <q-form
      class="q-gutter-md"
      style="max-width: 600px; margin: auto"
      @submit="onSubmit"
      @reset="onReset"
    >
      <q-input
        filled
        v-model="name"
        label="Your name *"
        hint="Name and surname"
        lazy-rules
        :rules="[val => !!val || 'Please enter your name']"
      />

      <q-input
        filled
        type="number"
        v-model="age"
        label="Your age *"
        lazy-rules
        :rules="[
          val => val !== null && val !== '' || 'Please enter your age',
          val => val > 0 || 'Please enter a valid age'
        ]"
      />

      <q-toggle
        v-model="accept"
        label="I accept the license and terms"
      />

      <div>
        <q-btn
          label="SUBMIT"
          type="submit"
          color="primary"
        />

        <q-btn
          label="RESET"
          type="reset"
          color="primary"
          flat
          class="q-ml-sm"
        />
      </div>
    </q-form>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
import { useQuasar } from 'quasar'

const $q = useQuasar()

const name = ref('')
const age = ref(null)
const accept = ref(false)

function onSubmit() {
  if (!accept.value) {
    $q.notify({
      color: 'negative',
      message: 'Please accept the license and terms'
    })
    return
  }

  $q.notify({
    color: 'positive',
    message: 'Form submitted successfully!'
  })
}

function onReset() {
  name.value = ''
  age.value = null
  accept.value = false
}
</script>
