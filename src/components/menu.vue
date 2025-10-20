<template>
  <section id="menu" aria-labelledby="menu-heading">
    <img id="m-left-leaf" src="/images/slider-left-leaf.png" alt="" />
    <img id="m-right-leaf" src="/images/slider-right-leaf.png" alt="" />

    <h2 id="menu-heading" class="sr-only">Cocktail Menu</h2>

    <!-- Navigation Tabs -->
    <nav class="cocktail-tabs" aria-label="Cocktail Navigation">
      <button
        v-for="(cocktail, index) in allCocktails"
        :key="cocktail.id"
        :class="[
          index === currentIndex
            ? 'text-white border-white'
            : 'text-white/50 border-white/50',
        ]"
        @click="goToSlide(index)"
      >
        {{ cocktail.name }}
      </button>
    </nav>

    <!-- Content Section -->
    <div class="content">
      <div class="arrows">
        <button class="text-left" @click="goToSlide(currentIndex - 1)">
          <span>{{ prevCocktail.name }}</span>
          <img src="/images/right-arrow.png" aria-hidden="true" alt="" />
        </button>

        <button class="text-right" @click="goToSlide(currentIndex + 1)">
          <span>{{ nextCocktail.name }}</span>
          <img class="float-right" src="/images/left-arrow.png" aria-hidden="true" alt="" />
        </button>
      </div>

      <div class="cocktail my-8 flex justify-center">
        <img
          class="object-contain"
          :src="currentCocktail.image"
          alt=""
        />
      </div>

      <div class="recipe text-center space-y-4">
        <div ref="contentRef" class="info">
          <p>Recipe for:</p>
          <p id="title">
            {{ currentCocktail.name }}
          </p>
        </div>

        <div class="details">
          <h2>{{ currentCocktail.title }}</h2>
          <p>{{ currentCocktail.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, watch } from "vue";
import gsap from "gsap";

const allCocktails = ref([
  {
    id: 1,
    name: "Classic Mojito",
    image: "/images/drink1.png",
    title: "Simple Ingredients, Bold Flavor",
    description:
      "Made with tequila, lime juice, and orange liqueur, the Margarita is easy to make and full of character. Add a salted rim for the perfect drink on summer nights.",
  },
  {
    id: 2,
    name: "Raspberry Mojito",
    image: "/images/drink2.png",
    title: "A Zesty Classic That Never Fails",
    description:
      "The Margarita is a classic that balances tangy lime, smooth tequila, and a touch of sweetness. Shaken, frozen, or on the rocks—it’s always crisp & refreshing.",
  },
  {
    id: 3,
    name: "Violet Breeze",
    image: "/images/drink3.png",
    title: "Simple Ingredients, Bold Flavor",
    description:
      "Made with tequila, lime juice, and orange liqueur, the Margarita is easy to make and full of character. Add a salted rim for the perfect drink on summer nights.",
  },
  {
    id: 4,
    name: "Curacao Mojito",
    image: "/images/drink4.png",
    title: "Crafted With Care, Poured With Love",
    description:
      "Each cocktail is made with fresh ingredients and a passion for perfecting every pour, whether you're celebrating or simply relaxing.",
  },
]);

const currentIndex = ref(0);
const contentRef = ref(null);

const currentCocktail = computed(() => allCocktails.value[currentIndex.value]);

const prevCocktail = computed(() => {
  const prevIndex =
    (currentIndex.value - 1 + allCocktails.value.length) %
    allCocktails.value.length;
  return allCocktails.value[prevIndex];
});

const nextCocktail = computed(() => {
  const nextIndex = (currentIndex.value + 1) % allCocktails.value.length;
  return allCocktails.value[nextIndex];
});

const goToSlide = (index) => {
  if (index < 0) index = allCocktails.value.length - 1;
  if (index >= allCocktails.value.length) index = 0;
  currentIndex.value = index;
};

watch(currentIndex, () => {
  gsap.fromTo("#title", { opacity: 0 }, { opacity: 1, duration: 1 });

  gsap.fromTo(
    ".cocktail img",
    { opacity: 0, xPercent: -100 },
    {
      xPercent: 0,
      opacity: 1,
      duration: 1,
      ease: "power1.inOut",
    }
  );

  gsap.fromTo(
    ".details h2",
    { yPercent: 100, opacity: 0 },
    {
      yPercent: 0,
      opacity: 1,
      duration: 0.8,
      ease: "power1.inOut",
    }
  );

  gsap.fromTo(
    ".details p",
    { yPercent: 100, opacity: 0 },
    {
      yPercent: 0,
      opacity: 1,
      duration: 0.8,
      ease: "power1.inOut",
      delay: 0.1,
    }
  );
});
</script>