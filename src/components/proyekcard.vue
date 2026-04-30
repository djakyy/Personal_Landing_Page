<script setup>
defineProps({
    judul: String,
    deskripsi: String,
    teknologi: String,
})
</script>
<template>
    <div class="card proyek-card">
        <span>{{ teknologi }}</span>
        <h3>{{ judul }}</h3>
        <p>{{ deskripsi }}</p>
    </div>
</template>