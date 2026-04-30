<script setup>
defineProps({
    judul: String,
    deskripsi: String,
})
</script>

<template>
    <div class="card">
        <h3>{{ judul }}</h3>
        <p>{{ deskripsi }}</p>
    </div>
</template>