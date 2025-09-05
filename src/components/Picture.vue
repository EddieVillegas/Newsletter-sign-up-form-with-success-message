<script setup>
    const {src} = defineProps({
        src: String
    })
</script>

<template>
    <picture>
          <source media="(min-width:1024px)" srcset="/src/assets/img/illustration-sign-up-desktop.svg">
          <source media="(min-width:768px)" srcset="/src/assets/img/illustration-sign-up-tablet.svg">
          <img :src="src"/>
        </picture>
</template>