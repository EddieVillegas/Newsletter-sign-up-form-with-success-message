<script setup>
    import Button from './Button.vue';

    const text = "Dismiss message"
</script>

<template>
    <section class="bg-white rounded-4xl p-16 max-w-[504px]">
        <img src="/src/assets/img/icon-success.svg" alt="icon success" class="mb-8">
        <h1 class="text-6xl text-[#242742] mb-8 font-bold">Thanks for subscribing!</h1>
        <p class="mb-8">A confirmation email has been sent to <span class="font-bold">ash@loremcompany.com</span>. 
            Please open it and click the button inside to confirm your subscription.
        </p>
        <Button>
            {{ text }}
        </Button>
    </section>
</template>