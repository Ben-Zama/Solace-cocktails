<template>
  <div id="art">
    <div class="container mx-auto h-full pt-20">
      <h2 class="will-fade">The ART</h2>
    </div>

    <div class="content">
      <ul class="space-y-4 will-fade">
        <li
          class="flex items-center gap-2"
          v-for="item in goodLists"
          :key="item"
        >
          <img src="/images/check.png" alt="check" />
          <p>{{ item }}</p>
        </li>
      </ul>

      <div class="cocktail-img">
        <img
          class="abs-center masked-img size-full object-contain"
          src="/images/under-img.jpg"
        />
      </div>

      <ul class="space-y-4 will-fade">
        <li
          class="flex items-center justify-start gap-2"
          v-for="item in featureLists"
          :key="item"
        >
          <img src="/images/check.png" alt="check" />
          <p class="md:w-fit w-60">{{ item }}</p>
        </li>
      </ul>
    </div>

    <div class="masked-container">
      <h2 class="will-fade">Sip-worthy Perfection</h2>
      <div id="masked-content">
        <h3>Made with Craft, Poured with Passion</h3>
        <p>
          This isn’t just a drink. It’s a carefully crafted moment made just for
          you.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { onMounted } from "vue";
import gsap from "gsap";

onMounted(() => {
  const startValue = window.innerWidth < 767 ? "top 20%" : "top top";
  const maskTimeline = gsap.timeline({
    scrollTrigger: {
      trigger: "#art",
      start: startValue,
      end: "bottom center",
      scrub: 1.3,
      pin: true,
    },
  });
  maskTimeline
    .to(".will-fade", {
      opacity: 0,
      stagger: 0.5,
      ease: "power1.inOut",
    })
    .to(".masked-img", {
      scale: 1.5,
      maskPosition: "center",
      maskSize: "400%",
      duration: 1,
      ease: "power1.inOut",
    })
    .to("#masked-content", {
      opacity: 1,
      duration: 1,
      ease: "power1.inOut",
    });
});

const goodLists = [
  "Handpicked ingredients",
  "Signature techniques",
  "Bartending artistry in action",
  "Freshly muddled flavors",
];

const featureLists = [
  "Perfectly balanced blends",
  "Garnished to perfection",
  "Ice-cold every time",
  "Expertly shaken & stirred",
];
</script>