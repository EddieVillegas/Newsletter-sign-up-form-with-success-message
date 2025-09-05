<script setup>
    const EMAIL_ADDRESS="Email address"
    const VALID_EMAIL_REQUIRED="Valid email required"
</script>

<template>
    <div class="mb-4">
        <label class="text-[#36384D] font-bold block">{{ EMAIL_ADDRESS }}</label>
        <input
            type="email"
            placeholder="email@company.com" 
            class="rounded-lg px-6 py-4 w-full border-1 border-[#FFF] mb-6 focus:invalid:bg-red-100 invalid:text-red-900 text-black peer"
        />
        <label class="text-red-600 float-right block invisible peer-invalid:visible">{{ VALID_EMAIL_REQUIRED }}</label>
    </div>
</template>