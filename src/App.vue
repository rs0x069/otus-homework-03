<template>
  <div class="navbar bg-base-100 shadow-sm mb-8">
    <a
      @click="filterProducts('all')"
      class="btn btn-ghost text-lg"
      :class="[selectedCategory === 'all' ? 'bg-base-300' : null]"
      >Все товары</a
    >
    <a
      @click="filterProducts('electronics')"
      class="btn btn-ghost text-lg"
      :class="[selectedCategory === 'electronics' ? 'bg-base-300' : null]"
      >electronics</a
    >
    <a
      @click="filterProducts('jewelery')"
      class="btn btn-ghost text-lg"
      :class="[selectedCategory === 'jewelery' ? 'bg-base-300' : null]"
      >jewelery</a
    >
    <a
      @click="filterProducts('men\'s clothing')"
      class="btn btn-ghost text-lg"
      :class="[selectedCategory === 'men\'s clothing' ? 'bg-base-300' : null]"
      >men's clothing</a
    >
    <a
      @click="filterProducts('women\'s clothing')"
      class="btn btn-ghost text-lg"
      :class="[selectedCategory === 'women\'s clothing' ? 'bg-base-300' : null]"
      >women's clothing</a
    >
  </div>

  <div class="px-4">
    <div
      class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6"
    >
      <Product
        v-for="product in displayedProducts"
        :key="product.id"
        :product="product"
      />
    </div>
    <div class="flex justify-center">
      <button
        class="btn btn-primary my-8"
        v-if="hasMoreProducts"
        @click="loadMoreProducts"
      >
        Вывести ещё
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

import Product from "@components/Product.vue";
import { products } from "@/data/products.js";

const itemsPerPage = 3;
const displayedCount = ref(itemsPerPage);
const selectedCategory = ref("all");

const filterProducts = (category) => {
  selectedCategory.value = category;
  displayedCount.value = itemsPerPage;
};

const filteredProducts = computed(() => {
  if (selectedCategory.value === "all") {
    return products;
  }
  return products.filter(
    (product) => product.category === selectedCategory.value
  );
});

const displayedProducts = computed(() => {
  return filteredProducts.value.slice(0, displayedCount.value);
});

const hasMoreProducts = computed(() => {
  return displayedCount.value < filteredProducts.value.length;
});

const loadMoreProducts = () => {
  displayedCount.value += itemsPerPage;
};
</script>
