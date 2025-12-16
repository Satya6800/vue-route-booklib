<template>
  <div class="container my-5" v-if="book">
    <!-- Back -->
   <button class="btn btn-dark mb-3" @click="router.back()">
  ← Back to books
</button>


    <!-- Card -->
    <div class="card shadow-sm p-4">
      <div class="row g-4 align-items-start">
        <!-- Left: Image -->
        <div class="col-md-4 text-center">
          <img
            :src="book.cover"
            :alt="book.title"
            class="img-fluid rounded"
            style="max-height: 420px"
          />
        </div>

        <div class="col-md-8">
          <h2 class="fw-bold mb-1">{{ book.title }}</h2>
          <p class="text-muted mb-3">by {{ book.author }}</p>

          <hr />

          <h4 class="fw-bold mb-3 text-warning">${{ book.price }}</h4>

          <hr />

          <h6 class="fw-bold">About this book</h6>
          <p class="text-muted">
            {{ book.description }}
          </p>
        </div>
      </div>
    </div>
  </div>


  <div v-else class="container my-5">
    <div class="alert alert-warning">
      Book not found
    </div>
  </div>
</template>


<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const books = [
  {
    id: 1,
    title: "Clean Code",
    author: "Robert C. Martin",
    price: 35,
    cover: "https://m.media-amazon.com/images/I/41SH-SvWPxL.jpg",
    description: "A handbook of agile software craftsmanship..."
  },
  {
    id: 2,
    title: "You Don't Know JS",
    author: "Kyle Simpson",
    price: 28,
    cover: "https://www.oreilly.com/covers/urn:orm:book:9781491924471/400w/",
    description: "A deep dive into JavaScript fundamentals..."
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
]

const book = computed(() =>
  books.find(b => b.id === Number(route.params.id))
)

</script>

