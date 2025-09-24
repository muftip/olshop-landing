<template>
  <div>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark px-4">
      <a class="navbar-brand" href="#">OlShopKu</a>
    </nav>

    <!-- Hero Section -->
    <header class="bg-light text-center py-5">
      <h1 class="display fw-bold">Selamat Datang di OlShopKu</h1>
      <p class="lead">Belanja mudah, cepat, dan terpercaya</p>
      <button class="btn btn-primary btn-lg mt-3">Belanja Sekarang</button>
    </header>

    <!-- Produk Section -->
    <section class="container py-5">
      <h2 class="text-center mb-4">Produk Kami</h2>
      <div class="row">
        <div v-for="(product, index) in products" :key="index" class="col-md-4 mb-4">
          <div class="card h-100 shadow-sm">
            <img :src="product.img" class="card-img-top" :alt="product.name" />
            <div class="card-body text-center">
              <h5 class="card-title">{{ product.name }}</h5>
              <p class="card-text text-muted">Rp {{ product.price.toLocaleString() }}</p>
              <button class="btn btn-success">Beli</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-3">
      <p class="mb-0">© 2025 OlShopKu. All Rights Reserved.</p>
    </footer>
  </div>
</template>

<script>
export default {
  data() {
    return {
      products: [
        {
          name: "Kaos Polos",
          price: 75000,
          img: "https://via.placeholder.com/300x200?text=Kaos+Polos",
        },
        {
          name: "Sepatu Sneakers",
          price: 250000,
          img: "https://via.placeholder.com/300x200?text=Sneakers",
        },
        {
          name: "Tas Ransel",
          price: 180000,
          img: "https://via.placeholder.com/300x200?text=Tas+Ransel",
        },
      ],
    };
  },
};
</script>
