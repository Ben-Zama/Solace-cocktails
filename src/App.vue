<template>
  <main class="w-full overflow-x-hidden">

    <Navbar />

    <Hero />

    <Cocktails />

    <About />

    <Art />

    <Menu />

    <contact />

  </main>
</template>

<script setup>
import Navbar from './components/navbar.vue';
import Hero from './components/hero.vue';
import Cocktails from './components/cocktails.vue';
import About from './components/about.vue'
import Art from './components/art.vue';
import Menu from './components/menu.vue';
import contact from './components/contact.vue';

import gsap from 'gsap';
import { ScrollTrigger, SplitText } from 'gsap/all';

gsap.registerPlugin(ScrollTrigger, SplitText)

</script>