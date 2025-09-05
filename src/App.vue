<script setup>

  import { ref } from 'vue';

  import List from './components/List.vue';
  import Title from './components/Title.vue';
  import Button from './components/Button.vue';
  import Input from './components/Input.vue';
  import Picture from './components/Picture.vue';
  import Container from './components/Container.vue';
  import Modal from './components/Modal.vue'

  const title = "Stay updated!"
  const btn_text="Subscribe to monthly newsletter"
  const description = "Join 60,000+ product managers receiving monthly updates on:"
  const items = ['Product discovery and building what matters', 'Measuring to ensure updates are a success', 'And much more!']

  const showModal = ref(false)

  function onSubmit() {
    showModal.value = true
  }

</script>

<template>
  <Container class="md:bg-[#36384D] tex-[#36384D] h-screen md:flex md:justify-center md:items-center md:px-20 md:py-[73px]">
    <Container class="bg-white lg:p-8 md:p-10 md:rounded-[36px] max-w-[904px] lg:flex lg:flex-row-reverse" v-if="!showModal">
      <Container class="mb-10 lg:w-1/2">
        <Picture
          src="/src/assets/img/illustration-sign-up-mobile.svg">
        </Picture>
      </Container>
      <Container class="px-5 font-roboto lg:w-1/2">
        <Container>
          <Title>{{ title }}</Title>
          <p class="mb-6">{{ description }}</p>
          <List :items="items"></List>
        </Container>
        <form class="mb-6" @submit.prevent="onSubmit">
          <Input></Input>
          <Button>{{btn_text }}</Button>
        </form>
      </Container>
    </Container>
    <Modal v-else></Modal>
  </Container>
</template>
