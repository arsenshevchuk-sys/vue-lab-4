<script setup lang="ts">
    import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
    <header>
        <div class="max-w-4xl mx-auto">
            <nav class="p-4 bg-gray-100 rounded-b-lg shadow-md">
                <RouterLink to="/" class="px-2 py-1 hover:bg-gray-200 rounded">Home</RouterLink>
                <RouterLink to="/about" class="px-2 py-1 hover:bg-gray-200 rounded">About</RouterLink>
                <RouterLink to="/contact" class="px-2 py-1 hover:bg-gray-200 rounded">Contact</RouterLink>
            </nav>
        </div>
    </header>

    <main class="max-w-4xl mx-auto mt-5">
        <RouterView />
    </main>
</template>