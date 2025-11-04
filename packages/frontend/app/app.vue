<template>
  <div>
   <h1>Meu Inventário</h1>
    <ul>
      <li v-for="product in products" :key="product.id">
        {{ product.name }} (SKU: {{ product.sku }}) - Estoque: {{ product.stock }}
      </li>
    </ul>
  </div>
</template>
<script setup lang="ts">
import type { Product } from "@shared/types";
const { data: products } = await useFetch<Product[]>(
  "/api/products",
  { baseURL: "http://localhost:3000" }
);
</script>
