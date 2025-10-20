<template>
  <div id="about">
    <div class="mb-16 px-5 md:px-0">
      <div class="content">
        <div class="md:col-span-8">
          <p class="badge">Best cocktails</p>
          <h2>
            Where every detail matters <span class="text-white">-</span>from
            muddle to garnish
          </h2>
        </div>

        <div class="sub-content">
          <p>
            Every cocktail we serve is a reflection of our obsession with detail
            — from the first muddle to the final garnish. That care is what
            turns a simple drink into something truly memorable.
          </p>
          <div
            class="flex flex-col md:flex-row md:items-center gap-5 md:gap-10"
          >
            <div class="rating">
              <p class="font-bold text-xl md:text-3xl"><span>4.5</span>/5</p>
              <p class="text-sm text-white-100">More than +12000 customers</p>
            </div>
            <hr class="w-11/12 md:w-0.5 md:h-full border border-neutral-700" />
            <div class="profiles noisy">
              <img class="-ml-0" src="/images/profile1.png" alt="" />
              <img src="/images/profile2.png" alt="" />
              <img src="/images/profile3.png" alt="" />
              <img src="/images/profile4.png" alt="" />
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="top-grid">
      <div class="image-container md:col-span-6 lg:col-span-3">
        <div class="noisy" />
        <img src="/images/abt1.png" alt="grid-img-1" />
      </div>
      <div class="image-container md:col-span-6 lg:col-span-3 lg:order-1">
        <div class="noisy" />
        <img src="/images/abt5.png" alt="grid-img-1" />
      </div>
      <div class="image-container md:col-span-12 lg:col-span-6">
        <div class="noisy" />
        <img src="/images/abt2.png" alt="grid-img-2" />
      </div>
    </div>

    <div class="bottom-grid">
      <div class="image-container md:col-span-7 lg:col-span-8">
        <div class="noisy" />
        <img src="/images/abt3.png" alt="grid-img-3" />
      </div>
      <div class="image-container md:col-span-5 lg:col-span-4">
        <div class="noisy" />
        <img src="/images/abt4.png" alt="grid-img-4" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { onMounted } from "vue";
import gsap from "gsap";
import { SplitText } from "gsap/all";

const featureLists = [
 "Perfectly balanced blends",
 "Garnished to perfection",
 "Ice-cold every time",
 "Expertly shaken & stirred",
];

onMounted(() => {
  const titleSplit = SplitText.create("#about h2", {
    type: "words",
  });

  const scrollTimeline = gsap.timeline({
    scrollTrigger: {
      trigger: "#about",
      start: "top center",
    },
  });
  scrollTimeline
    .from(titleSplit.words, {
      opacity: 0,
      duration: 1,
      yPercent: 100,
      ease: "expo.out",
      stagger: 0.05,
    })
    .from(
      ".image-container",
      {
        opacity: 0,
        y: 100,
        duration: 1,
        ease: "power1.inOut",
        stagger: 0.05,
      },
      "-=0.5"
    );
});
</script>