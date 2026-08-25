<script setup>
    defineProps({
        event: Object
    })
</script>

<template>
    <div>
        <h2>Event Registration</h2>

        <p><b>Participant Name:</b> {{ event.name }}</p>

        <p><b>Student ID:</b> {{ event.studentId }}</p>

        <p><b>Event:</b> {{ event.event }}</p>

        <p><b>Attendance Type:</b> {{ event.attendance }}</p>

        <p><b>Email:</b> {{ event.email }}</p>
    </div>
</template>