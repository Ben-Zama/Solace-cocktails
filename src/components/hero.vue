<template>
  <section id="hero" class="noisy">
    <h1 class="title">SOLACE</h1>

    <img src="/images/arrow.png" class="arrow" alt="">

    <img src="/images/hero-left-leaf.png" class="left-leaf" alt="" />

    <img src="/images/hero-right-leaf.png" class="right-leaf" alt="" />

    <div class="body">
      <div class="content">
        <div class="space-y-5 hidden md:block md:mt-20">
          <p>Cool. Crisp. Classic</p>
          <p class="subtitle">
            Sip the spirit <br />
            of summer
          </p>
        </div>

        <div class="view-cocktails">
          <p class="subtitle">
            Every cocktail on our menu is a blend of premium ingredients,
            creative, flair and timeless recipes - designed to delight your
            senses.
          </p>
          <a href="#cocktails">View cocktails</a>
        </div>
      </div>
    </div>
  </section>
  <div class="video absolute inset-0">
    <video
      ref="videoRef"
      src="/videos/output.mp4"
      muted
      playsInline
      preload="auto"
    />
  </div>
</template>

<script setup>
import { onMounted, ref } from "vue";
import gsap from "gsap";
import { SplitText, ScrollTrigger } from "gsap/all";

gsap.registerPlugin(SplitText, ScrollTrigger);

const videoRef = ref(null);

onMounted(() => {
  // text animations
  const heroSplit = new SplitText(".title", { type: "chars" });
  const paragraphSplit = new SplitText(".subtitle", { type: "lines" });
  heroSplit.chars.forEach((char) => char.classList.add("text-gradient"));

  gsap.from(heroSplit.chars, {
    yPercent: 100,
    duration: 1.8,
    ease: "expo.out",
    stagger: 0.05,
  });

  gsap.from(paragraphSplit.lines, {
    opacity: 0,
    yPercent: 100,
    duration: 1.8,
    ease: "expo.out",
    stagger: 0.05,
    delay: 1,
  });

  // leaf animation
  gsap
    .timeline({
      scrollTrigger: {
        trigger: "#hero",
        start: "top top",
        end: "bottom top",
        scrub: 1,
      },
    })
    .to(".left-leaf", { y: 300 }, 0)
    .to(".right-leaf", { y: -300 }, 0);

  // Video animation
  const startValue = window.innerWidth < 767 ? "top 50%" : "center 60%";
  const endValue = window.innerWidth < 767 ? "120% top" : "bottom top";
  const videoTimeline = gsap.timeline({
    scrollTrigger: {
      trigger: "video",
      start: startValue,
      end: endValue,
      scrub: 1,
      pin: true,
    },
  });
  videoRef.value.onloadedmetadata = () => {
    videoTimeline.to(videoRef.value, {
        currentTime: videoRef.value.duration
    })
  }
});
</script>
