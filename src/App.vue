<script>
export default {
  data() {
    return {
      products: []
    }
  },
  mounted() {
    fetch("https://fakestoreapi.com/products")
      .then(response => response.json())
      .then(data => {
        this.products = data
      })
      .catch(error => console.log(error))
  }
}
</script>

<template>
  <div class="container">
    <h1>Products Store</h1>

    <div class="grid">
      <div class="card" v-for="product in products" :key="product.id">
        <img :src="product.image" alt="product image" />
        <h3>{{ product.title }}</h3>
        <p class="price">${{ product.price }}</p>
        <p class="description">{{ product.description }}</p>
      </div>
    </div>

  </div>
</template>

<style>
body{
  font-family: Arial, sans-serif;
}

.container{
  padding: 20px;
}

h1{
  text-align: center;
}

.grid{
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-top: 20px;
}

.card{
  border: 1px solid #ddd;
  padding: 15px;
  border-radius: 8px;
  text-align: center;
}

.card img{
  height: 150px;
  object-fit: contain;
}

.price{
  font-weight: bold;
  color: green;
}

.description{
  font-size: 12px;
}
</style>
