<template>
  <!-- SHOW HOME ONLY IF NOT LOGIN -->
  <div v-if="route.name !== 'login'">

    <div class="container mt-4">
      <div class="row">
        <div class="col-12">
          <h1 class="text-center fw-bold text-dark">Discover books</h1>
          <p class="text-center">
            Lorem ipsum dolor, sit amet consectetur adipisicing elit.
          </p>
        </div>

        <div class="row">
          <div class="col-12 d-flex justify-content-center">
            <router-link class="btn btn-dark rounded-5 px-4 py-2" :to="{ name: 'login' }">
              Login
            </router-link>
          </div>
        </div>
      </div>
    </div>

    <div class="container mt-4">
      <div class="row g-3">
        <div
          class="col-12 col-sm-6 col-md-3"
          v-for="book in books"
          :key="book.id"
        >
          <div class="card">
            <img :src="book.cover" class="card-img-top" />

            <div class="card-body d-flex flex-column">
              <h6 class="card-title">{{ book.title }}</h6>
              <p class="text-muted small">{{ book.author }}</p>

              <p>{{ book.description.substring(0, 80) }}...</p>

              <div class="mt-auto fw-bold text-warning">
                ${{ book.price }}
              </div>

              <router-link
                :to="{ name: 'login' }"
                class="btn btn-dark btn-sm rounded-5 mt-2"
              >
                View Book
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>


<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()

const books = [
  {
    id: 1,
    title: "Clean Code",
    author: "Robert C. Martin",
    price: 35,
    cover: "https://m.media-amazon.com/images/I/41SH-SvWPxL.jpg",
    description:
      "A handbook of agile software craftsmanship, focusing on writing clean, readable, and maintainable code.",
  },
  {
    id: 2,
    title: "You Don't Know JS",
    author: "Kyle Simpson",
    price: 28,
    cover: "https://www.oreilly.com/covers/urn:orm:book:9781491924471/400w/",
    description:
      "A deep dive into JavaScript fundamentals, scope, closures, and async patterns.",
  },
  {
    id: 3,
    title: "Design Patterns",
    author: "Gang of Four",
    price: 40,
    cover:
      "https://springframework.guru/wp-content/uploads/2015/04/9780201633610.jpg",
    description:
      "The classic guide to reusable object-oriented design patterns.",
  },
  {
    id: 4,
    title: "Refactoring",
    author: "Martin Fowler",
    price: 38,
    cover: "https://m.media-amazon.com/images/I/41LBzpPXCOL._SL500_.jpg",
    description:
      "Techniques for improving the structure of existing code.",
  },
  {
    id: 5,
    title: "The Pragmatic Programmer",
    author: "Andrew Hunt",
    price: 32,
    cover: "https://m.media-amazon.com/images/I/51W1sBPO7tL._SL500_.jpg",
    description:
      "Timeless best practices and philosophies for modern software developers.",
  },
];




</script>
