<script setup>
    const {items} = defineProps({
        items: {
            type: Array,
            required: true
        }
    })
</script>

<template>
    <ul class="list-image-[url('src/assets/img/icon-list.svg')] list-inside mb-10 marker:m-10">
        <li
            key="item"
            v-for="item in items" 
        >
            {{ item }}
        </li>
    </ul>
</template>