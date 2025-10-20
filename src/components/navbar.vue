<template>
  <nav
    class="fixed w-full py-5 flex flex-col items-center gap-5 md:flex-row md:justify-between md:px-10 lg:px-10 z-50"
  >
    <div class="flex items-center">
      <a href="#hero" class="flex items-center gap-2">
        <img src="/images/logo.png" alt="" />
        <p class="mt-2 text-3xl font-modern-negra">Solace</p>
      </a>
    </div>

    <ul class="w-full flex justify-evenly md:justify-center md:gap-5 md:w-max">
      <li v-for="item in navLinks" :key="item">
        <a class="hover:text-yellow" :href="item.id">{{ item.title }}</a>
      </li>
    </ul>
  </nav>
</template>

<script setup>
import { onMounted } from "vue";
import gsap from "gsap";

onMounted(() => {
  const navTween = gsap.timeline({
    scrollTrigger: {
      trigger: "nav",
      start: "bottom top",
    },
  });
  navTween.fromTo(
    "nav",
    { backgroundColor: "transparent" },
    {
      backgroundColor: "#00000050",
      backdropFilter: "blur(5px)",
      duration: 1,
      ease: "power1.inOut",
    }
  );
});

const navLinks = [
  { id: "#cocktails", title: "Cocktails" },
  { id: "#about", title: "About Us" },
  { id: "#art", title: "The Art" },
  { id: "#contact", title: "Contact" },
];
</script>