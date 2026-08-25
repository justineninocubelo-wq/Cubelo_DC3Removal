<script setup>
import {ref} from 'vue'
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue'

const eventData = ref(null)

function receiveEvent(data) {
  eventData.value = data
}
</script>

<template>
  <div>
      <h1>College Event Registration System</h1>

      <EventForm @event-submitted="receiveEvent" />

      <EventDisplay
        v-if="eventData"
        :enrollment="eventData"
      />
  </div>
</template>
