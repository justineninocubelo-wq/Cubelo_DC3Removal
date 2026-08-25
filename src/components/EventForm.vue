<script setup>
import {ref} from 'vue'

const name = ref('')
const studentID = ref('')
const event = ref('')
const attendance = ref('')
const email = ref('')

const emit = defineEmits(['event-submitted'])
function submitEvent() {
    emit('submitEvent', {
        name: name.value,
        id: studentID.value,
        event: event.value,
        attendance: attendance.value,
        email: email.value
    })
}
</script>

<template>
    <h1>Event Form</h1>

    <label>Participant Name</label>
    <input 
        v-model = "name"
        type = text
        required
    />

    <label>Student ID</label>
    <input
        v-model = "studentID"
        type = text
        required
    />

    <label>Event</label>
    <select v-model = "event">
        <option value = "IT Week">IT Week</option>
        <option value = "Technology Summit">Technology Summit</option>
        <option value = "Student Leadership Seminar">Student Leadership Seminar</option>
    </select>

    <label>Attendance Type</label>
    <div>
        <input
            v-model = "attendance"
            type = radio
        />
        On-site

        <input
            v-model = "attendance"
            type = radio
        />
        Online
    </div>

    <label>Email</label>
    <input
        v-model = "email"
        type = email
        required
    />

    <button @click = "submitEvent">Register for Event</button>
</template>