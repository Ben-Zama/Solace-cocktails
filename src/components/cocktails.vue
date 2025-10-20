<template>
  <section id="cocktails" class="noisy">
    <img id="c-left-leaf" src="/images/cocktail-left-leaf.png" alt="" />
    <img id="c-right-leaf" src="/images/cocktail-right-leaf.png" alt="" />

    <div class="list">
      <div class="popular">
        <h2>Most popular cocktails</h2>
        <ul>
          <li v-for="item in cocktailLists" :key="item">
            <div class="md:me-28">
              <h3>{{ item.name }}</h3>
              <p>{{ item.country }} | {{ item.detail }}</p>
            </div>
            <span>- {{ item.price }}</span>
          </li>
        </ul>
      </div>

      <div class="loved">
        <h2>Most loved mocktails</h2>
        <ul>
          <li v-for="item in mockTailLists" :key="item">
            <div class="me-28">
              <h3>{{ item.name }}</h3>
              <p>{{ item.country }} | {{ item.detail }}</p>
            </div>
            <span>- {{ item.price }}</span>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted } from "vue";
import gsap from "gsap";

onMounted(() => {
  const parallaxTime = gsap.timeline({
    scrollTrigger: {
      trigger: "#cocktails",
      start: "top 30%",
      end: "bottom 80%",
      scrub: 1,
    },
  });
  parallaxTime.from('#c-left-leaf', {
    x: -100,
    y: 100
  })
  .from('#c-right-leaf', {
    x: 100,
    y: 100
  })
});

const cocktailLists = [
  {
    name: "Chapel Hill Shiraz",
    country: "AU",
    detail: "Battle",
    price: "$10",
  },
  {
    name: "Caten Malbee",
    country: "AU",
    detail: "Battle",
    price: "$49",
  },
  {
    name: "Rhino Pale Ale",
    country: "CA",
    detail: "750 ml",
    price: "$20",
  },
  {
    name: "Irish Guinness",
    country: "IE",
    detail: "600 ml",
    price: "$29",
  },
];

const mockTailLists = [
  {
    name: "Tropical Bloom",
    country: "US",
    detail: "Battle",
    price: "$10",
  },
  {
    name: "Passionfruit Mint",
    country: "US",
    detail: "Battle",
    price: "$49",
  },
  {
    name: "Citrus Glow",
    country: "CA",
    detail: "750 ml",
    price: "$20",
  },
  {
    name: "Lavender Fizz",
    country: "IE",
    detail: "600 ml",
    price: "$29",
  },
];
</script>